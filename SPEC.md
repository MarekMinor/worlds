# The `.worlds` Format – Specification

**Version:** 0.1 (draft) · **Status:** Request for comments · **Date:** July 2026
**Author:** Marek Minor, from the Worlds research project (2017–2023). Drafted with an AI pair.
**License:** [choose – CC BY 4.0 recommended for this document, MIT for reference code]

---

## 0. Why this exists (plain words)

AI systems improvise: ask twice, get two answers. Products need the opposite: one truth that stays consistent across every screen, platform, document and agent. `.worlds` is a storage format for that truth. It stores a system – a design system, an app, any structured thing – as a flat set of small nodes in which **every fact exists exactly once** and everything else points at it. Views (screens, code, documents) are not stored; they are compiled from the graph on demand. An AI sits in front of the store as a translator: humans speak imprecisely, the store speaks precisely, the AI converts between the two. This document defines only the format – the store, its rules, and how views are compiled. It does not define any user interface or AI behavior.

The key words MUST, MUST NOT, SHOULD, and MAY are to be interpreted as in RFC 2119.

## 1. The store

A `.worlds` document is a JSON object:

```json
{
  "worlds": "0.1",
  "nodes": { }
}
```

- `worlds` (string, required): the specification version.
- `nodes` (object, required): a flat map from **id** to **node**. There is no nesting and no order. All structure is expressed through ids pointing at other ids.

**Ids** are opaque, non-empty strings, unique within the document. Readable slugs (`color.brand`) and UUIDs are both fine. Ids beginning with `val.` or `worlds.` are reserved by this specification. The recommended file extension is `.worlds`; the recommended media type is `application/worlds+json`.

## 2. Nodes

Every node is a JSON object with two required fields and two optional ones:

| Field  | Required | Meaning |
|--------|----------|---------|
| `kind` | yes | `"value"`, `"reference"`, `"object"`, or `"property"` |
| `role` | yes | `"definition"` (what can exist) or `"instance"` (what does exist) |
| `name` | no  | A human label. Labels are not identity; two nodes with the same name are still two nodes. |
| `meta` | no  | A freeform JSON object for tool data (usage counts, timestamps, comments). Ignored by this spec. |

### 2.1 Values – the atoms

**Value definitions** are the primitive types. Version 0.1 defines exactly three, with reserved ids: `val.boolean`, `val.number`, `val.string`. They are implied: documents MAY omit them and MUST NOT redefine them.

**Value instances** are literals:

```json
{ "kind": "value", "role": "instance", "of": "val.number", "value": 16 }
```

- `of` (id, required): one of the three value definitions.
- `value` (required): a JSON literal matching the type.

Because a value instance is globally unique (Law 1), it SHOULD NOT carry a `name`: the node for `16` is shared by every part of the system that needs a sixteen, and no single label fits them all. Names express decisions, and decisions are references (§2.2).

### 2.2 References – the pointers

A **reference instance** points at exactly one other node (or several, see cardinality):

```json
{ "kind": "reference", "role": "instance", "name": "Brand color", "of": "ref.color", "target": "v.brand-hex" }
```

- `target` (id, required): the node this reference resolves to. A reference MAY target another reference; chains are resolved at compile time. This is how a named design decision ("brand color") stands between the raw literal and everything that uses it – change the decision once and everything downstream follows.
- `of` (id, optional): a reference definition, if the reference is typed. A reference instance that carries a `name` is a decision other nodes depend on; it SHOULD be typed, so that retargeting it can be validated (§4.4). An untyped reference constrains nothing – it will follow any retarget, meaningful or not.

A **reference definition** constrains its instances:

```json
{ "kind": "reference", "role": "definition", "name": "Angle",
  "allowed": ["val.number"], "cardinality": "one" }
```

- `allowed` (array of definition ids, required): what instances may resolve to (see §4.4).
- `cardinality` (`"one"` or `"many"`, optional, default `"one"`): `"many"` instances use `targets` (array of ids) instead of `target`. Each element of `targets` MUST individually satisfy `allowed` and, if present, `options`.
- `options` (array of instance ids, optional): if present, instances MUST target one of these nodes exactly (an enumeration).

### 2.3 Objects and properties – the composites

An **object definition** declares a shape by pointing at property definitions:

```json
{ "kind": "object", "role": "definition", "name": "Button",
  "properties": { "background": "prop.background", "padding": "prop.padding", "radius": "prop.radius" } }
```

A **property definition** constrains one slot of that shape:

```json
{ "kind": "property", "role": "definition", "name": "Padding",
  "allowed": ["val.number"], "cardinality": "one", "required": true }
```

- `allowed`, `cardinality`, `options`: as in §2.2.
- `required` (boolean, optional, default `true`).
- `default` (id, optional; an array of ids when `cardinality` is `"many"`): the node(s) used at compile time when an instance omits this slot. This is how definitions carry shared information so instances only store their differences.

Property definitions are nodes, so two object definitions MAY share one property definition – the slot itself exists once.

An **object instance** fills the shape:

```json
{ "kind": "object", "role": "instance", "of": "obj.button",
  "props": { "background": "color.brand", "padding": "space.m", "radius": "radius.m" } }
```

- `of` (id, required): an object definition.
- `props` (object, required): keys MUST be a subset of the definition's property keys; each value is a node id satisfying that property's constraints (an array of ids when the property's `cardinality` is `"many"`). Required slots without a `default` MUST be present.

Property *assignments* are recorded inline as edges in `props`; version 0.1 does not reify them as nodes (see §7).

## 3. The laws

1. **Everything exists once.** Two value instances with the same `of` and the same `value` MUST NOT both exist in a document. For composite nodes, a writer SHOULD reuse an existing node wherever a new one would compile to an identical form. A reader encountering duplicates SHOULD treat them as one node.
2. **Everything else is a pointer.** Composite nodes MUST hold ids, never inline copies of other nodes' content.
3. **Nothing referenced can be deleted.** Every id that appears in `target`, `targets`, `props`, `properties`, `allowed`, `options`, `default`, or `of` MUST exist in `nodes`. An editor MUST NOT remove a node while anything points at it; the conforming operation is replace, then remove. Unreferenced nodes are legal – the store is a flat list, not a tree, and things may exist before they are used.
4. **No hierarchy in the store.** Order and nesting carry no meaning. All structure is derived by compilation from a chosen observer.
5. **Views are compiled, never stored.** A screen, a document, a token file – any rendered form – is the output of §4 and MUST NOT be persisted inside the store as content. Inverse links ("what points at me?") MUST be computable and MUST NOT be stored redundantly.

## 4. Compilation – observing the graph

To render anything, pick one node as the **observer** and compile it.

### 4.1 Algorithm (normative)

```
compile(store, id, path = []):
  node = store[id]                     # MUST exist (Law 3)
  if id in path: return { "$cycle": id }   # defensive; see §4.3
  path = path + [id]

  if node is value instance:      return node.value
  if node is reference instance:  return compile(store, node.target, path)
                                  # cardinality "many": map over node.targets
  if node is object instance:
      out = {}
      for key, propDefId in definitionOf(node).properties:
          src = node.props[key] if key in node.props
                else propDef.default if it exists
                else skip                # legal only if not required
          out[key] = compile(store, src, path)
      return out
  if node is any definition:      return its schema form
                                  # kind, name, and constraints with ids left as ids
```

### 4.2 Result

The compiled form of an instance is plain JSON with all plumbing dissolved: references collapse into the values they resolve to, objects become ordinary key–value objects. Because shared nodes appear on multiple paths, the compiled structure is a lattice flattened into a tree at output time.

### 4.3 Cycles

Instance-level resolution (`target`, `targets`, `props`) MUST be acyclic; validators MUST reject cycles. The `$cycle` marker in §4.1 is defensive behavior for compiling documents that have not been validated; a document that passes §5 never produces it. Definitions MAY be recursive (a Card whose `allowed` includes Card), because definitions describe possibility, not containment.

### 4.4 Constraint satisfaction

A node satisfies `allowed` if, after following reference chains to a terminal node, that terminal's `of` (for instances) or the terminal itself (for definitions listed directly) is a member of `allowed`. If `options` is present, the assigned node MUST be one of the listed ids before any resolution.

### 4.5 Backlinks

`backlinks(id)` = every node containing `id` in any pointer field. Implementations MUST be able to answer it; it is derived, never stored (Law 5). Compilation and backlinks are the two directions of observation: what am I made of, and what am I part of.

## 5. Conformance checklist

A validator MUST check: (1) well-formed JSON with `worlds` and `nodes`; (2) every node has a legal `kind`/`role` combination and the required fields for it; (3) every id in every pointer field resolves (Law 3); (4) no duplicate value instances (Law 1); (5) `props` keys match definitions, required slots are satisfiable, constraints of §4.4 hold; (6) instance resolution is acyclic (§4.3); (7) reserved ids are not redefined.

## 6. A complete example

Nineteen nodes describing a tiny brand: two components sharing one purple, one spacing, one radius.

```json
{
  "worlds": "0.1",
  "nodes": {
    "v.purple":  { "kind": "value", "role": "instance", "of": "val.string", "value": "#6C5CE7" },
    "v.white":   { "kind": "value", "role": "instance", "of": "val.string", "value": "#FFFFFF" },
    "v.16":      { "kind": "value", "role": "instance", "of": "val.number", "value": 16 },
    "v.8":       { "kind": "value", "role": "instance", "of": "val.number", "value": 8 },
    "v.24":      { "kind": "value", "role": "instance", "of": "val.number", "value": 24 },

    "color.brand":   { "kind": "reference", "role": "instance", "name": "Brand color",   "target": "v.purple" },
    "color.surface": { "kind": "reference", "role": "instance", "name": "Surface color", "target": "v.white" },
    "space.m":       { "kind": "reference", "role": "instance", "name": "Spacing M",     "target": "v.16" },
    "radius.m":      { "kind": "reference", "role": "instance", "name": "Radius M",      "target": "v.8" },
    "size.title":    { "kind": "reference", "role": "instance", "name": "Title size",    "target": "v.24" },

    "prop.background":  { "kind": "property", "role": "definition", "name": "Background",  "allowed": ["val.string"] },
    "prop.padding":     { "kind": "property", "role": "definition", "name": "Padding",     "allowed": ["val.number"] },
    "prop.radius":      { "kind": "property", "role": "definition", "name": "Radius",      "allowed": ["val.number"] },
    "prop.title-color": { "kind": "property", "role": "definition", "name": "Title color", "allowed": ["val.string"] },
    "prop.title-size":  { "kind": "property", "role": "definition", "name": "Title size",  "allowed": ["val.number"] },

    "obj.button": { "kind": "object", "role": "definition", "name": "Button",
      "properties": { "background": "prop.background", "padding": "prop.padding", "radius": "prop.radius" } },
    "obj.card":   { "kind": "object", "role": "definition", "name": "Card",
      "properties": { "background": "prop.background", "padding": "prop.padding", "radius": "prop.radius",
                      "title-color": "prop.title-color", "title-size": "prop.title-size" } },

    "button.primary": { "kind": "object", "role": "instance", "of": "obj.button",
      "props": { "background": "color.brand", "padding": "space.m", "radius": "radius.m" } },
    "card.default":   { "kind": "object", "role": "instance", "of": "obj.card",
      "props": { "background": "color.surface", "padding": "space.m", "radius": "radius.m",
                 "title-color": "color.brand", "title-size": "size.title" } }
  }
}
```

`compile(store, "card.default")` yields:

```json
{ "background": "#FFFFFF", "padding": 16, "radius": 8, "title-color": "#6C5CE7", "title-size": 24 }
```

Things to notice. The hex `#6C5CE7` exists once, although the naive flat listing of these two components would write it twice (and `16` twice, and `8` twice). Retarget `color.brand` to a new value node and the button and the card title change together – one edit, everywhere, with nothing else touched. The two components share the *same* three property definitions, not copies of them. (The named references here are untyped for brevity; per §2.2 a production document SHOULD give decisions like `color.brand` a typed definition, so a retarget to, say, `v.16` would fail validation instead of silently compiling.) And honestly: nineteen nodes is more lines than the eight assignments of a flat token file – structure has a fixed cost at toy scale. The payoff is the single point of change, machine-checkable consistency, and deduplication that grows with the system instead of against it.

## 7. Non-goals and future work

**Out of scope for the format:** rendering and layout, user interfaces, and the AI layer itself – the translator sits in front of the store and speaks this format; it is not defined by it.

**Deliberately deferred beyond 0.1:** reified property assignments (edges as addressable nodes); definition-level default instances and inheritance cascades; branches ("parallel universes") and merge semantics; time, interaction and state transitions; usage weights beyond freeform `meta`; an annotated compilation mode that carries semantic breadcrumbs alongside plain values (which decision each literal came from, so views can dispatch on meaning without re-walking the graph); a standard library of common definitions (color, distance, spacing, typography); a binary or content-addressed encoding.

## 8. Prior art

Nothing here is without ancestors, deliberately: Ted Nelson's transclusion (content stored once, included by reference), RDF/EAV triples (everything as small facts), content-addressed systems such as git and Unison (identity from content), the W3C Design Tokens format (which stops at values – `.worlds` extends the same instinct to components, screens and rules), and projectional editors (edit the model, compile the views). The contribution of `.worlds` is the small, strict combination – four node kinds, five laws, one compile function – shaped to sit underneath AI translators.

---

*Feedback, implementations and violations of the author's assumptions are welcome. This is version 0.1 of a format, which is another way of saying: it is wrong in ways its author cannot yet see.*
