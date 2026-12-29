# Uberon at a glance

![Uberon overview: Top level; Reused ontologies; Anatomy](overview.svg)

Drawn from Uberon v2026-11-05. Counts include imported terms where the release contains them.

## What is inside

| Layer | Parts |
| --- | --- |
| Top level | Continuants (12), Occurrents (2) |
| Reused ontologies | Gene Ontology (6,917), Cell Ontology (1,484), ChEBI chemicals (778), NCBI Taxonomy (505), PATO qualities (159), Protein Ontology (352) |
| Anatomy | Organs (1,519), Organ systems (66), Tissues (1,858), Skeletal elements (1,888), Vessels (983), Embryonic structures (433), Spaces and surfaces (680), Other structures (4,418) |

## Relationships on the map

- Skeletal elements → `part of` → Other structures
- Gene Ontology → `has primary input` → ChEBI chemicals
- Tissues → `part of` → Other structures
- Gene Ontology → `results in acquisition of features of` → Cell Ontology
- Other structures → `part of` → Organs
- Cell Ontology → `lacks plasma membrane part` → Protein Ontology
- Gene Ontology → `results in development of` → Other structures
- Skeletal elements → `composed primarily of` → Tissues
- Tissues → `part of` → Organs

## Try a query

This lists the largest class families. It works in any SPARQL 1.1 tool.

```sparql
# The classes with the most direct subclasses: a quick way to see how an ontology is organized.
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?children (SAMPLE(STR(?l)) AS ?label) ?class WHERE {
  { SELECT ?class (COUNT(DISTINCT ?child) AS ?children) WHERE {
      ?child rdfs:subClassOf ?class FILTER(isIRI(?class) && isIRI(?child))
    } GROUP BY ?class ORDER BY DESC(?children) LIMIT 12 }
  OPTIONAL { ?class rdfs:label|skos:prefLabel ?l FILTER(LANG(?l) = "" || LANGMATCHES(LANG(?l), "en")) }
} GROUP BY ?class ?children ORDER BY DESC(?children) ?class
```

## Browse the graph

[`webvowl/`](webvowl/) holds a static [WebVOWL](https://github.com/VisualDataWeb/WebVOWL) graph of the main terms. It needs no server code. From the repository root:

```bash
python -m http.server -d docs/overview/webvowl 8000
```

Then open <http://localhost:8000>. It also works as it is on GitHub Pages. WebVOWL keeps its MIT license.
