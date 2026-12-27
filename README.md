# Tailored Medication

[Explore implemented checks](#what-is-implemented) · [Read limitations](#current-boundary) · [Review safety scope](#scope-and-safety)

A safety-first, research-oriented foundation for clinician-supervised precision-medication research. The runnable Phase 1 core reconciles medication-product and molecular-entity data without autonomous prescribing, novel-drug release, or unsupervised manufacturing.

![Tailored Medication quick reference showing how to follow a source record](docs/previews/quick-reference.jpg)

*Quick reference · Save [the interactive guide](docs/previews/guide.html) and open it locally to copy the example. Follow the setup steps below first.*

## Trace one field to its source

```mermaid
flowchart LR
    A["Fixture"] --> B["Record matching"] --> C["Source evidence"]
    B --> D["Review queue"]
    style A fill:#16324f,stroke:#16324f,color:#fff
    style C fill:#d1fae5,stroke:#0f766e,color:#134e4a
```

Run `node scripts/resolve.mjs fixtures/aspirin.json` after setup. Pick one returned field and inspect its provenance. Check how the record distinguishes a product from its molecular entity. Use the fixture only for data review.

## What is implemented

- A canonical record that keeps clinical products separate from molecular entities.
- Explicit product crosswalks and product-to-molecule relationships; shared names never create identity edges.
- Deterministic reconciliation with field-level provenance, confidence, conflicts, and review routing.
- Versioned, replayable offline candidate snapshots for reproducible local runs.
- Bounded adapters for RxNorm/RxNav, DailyMed, PubChem, and ChEMBL; a licensed-source boundary for DrugBank.
- A local safety gate that reports whether checks pass but never authorizes a clinical workflow.
- A dependency-free Node.js reference implementation with a 17-test suite.

## Quick start

```text
node --test
node scripts/demo.mjs
node scripts/resolve.mjs fixtures/aspirin.json
```

Requirements: Node.js 18 or newer. There are no runtime dependencies and no installation step; download the repository and run the commands above. The demo and resolver are fully offline and read `fixtures/aspirin.json`. They intentionally end with a blocked safety decision because no clinician or pharmacist has reviewed the fixture. Pass another snapshot path to `scripts/resolve.mjs` to replay it locally.

The live adapters use public APIs only when called explicitly. Their results are marked `proposed`, include source-version and retrieval-time metadata, and are bounded by a request timeout. They must be verified and stored as governed snapshots before downstream use.

## System shape

```mermaid
flowchart LR
  FHIR[FHIR clinical data] --> Twin[Patient digital twin]
  OMICS[Genomics / omics] --> Twin
  RX[RxNorm + DailyMed] --> Resolve[Medication resolver]
  CHEM[PubChem + ChEMBL] --> Resolve
  DB[DrugBank licensed feed] --> Resolve
  Resolve --> KG[Provenance knowledge graph]
  Twin --> Evidence[Evidence & PGx engine]
  KG --> Evidence
  Evidence --> Gate[Clinician + safety gate]
  Gate --> Monitor[Monitoring plan & feedback]
  Gate -. future, validated only .-> Manufacture[Compounding / manufacturing]
```

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), [docs/DATA-SOURCES.md](docs/DATA-SOURCES.md), and [docs/SAFETY.md](docs/SAFETY.md).

## Current boundary

This repository is a local reconciliation and evidence-boundary library, not a complete clinical platform. Genomics, pharmacogenomics, microbiome, digital-twin, PK/PD, FHIR/OMOP, patient storage, and manufacturing workflows remain future integration contexts. A local open-source LLM may eventually summarize already-verified evidence through a loopback-only adapter, but it must not establish medication identity, invent evidence, choose therapy, or authorize a prescription.

## Scope and safety

This repository is not medical advice, a prescribing system, or a manufacturing control system. Clinical recommendations require validated evidence, jurisdiction-specific governance, a licensed clinician, pharmacist verification, and patient-specific review. Molecular designs are research hypotheses until preclinical, clinical, regulatory, and quality validation is complete.


A local safetyGate result is never clinical authorization, even when its checks pass. A trusted service must authenticate reviewers, verify evidence provenance, and authorize any downstream workflow.