# Prototype notes – the worlds-d node model and observer-compiler

> **What this file is.** The extraction of what the worlds-d prototype (2022–2023, private) actually implements: the node model, the compile algorithm, the seed graph, and the view layer – written so it can be re-implemented in any stack without reading that repo's code. These notes fed the `.worlds` format specification in [SPEC.md](../SPEC.md), which simplifies and supersedes the model described here; this document remains as the historical record and as implementation detail the format deliberately leaves out (views, seed library, component inheritance). Extracted July 2026 from a verified-running build (`pnpm dev`, Node 24, all routes serving).
>
> Source files of record: `data/node-uncompiled.types.ts`, `data/node.types.ts`, `data/app.constants.ts`, `data/graph.state.ts`, `logic/useGraph.ts`, `components/ds/NodeAs*.tsx`, `pages/n/[id].tsx`.

---

## 1. The graph

The entire universe is **one flat map**:

```
graph: { [id: string]: UncompiledNode }
```

No hierarchy, no containers, no files. Ids are either human-readable for things that ship with the tool (`_obj_color`, `_prop_frame_fill`) or UUIDs for everything created afterwards. Every relationship between nodes is expressed as an id stored inside a node. Structure is not stored; it is *derived* by compilation from a chosen observer.

## 2. The node model

Every node is classified along three independent axes plus a subtype:

| Axis | Values | Meaning |
|---|---|---|
| `isInstance` | `false` = **Definition**, `true` = **Instance** | Definition: everything true of a type. Instance: one concrete occurrence, carrying only its own values/links. |
| `metatype` | `val` · `ref` · `obj` · `prop` | What kind of thing it is (stored on Definitions; Instances inherit it via their `definitionId`). |
| `isElementary` | `true` / `false` | `true` = ships with the tool (Boolean, Color, Frame…); `false` = user-created ("custom"). |
| subtype | `refType`: `simple` · `enum` · `union` · `list`<br>`objType`: `data` · `component`<br>`propType`: `boolean` · `number` · `string` · `ref` · `enum` · `union` · `list` | Refines the metatype. |

### 2.1 Common fields

Every node: `id`, `isInstance`, `isElementary`, optional `createdAt`.
Every Definition additionally: `name`, `metatype`, `defaultInstanceId` (the instance used when a new reference needs a starting value).
Every Instance additionally: `definitionId` (its type).

### 2.2 The four metatypes

**Value (`val`)** – atomic leaves.
- Definition: nothing beyond the common fields. Elementary set: Boolean, Number, String.
- Instance: `value: boolean | number | string`. Example: the number `100` exists exactly once; everything that is "100" points here.

**Reference (`ref`)** – typed pointers. The subtype `refType` decides the shape:
- `simple` – one pointer, one allowed sender type. Definition: `allowedSenderValueDefinitionId`. Instance: `senderId`.
- `enum` – one pointer restricted to a fixed set of options. Definition: `allowedSenderValueDefinitionId` (+ on props: `allowedSenderIds`, `defaultSenderId`). Instance: `senderId`.
- `union` – one pointer, several allowed types. Definition: `allowedSenderValueDefinitionIds: string[]`. Instance: `senderId`.
- `list` – many pointers. Definition: `allowedSenderValueDefinitionId`. Instance: `senderIds: string[]`.

"Sender" is the node being pointed at – it *sends* its value to the referencing node. Refs are how semantic types are built from raw values: `Percentage` is a simple ref to Number; `Lightness` is a simple ref to Percentage; chains are legal and common.

**Object (`obj`)** – a bundle of named Properties. The subtype `objType`:
- `data` – pure information (Color, Distance, Padding, Radius, Person).
- `component` – renderable (Frame, Text, Button). A custom component Definition additionally has `senderId`: the id of a *base instance* it extends (Button's sender is the default Frame instance – prototype inheritance, like a Figma component).
- Definition: `propDefinitionIds: string[]`. Instance: `propIds: { [propDefinitionId]: propInstanceId }` – one prop instance per prop definition.

**Property (`prop`)** – a Ref that is bound to an Object. Definition: `objDefinitionId` (its owner), `propType`, and for ref-like propTypes the same allowed-sender fields as Refs; also optional `transformationOptions` (reserved, never implemented). Instance: `senderId` (or `senderIds` for lists).

### 2.3 The recursion that makes it "worlds"

Objects are built from Props; Props point at Refs or other Objects; Refs point at Values or Objects. A Color is an Object whose Hue prop points at an Angle ref which points at a Number value. A Frame's Fill prop points at a Color object instance. A Button is a component Object whose base sender is a Frame instance. Everything bottoms out in three atomic value types. Deduplication is total: the default 0px Distance instance is referenced by all four sides of the default Padding.

## 3. Compilation (the observer pattern)

Two representations of every node:

- **Uncompiled** – the stored record: ids only. This is the persistence format.
- **Compiled** – the same record with every reference recursively resolved into the actual (compiled) node, plus derived display fields. This is the render format. Because shared nodes exist once, the result is a lattice, not a tree.

In worlds-d this is implemented as two Recoil `selectorFamily`s (`uncompiledNodeState(id)`, `nodeState(id)`), which buys memoization and incremental recomputation for free: when one uncompiled node changes, only the compiled nodes that transitively depend on it recompute. Any port needs an equivalent: a pure recursive `compile(id, graph)` plus whatever caching the host framework provides.

### 3.1 The algorithm

```
compile(id):
  node = clone(graph[id])

  if node is Definition:
    if metatype == obj:
      node.propDefinitions = { pid: compile(pid) for pid in node.propDefinitionIds }
      if custom component:
        node.sender = compile(node.senderId)          # base instance

  if node is Instance:
    node.definition = compile(node.definitionId)
    switch node.definition.metatype:

      val:
        node.valueDefinitionId = node.definitionId
        node.valueDisplay = format(node.value)         # see 3.2

      ref (simple | enum | union):
        node.sender = compile(node.senderId)
        node.value = node.sender.value                 # value flows up the chain
        node.valueDisplay = node.sender.valueDisplay   # (may be reformatted, see 3.2)
        node.valueDefinitionId =                       # the *semantic* type of the value:
          elementary ref  -> node.definitionId
          custom ref      -> sender is itself a ref ? sender.valueDefinitionId
                                                     : sender.definitionId

      ref (list):
        node.senders = node.senderIds.map(compile)     # each tagged with localListIndex
        node.valueDisplay = "<n> items"

      obj:
        node.props = { pdid: compile(node.propIds[pdid]) for pdid in node.propIds }
        node.value = { pdid: node.props[pdid].sender.value ... }   # flattened
        node.valueDefinitionId = node.definitionId
        node.valueDisplay = format per obj type        # see 3.2

      prop:
        node.sender = compile(node.senderId)
        node.valueDefinitionId = node.sender.valueDefinitionId
        node.valueDisplay = node.sender.valueDisplay

  return node
```

Key invariants:
- **Value flows through reference chains.** A compiled ref/prop carries `value` (the resolved atomic or flattened value), `valueDisplay` (human string), and `valueDefinitionId` (the id of the definition that gives the value its *meaning* – Lightness, not Number). Views dispatch on `valueDefinitionId` to decide how to render.
- **Compilation is read-only and total.** It never mutates the graph and resolves everything reachable from the observer. The observer's "cone of light" is exactly the transitive closure of its references.
- **The observer is just an id.** `pages/n/[id].tsx` – the URL picks the node, the page compiles it, every view renders the same compiled lattice.

### 3.2 A wart to not port: hardcoded display

In `useGraph.ts` the `valueDisplay` formatting is a `switch` on well-known ids (`_val_angle` → `"°"`, `_ref_distance` → `"px"`, `_obj_color` → `"H° S% L% O%"`, `_obj_padding` → `"t r b l"`, `_obj_text` → its string, default → definition name). Presentation rules leaked into the compiler instead of living in the graph (this is what `transformationOptions` was reserved for). A port should make display formatting data-driven (a formatter attached to the Definition) or at minimum isolate it in one pluggable module outside the compiler.

### 3.3 The derived force-graph

A second derivation flattens the whole graph into `{nodes, links}` for visualization. Link kinds emitted: obj definition → prop definition · instance → its definition · ref/prop instance → sender · list instance → each sender · obj instance → each prop instance. This is the general recipe for *any* whole-graph view: walk all nodes, emit one link per stored id-field.

## 4. The seed graph (elementary library)

What ships so users never start from nothing (from `graph.state.ts`; each Definition comes with a default Instance, plus supporting value instances like 0, 10, 25, 100, "px", "%", true, false, direction strings):

| Metatype | Elementary Definitions |
|---|---|
| val | Boolean · Number · String |
| ref simple | Angle→Number · Percentage→Number · Lightness→Percentage · Saturation→Percentage · Opacity→Percentage · Name→String · Visibility→Boolean |
| ref enum | Direction (left/right/down/up) · Unit (px/%) |
| ref union | FrameChild (Frame \| Text) |
| obj data | Color (Hue, Saturation, Lightness, Opacity) · Distance (Value, Unit) · Padding (Top, Right, Bottom, Left – each a Distance) · Radius (Value, Unit) |
| obj component | Frame (Children[list of FrameChild], Direction, Fill[Color], Width/Height[Distance], Opacity, Padding, Radius, Visible) · Text (String) |

And the proof-of-concept **custom** (user-level) nodes demonstrating each extension path: a Color ref (`border-mono-100` – a named design token), a Day enum, a Colors list (a palette), a Person data object (Name ref-prop, Subscribed boolean-prop, EyeColor enum-prop), and a **Button** component extending the default Frame instance with Size (enum) and Round (boolean) props. Button is the important one: it shows how a design-system component = elementary component instance + a thin layer of custom props.

## 5. The view layer (windows)

One compiled node, eight simultaneous manifestations (`components/ds/`), arranged by `MissionControl.tsx`:

| View | Shows |
|---|---|
| `NodeAsData` | The raw record – keys and values |
| `NodeAsForm` | Editable controls for the node's dimensions |
| `NodeAsTree` | The lattice unfolded from the observer |
| `NodeAsListItem` | One row in a flat all-nodes list |
| `NodeAsForceGraph` | The node in the whole-graph physics view |
| `NodeAsVisual` | The rendered artifact (Frame/Text → actual box on screen) |
| `NodeAsType` | Its type signature |
| `NodeAsMark` | A compact chip/badge |

All eight consume the same compiled node; none owns the truth. This is the pattern to keep: *views are pure functions of a compiled observer.*

## 6. Known gaps (state of the code, honestly)

1. **No editing.** The graph is a hand-authored constant; `NodeAsForm` renders controls but mutations were never completed. There is no `set` path back into `uncompiledNodesState`.
2. **No persistence.** Client-only; refresh = reset.
3. **No validation.** Four `🔴 To be validated` markers in `node-uncompiled.types.ts`: Instance shapes are not checked against their Definition (does this val instance's value match the val type? does this obj instance supply exactly the props its definition declares? is this sender's type in the allowed set?). In a system whose whole promise is referential integrity, validation *is* the product. Any port must implement: type-check instance against definition, allowed-sender enforcement, no dangling ids, and no deletion of referenced nodes (replace-only).
4. **Hardcoded display** (section 3.2).
5. **Dangling ids exist even in the seed** (e.g. `_prop_frame_children.defaultInstanceId: ""`, custom definitions with `defaultInstanceId: null`) – tolerated because nothing validates.
6. **Union refs are under-enforced** – `allowedSenderValueDefinitionIds` is stored but never checked.
7. **`transformationOptions` reserved but empty** – the intended home for per-definition value transforms/formatting.
8. **Component inheritance is shallow** – Button points at a base Frame instance, and the compiler resolves `sender`, but no view actually renders a Button as "Frame + overrides"; the override/merge semantics were never specified. This is the largest *conceptual* hole (distinct from the deliberately postponed interactivity/time chapter).

## 7. Porting checklist (for the wedge, WORLDS.md §10)

Keep: the flat map · the three axes + subtypes · Definitions/Instances with `defaultInstanceId` · sender chains with `value`/`valueDefinitionId` flowing up · pure recursive compile with memoization · URL/id-as-observer · views as pure functions of compiled nodes.

Fix while porting: data-driven display (kill the id-switch) · runtime validation (the four 🔴s) as the gate every mutation passes through · define component override semantics before building on them.

Add (the actually-new work): a mutation API (create/replace/retarget, validation-gated, diffable) · persistence (JSON file or SQLite) · the LLM front-end that emits mutations · branching (universe = overlay of differing nodes over a shared base).

Drop: Recoil, Stitches, Next 13 – shell, not thinking.
