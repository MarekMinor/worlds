# Worlds

A living design-system brain: one graph where every fact about a product exists exactly once, an AI editor that translates human intent into exact, validated graph mutations, and views (screens, tokens, trees, code) compiled from the graph on demand.

Change a rule once, and everything that should change changes everywhere — nothing else does. Branch the entire system into parallel universes and compare them side by side. An AI working on top of this graph cannot go off-system, because the graph is the truth it must obey.

## The three parts

1. **The notebook** — the graph store. Nodes stored once as Definitions and Instances; everything else is a reference.
2. **The hands** — the AI editor. Messy human intent in, exact diffable mutations out, approved by you.
3. **The windows** — the views. Every artifact is a compilation of the graph from a chosen observer.

## Status

Day zero. The `.worlds` format — four node kinds, five laws, one compile function — is specified in [SPEC.md](SPEC.md) (v0.1 draft). It distills a working 2022–2023 prototype (worlds-d), whose original model and compile algorithm are recorded in [docs/prototype-notes.md](docs/prototype-notes.md). No implementation exists yet.

## Lineage

Fifth implementation of a research project running since 2017 (worlds-zero, worlds-b, worlds-c, worlds-d — private). The prior work proved the model; this repo adds the two missing organs: mutation with validation, and an AI front-end.
