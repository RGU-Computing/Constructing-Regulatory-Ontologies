# Constructing Regulatory Domain Ontologies Using a Core Ontology and Design Patterns

This repository contains the implementation, prompts, validation rules and ontologies for a study of regulatory ontology construction from text. The approach uses the Core Compliance Ontology (CONR) and 12 ontology design patterns (ODPs) to guide large language models (LLMs) in extracting regulatory knowledge.

We applied the approach to education funding regulations in four jurisdictions. The unified regulatory ontology connects jurisdiction-specific classes through shared superclasses while retaining local conditions, exceptions and other distinctions in the underlying data.

<img src="fig/[model_pipeline.png](https://github.com/RGU-Computing/Constructing-Regulatory-Ontologies/blob/main/pipeline.png)" width="800" alt="Four phases of regulatory ontology construction from document preparation to ontology consolidation">

*Figure 1. The four phases are preparation, retrieval, extraction and validation, and consolidation.*

## Explore the ontology

Open the [unified regulatory ontology](Ontology/unified/Unified%20legislation%20regulatory%20ontology.ttl) in Protégé to inspect classes, individuals and property assertions. The [domain regulatory ontology](Ontology/shared/Domain%20regulatory%20ontology.ttl) shows how jurisdiction-specific classes relate to shared classes and their CONR parents. The [individual jurisdiction files](Ontology/per-jurisdiction/) support inspection of each jurisdiction separately.

The paper uses **CONR**. The archived files retain the earlier `cco:` prefix, file names and namespace IRIs. The shared class identifiers also retain the `Pattern` suffix. For example, the label *Student Role* corresponds to `gro:StudentRolePattern`. Use the identifiers in the Turtle files when writing queries.

### Run a competency question

CQ17 asks under what conditions a given norm applies. In the SPARQL Query tab, run the following query on the unified ontology without enabling additional inference. Leaving `?norm` unbound returns all matching norm and condition pairs.

```sparql
PREFIX cco: <https://www.w3id.org/cco/cco#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
SELECT DISTINCT ?norm ?condition WHERE {
    ?norm a cco:Norm;
        cco:appliesUnder ?condition.
    ?condition a cco:Condition.
}
```

The reference run returned **762 distinct pairs** associated with 710 source provisions. To check an answer, follow the `prov:wasDerivedFrom` links on the returned entities and compare the relationship with the source text.

## Repository contents

| Material | Location |
| --- | --- |
| CONR vocabulary and modelling guidance | [Schema descriptions](Schema%20%26%20Patterns/cco%20schema_v1.json), [ODPs](Schema%20%26%20Patterns/ODP.json), [consolidation patterns](Schema%20%26%20Patterns/consolidation_patterns.md) |
| Extraction prompts | [Provision decomposition](prompts/provision_decomposition.md), [RDF generation](prompts/ontology%20generation.md) |
| Consolidation prompts | [Cross-jurisdiction alignment](prompts/cross_jurisdiction_alignment.md), [shared class naming](prompts/shared_naming.md) |
| Validation constraints | [SHACL shapes](shacl-shapes/cco_shapes.ttl) |
| Saved human assessments | [Archived review files](code/Human%20evaluation%20results/) |

## Run the pipeline

Use Python 3.10 or later and Jupyter. From the repository root, create a virtual environment and install the dependencies.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

The activation command above is for macOS and Linux. On Windows PowerShell, use `.venv\Scripts\Activate.ps1`. Before running the notebooks, check the input paths, output directories, model settings and credentials. Keep API keys out of saved notebooks. Live model calls may incur charges.

1. [Preparation](code/phase1_preparation/). Run document processing and then embedding generation. This produces provision chunks and separate vector indexes for the chunks, CONR schema descriptions and ODP descriptions.
2. [Retrieval](code/phase2_retrieval/). Run schema-based retrieval first. Chunks that pass the schema gate proceed to pattern-based retrieval.
3. [Extraction and validation](code/phase3_extraction_validation/). Run provision decomposition, RDF generation, SHACL validation, then repair and revalidation. The extraction workflow includes deterministic post-processing.
4. [Consolidation](code/phase4_consolidation/). Run deduplication, cross-jurisdiction alignment and shared class construction. Then assemble the jurisdiction-specific ontologies and merge them with CONR, the shared classes and the alignments.

The ontology engineer refines retrieval descriptions and prompts, calibrates retrieval, designs SHACL shapes and repair rules, reviews duplicate pairs and checks selected groups of aligned classes. Reproducing the consolidation results requires the corresponding human decisions.

## Education funding case study

| Jurisdiction | Programme | Provision chunks | Selected chunks | Canonical classes |
| --- | --- | ---: | ---: | ---: |
| United Kingdom | Apprenticeship funding | 1,225 | 543 | 379 |
| Australia | VET Student Loans | 1,055 | 338 | 264 |
| Canada | StudentAid BC | 886 | 321 | 271 |
| United States | Federal Student Aid | 414 | 89 | 86 |
| **Total** | | **3,580** | **1,291** | **1,000** |

### Retrieval and extraction

CONR provides 16 classes, 14 object properties and 8 data properties. We generated BGE-M3 embeddings for the 38 schema descriptions, 12 ODP descriptions and 3,580 provision chunks and stored them in separate Milvus Lite collections.

| Retrieval stage | Candidates per chunk | Minimum score | Maximum retained |
| --- | ---: | ---: | ---: |
| Schema | 8 | 0.60 | 5 |
| Pattern | 5 | 0.60 | 3 |

We excluded chunks shorter than ten words. Generic schema matches alone could not satisfy the schema gate. When corresponding schema matches were absent, we reduced the scores of Funding Allocation by 0.20, Regulatory Authority by 0.08 and Norm Temporal Applicability by 0.08. In total, 1,356 chunks passed the schema gate and 1,291 passed both gates.

DeepSeek-V4-Pro at temperature 0.1 classified 113 selected chunks as non-extractable and generated 1,178 RDF fragments. Initially, 965 fragments (81.9%) passed SHACL validation. After applying six repair rules and revalidating, 1,128 (95.8%) passed. Class deduplication used the passing fragments. Ontology merging retained all 1,178 processed fragments, including the 50 with unresolved violations.

### Consolidation

Exact IRI matching reduced 2,109 class declarations to 1,154 distinct classes. Within each jurisdiction, we compared classes sharing a CONR parent using a cosine similarity threshold of 0.85. The ontology engineer approved 183 of 189 candidate pairs. Union-Find grouped the approved pairs into 83 multi-member clusters, leaving 1,000 canonical classes including singletons.

For cross-jurisdiction alignment, a threshold of 0.70 yielded 949 candidate pairs. Qwen3-32B accepted 362 and rejected 586. One pair remained unassessed after a processing error. The accepted mappings comprised 357 `skos:closeMatch`, three `skos:narrowMatch` and two `skos:broadMatch` statements.

Groups connected by `skos:closeMatch` under the same CONR parent informed shared class construction. We explicitly added `rdfs:subClassOf` statements linking jurisdiction-specific classes to shared superclasses.

## Evaluation

### RQ1. How do schema descriptions and ODP guidance affect RDF fragment quality?

The ablation study used 118 provision chunks and 439 reference facts. All three configurations used DeepSeek-V4.1-Flash-1017 at temperature 0.1. F used the full approach. A1 omitted retrieved CONR schema descriptions from decomposition. A2 removed explicit ODP guidance from both extraction steps.

| Metric | F | A1 | A2 |
| --- | ---: | ---: | ---: |
| Fragments with SHACL targets | 95 | 93 | 98 |
| Final SHACL conformance | 85.26% | 77.42% | 82.65% |
| Source fact coverage, human micro | 61.28% | 55.35% | 57.18% |
| Source fact coverage, human macro | 69.34% | 63.97% | 68.23% |
| Source fact coverage, LLM micro | 61.50% | 57.63% | 56.49% |
| Source fact coverage, LLM macro | 68.88% | 66.49% | 68.31% |
| Overall source faithfulness, human | 48.21% | 49.11% | 49.11% |
| Overall source faithfulness, LLM | 67.86% | 60.71% | 66.07% |

The ablation conformance rates use only parsed fragments containing a SHACL target. The full-corpus pass rate above uses all generated fragments. Micro coverage counts fully represented facts across the sample. Macro coverage averages coverage across chunks. Faithfulness measures whether the source supports the generated assertions.

The archived 59-sample faithfulness review belongs to an earlier evaluation. Its scores do not reproduce the 118-chunk study.

### RQ2. How accurate are the shared classes?

The archived domain ontology contains 69 shared-layer classes. The evaluation covers the **44 shared classes with direct jurisdiction-specific subclasses**. They link 257 jurisdiction-specific subclasses to seven CONR parents. The other 25 classes have no direct jurisdiction-specific subclasses.

| Criterion | Correct | Partial | Incorrect |
| --- | ---: | ---: | ---: |
| Name appropriateness | 41 (93.2%) | 3 (6.8%) | 0 |
| Definition accuracy | 37 (84.1%) | 7 (15.9%) | 0 |
| Parent correctness | 40 (90.9%) | 3 (6.8%) | 1 (2.3%) |

The ontology researcher rated **31 of 44 classes (70.5%)** as correct on all three criteria. To check these counts against the [class review](code/Human%20evaluation%20results/stage5e2_Onto_correctness.csv), filter for `Total_Descendants > 0` and count rows with `Yes` in all three rating columns.

### RQ3. Can the unified ontology answer CONR's design competency questions?

We ran 20 adapted SPARQL SELECT queries on the archived graph using RDFLib 7.6.0 without additional inference. Nine queries returned 1,474 result bindings in total. A binding is a distinct result row within a query. Different queries can retrieve overlapping information.

| CQ | Topic | Rows | Reviewed |
| --- | --- | ---: | ---: |
| CQ03 | Issuing authorities | 13 | 5 |
| CQ05 | Resource allocation | 64 | 5 |
| CQ06 | Norms specified by a regulation | 1 | 1 |
| CQ08 | Permissions applicable to roles | 200 | 5 |
| CQ14 | Norms applicable on 1 January 2026 | 3 | 3 |
| CQ17 | Conditions on norms | 762 | 5 |
| CQ18 | Exceptions modifying norms | 145 | 5 |
| CQ19 | Conditions on exceptions | 146 | 5 |
| CQ20 | Norms, exceptions and their conditions | 140 | 5 |
| **Total** | | **1,474** | **39** |

For each non-empty query, we ordered the bindings by their SHA-256 hash and selected up to five. The ontology engineer checked the 39 sampled answers against their source provisions and rated 13 correct, 11 partial, 13 incorrect and two unclear. Six queries had at least one sampled answer rated correct. These ratings describe the sample only.

Seven of the 11 empty queries required missing links involving roles or regulatory instruments. The other four concerned supersession, validity or the duration of role assignments.

## Licence

See the [MIT licence](LICENSE.md) for the repository terms.
