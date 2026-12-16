# Linked.Archi Core

Core provides the shared RDF vocabulary for architecture models, their diagrams, and visual notation. The published documentation and RDF are available at [meta.linked.archi](https://meta.linked.archi/).

| Source | Published asset | Purpose |
| --- | --- | --- |
| [`core-onto.ttl`](core-onto.ttl) | [Core](https://meta.linked.archi/core) | Model concepts, relationships, views, and presentation contexts |
| [`core-shapes.ttl`](core-shapes.ttl) | [Core shapes](https://meta.linked.archi/core-shapes) | SHACL constraints on model data |
| [`core-vis-onto.ttl`](core-vis-onto.ttl) | [CoreVis](https://meta.linked.archi/core-vis) | Diagrams, styles, and notation vocabulary |
| [`core-vis-shapes.ttl`](core-vis-shapes.ttl) | [CoreVis shapes](https://meta.linked.archi/core-vis-shapes) | SHACL constraints on diagrams and notation |
| [`core-notation.ttl`](core-notation.ttl) | [Core notation](https://meta.linked.archi/core-notation) | Shared notation descriptors |
| [`core-viewpoints.ttl`](core-viewpoints.ttl) | [Core viewpoints](https://meta.linked.archi/core-viewpoints) | Framework-independent viewpoints |
| [`core-deliverable-templates.ttl`](core-deliverable-templates.ttl) | [Core deliverable templates](https://meta.linked.archi/core-deliverable-templates) | Templates for architecture deliverables |
| [`core-questions.ttl`](core-questions.ttl) | [Core questions](https://meta.linked.archi/core-questions) | Reusable SPARQL questions |

All `owl:imports` in these files can be resolved from the local sources. [`module.json`](module.json) lists their canonical namespaces and the site mount for the [shared marker SVGs](icons/markers/). The RDF headers record each asset's version.

Changes follow the [contributor rules](https://github.com/linked-archi/meta-index/blob/main/AGENTS.md) of `meta-index`, which validates these files and builds [meta.linked.archi](https://meta.linked.archi/) from them.

See [presentation metadata for metamodel authors](presentation-metadata.md) for SHACL groups, field order, and labels. See the [licence notes](LICENSE.md) for per-asset terms.
