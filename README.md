## <img src="axiomata/mark.svg" width="26" alt="Thompson Axiomata logo"> Uberon · Independent study guide

[Explore Uberon in WebVOWL](https://webvowl.thompsonaxiomata.com/#uberon-official) · [Educational extract](https://webvowl.thompsonaxiomata.com/#uberon-heart) · [Explore the Atlas record](https://thompsonaxiomata.com/atlas/record/uberon/) · [Publisher resource](https://github.com/obophenotype/uberon) · [Official documentation](https://obophenotype.github.io/uberon/)

v2026-11-05 · 2026-11-05 · Uberon contributors. Includes 16,434 UBERON identifiers plus imported classes. [Publisher download](https://github.com/obophenotype/uberon/releases/download/v2026-11-05/uberon.owl) Search the index by name or identifier. WebVOWL displays one neighborhood at a time.

<a href="axiomata/ontology-map.svg"><img src="axiomata/ontology-map.svg" alt="Uberon architecture: top level, reused ontologies, anatomy"></a>

**[Starter kit](axiomata/README.md)**: load it into Oxigraph and run sample queries.

<p align="center"><a href="https://thompson-axiomata.github.io/uberon/"><img src="https://raw.githubusercontent.com/thompson-axiomata/uberon/axiomata-docs/webvowl.png" width="860" alt="WebVOWL graph of Uberon, 32 of its best-connected classes"></a></p>

| | |
|---|---|
| **Documentation** | [Term reference with embedded WebVOWL](https://thompson-axiomata.github.io/uberon/) · 15,338 classes, 0 properties |
| **Persistent IRI** | <http://purl.obolibrary.org/obo/uberon.owl> ([OBO PURL](https://obofoundry.org/id-policy)) |
| **Thompson Axiomata namespace** | <https://thompsonaxiomata.com/ns/uberon> |
| **Atlas record** | <https://thompsonaxiomata.com/atlas/record/uberon/> |
| **License** | [CC BY 3.0](https://obofoundry.org/ontology/uberon.html) |

Identify anatomical structures across species. Pair a tissue with its resident cell type while preserving their distinct identities.

```mermaid
flowchart LR
    A["Heart valve"] -->|"part of"| B["Heart"]
    B -->|"part of"| C["Circulatory system"]
```

*Illustrative relationships in plain language. Consult the publisher for formal definitions and reuse terms.*

This Thompson Axiomata fork follows [obophenotype/uberon](https://github.com/obophenotype/uberon) at [`ccb07bf73a`](https://github.com/obophenotype/uberon/commit/ccb07bf73a994d451e0eea9ee6b08a3a9ad5ae03). The diagram and links are independent additions by [Thompson Axiomata](https://thompsonaxiomata.com/atlas/).

<p><img src="https://raw.githubusercontent.com/thompson-axiomata/uberon/axiomata-docs/resources/brand-mark.svg" width="20" alt=""> Guide by <a href="https://thompsonaxiomata.com/about?utm_source=github&utm_medium=readme&utm_campaign=uberon">Brent Alexander Thompson</a>, <a href="https://thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=uberon">Thompson Axiomata LLC</a> · <a href="https://thompsonaxiomata.com/services/ontology-development?utm_source=github&utm_medium=readme&utm_campaign=uberon">Ontology development</a> · <a href="https://thompsonaxiomata.com/services/permanent-identifiers?utm_source=github&utm_medium=readme&utm_campaign=uberon">Permanent identifiers</a> · <a href="https://learn.thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=uberon">Learn</a> · <a href="https://thompsonaxiomata.com/contact?utm_source=github&utm_medium=readme&utm_campaign=uberon">Book a call</a></p>

---

![Build Status](https://github.com/obophenotype/uberon/workflows/CI/badge.svg)
<!--[![DOI](https://zenodo.org/badge/13996/obophenotype/uberon.svg)](https://zenodo.org/badge/latestdoi/13996/obophenotype/uberon)-->
[![Powered by the ODK](https://img.shields.io/static/v1?label=Powered%20by&message=ODK&color=blue&style=flat&logo=data:image/png;base64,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)](https://github.com/INCATools/ontology-development-kit)
[![Powered by the ROBOT](https://img.shields.io/static/v1?label=Powered%20by&message=ROBOT&color=green&style=flat)](http://robot.obolibrary.org/)
<a href="http://dashboard.obofoundry.org/dashboard/uberon/dashboard.html"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FOBOFoundry%2Fobo-dash.github.io%2Fgh-pages%2Fdashboard%2Fuberon%2Fdashboard-qc-badge.json" /></a>
<a href="http://dashboard.obofoundry.org/dashboard/uberon/dashboard.html"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FOBOFoundry%2Fobo-dash.github.io%2Fgh-pages%2Fdashboard%2Fuberon%2Fdashboard-score-badge.json" /></a>

# Uberon - a multi-species anatomy ontology

This repository contains the ontology *source*, and is primarily of
relevance to Uberon editors/developers.

For an overview of the ontology, plus usage instructions on how to
download the compiled versions of the ontology, please visit
[uberon.org](http://obophenotype.github.io/uberon/).

## A note on the taxonomic scope of Uberon

Uberon has a set of upper level terms that are universal. These are indicated with the [common_anatomy](http://purl.obolibrary.org/obo/uberon/core#common_anatomy) tag. However, 
Uberon editors will not take requests for terms from outside of the Metazoa. Plant anatomy term requests should be directed to the [PO](https://obofoundry.org/ontology/po.html), fungal anatomy terms to [FAO](https://obofoundry.org/ontology/FAO.html).  
Uberon also gives preference to anatomy term requests for vertebrates over invertebrates. Wherever possible term requesters are encouraged to work directly with existing invertebrate anatomy ontologies to get the terms they need.

## Content

This repository contains the editors version of the ontology
(src/ontology/uberon-edit.obo), and the material required to make a release.

## GitHub Actions Triggers

To trigger an automated human readable diff, add the following tag to a comment in your pull request: #gogoeditdiff

## Editors:

See the file [README-editors.txt](bridge/../README-editors.txt)

See the [Standard Operating Procedure for Uberon Curators](bridge/../docs/uberon-editor-sop.md).
