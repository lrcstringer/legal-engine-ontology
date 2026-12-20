# Legal Engine ontology

A six-layer, jurisdiction-invariant OWL-DL ontology with SHACL shape libraries, for describing the
structure of a legal argument so that every element stays anchored to the source text it came from.

Permanent namespace: **`https://w3id.org/legal-engine/`**

| File | Contents | Namespace |
|---|---|---|
| [`legal-engine.ttl`](legal-engine.ttl) | Spine ontology, layers L0 (foundational), L1 (legal relations), L2 (norms, sources, time), L2.5 (values and balancing), L3 (argument), L4 (document and discourse) | `spine#`, `l0#` … `l4#` |
| [`descriptive.ttl`](descriptive.ttl) | Descriptive vocabulary for ingested judgments (parties, representation, citations) | `desc#` |
| [`shapes.ttl`](shapes.ttl) | SHACL spine shapes: anchoring, Hohfeld correlatives, voices | `shapes/spine#` |
| [`shapes-extended.ttl`](shapes-extended.ttl) | SHACL extended shapes: argument structure, attacks, facts and rule elements | `shapes/ext#` |
| [`shapes-tbox.ttl`](shapes-tbox.ttl) | SHACL shapes for domain extensions | `shapes/tbox#` |
| [`scheme-catalogue.ttl`](scheme-catalogue.ttl) | Argumentation schemes and their critical questions | `catalogue/scheme#`, `catalogue/cq#` |
| [`legal-engine-context.jsonld`](legal-engine-context.jsonld) | JSON-LD context | `context` |

Ontology version: 0.4.

## Licence

Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
You may share and adapt these files for any purpose, provided you give appropriate credit. Full text: [`LICENSE`](LICENSE).
