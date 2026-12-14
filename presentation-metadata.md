# Presentation metadata for metamodel authors

S01, 2026-11-24. This is the RDF contract for Studio A4 and consumers; Studio A2–A4 implementation is tracked in
the Studio. The workspace and la-gram load the same assets. Presentation metadata fills existing screen regions;
it does not define a screen layout or introduce application settings for changing a metamodel.

| Content | Author it on | Terms |
|---|---|---|
| Section | a named `sh:PropertyGroup` | `rdfs:label` with language tags, numeric `sh:order` |
| Field | a property shape of an applicable node shape | `sh:path`, multilingual `sh:name`, `sh:group`, numeric `sh:order` |

Sections, names and ordering reuse [SHACL's non-validating characteristics](https://www.w3.org/TR/shacl/#nonValidation).
Put display annotations in the metamodel's own shapes. Core defines concepts and their shared constraints.

Every metamodel uses its existing RDF labels. Tools read language-tagged `skos:prefLabel` and `rdfs:label` from
the ontology for concepts and from SKOS for taxonomy axes and groups. They select the preferred language from the
labels the assets provide. A general element heading uses the existing `arch:Element` class label. This contract
applies equally to bundled, published and organisation-authored metamodels. Studio authors edit those source labels
and language tags. Application translations cover navigation and commands.

```turtle
@prefix sh: <http://www.w3.org/ns/shacl#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .
@prefix am4: <https://meta.linked.archi/archimate4/onto#> .
@prefix ex: <https://example.org/metamodel/presentation#> .

ex:Overview a sh:PropertyGroup ; rdfs:label "Overview"@en ; sh:order 1 .
ex:ComponentShape a sh:NodeShape ; sh:targetClass am4:ApplicationComponent ;
    sh:property ex:NameField .
ex:NameField a sh:PropertyShape ; sh:path skos:prefLabel ;
    sh:name "Name"@en ; sh:group ex:Overview ; sh:order 1 .
```

Studio projects preserve group IRIs, field paths and all language-tagged names on import and
regeneration. An extension declares its own shapes in its own asset set and pins its base; it does not rewrite
base files. The platform versions and serves the generated RDF. No second generator belongs in the workspace.

Read sections by group order, then fields by field order. Compare numeric values, not lexical strings; equal
orders use stable IRI/path order. Missing order follows explicit orders. A missing section goes in the generic
properties region. The model declaration determines which assets a tool loads. For each label it uses the requested language,
then its base language, English, an untagged label, or an available label. Fields and sections still follow
the shapes of the selected resource.

Applicable shapes include the type's superclasses, `sh:node` and `sh:and`. Constraints are cumulative. Missing
annotations on a narrowing shape do not erase inherited annotations. Multiple independent declarations of a path
must agree on presentation. A consumer reports ambiguity before selecting a label or order. A future explicit override policy requires a shared contract, not a workspace setting.

Use the metamodel's SHACL findings to show which declared constraints need attention. Presence of a value
alone says little about model quality. The workspace has no generic completeness score. A domain that needs
a specific measure can define and justify it separately.

The bundled ArchiMate 4.0 example declares **Overview → Name** and **Documentation → Definition**. Its
existing naming targets still exclude junctions. Definition is an optional displayed field. Lifecycle,
subscription, status and tag regions show empty states unless the chosen assets supply those fields.
