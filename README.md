# Reef Keeper R5

**Reef Keeper Lab** is the project. **Reef Keeper R5** is the experimental device: a scheduled aquarium-water analyzer targeting **KH, Ca, Mg, NO3, and PO4**. R5 means five target measurements, not a fifth-generation product.

> **Status: foundation merged; KH/PO4 source review and bench preparation in progress.** No hardware, firmware, assay accuracy, or aquarium deployment has been validated. This repository must not be treated as a build-ready or aquarium-safe instrument design.

## Language and agent instructions

**All project content authored and stored in this repository or on GitHub must be in English.** This includes research, implementation notes, experiment records, issues, pull requests, reviews, and commit messages. Read [AGENTS.md](AGENTS.md) before working on the project. Direct conversation with the owner remains Vietnamese unless requested otherwise.

## What we are building

The initial goal is a locally operated device that takes a fresh sample, performs the selected chemical assay, checks validity, records the result, and sends reacted liquid to an appropriate waste container. Separate schedules will be supported for each analyte after the methods and fluid system work reliably.

The starting design hypothesis uses a dedicated pH-monitored titration chamber for KH and an optical chamber for the other assays. Chamber count, chemistry, electronics, and pump selection remain provisional until bench evidence supports them.

**The first version measures and records only.** Automatic aquarium dosing, automatic saltwater replacement, cloud services, a mobile app, and a custom PCB are outside the initial scope.

## Start here

| Document | Purpose |
| --- | --- |
| [Agent instructions](AGENTS.md) | Language, scope, evidence, safety, and delivery rules |
| [Project brief](docs/PROJECT_BRIEF.md) | Product objective, proposed performance targets, constraints, and open decisions |
| [Build plan](docs/BUILD_PLAN.md) | Ordered work from method selection to supervised aquarium trials |
| [Bench validation](docs/BENCH_VALIDATION.md) | How to prepare and evaluate the first experiments without inventing evidence |

## Immediate work

The first source review proposes **manual 50 mL KH titration with raw electrode mV acquisition** and **Tropic Marin 28350 PO4 Pro with an independently calibrated optical readout**. See [Bench validation](docs/BENCH_VALIDATION.md) for checked sources, a minimal candidate BOM and unresolved SDS/reference information. Obtain the exact selected-product documents and identify available equipment before chemical trials; no wet-bench accuracy has been established. Do not purchase a full pump bank or implement all five assays yet.

The full five-analyte system is the destination, not the next coding task. No purchase, experiment, or remote device actuation is authorized merely by listing a candidate in these documents.

## Repository layout

```text
AGENTS.md
README.md
docs/
  PROJECT_BRIEF.md
  BUILD_PLAN.md
  BENCH_VALIDATION.md
```

Add `hardware/`, `firmware/`, `analysis/`, and `data/` when real work produces content for them. Do not add placeholder systems or empty modules simply to match a future architecture.

## Validation and contribution

There is no application build or test suite yet. Review the documents for consistency; do not report firmware or wet-bench tests as passed. Subsequent changes should use a focused branch and pull request, with checks and unverified items clearly stated. The human owner retains merge, deployment, and physical-experiment authority.

No project license has been selected. Do not assume open-source licensing or import third-party code without checking its license and the intended project use.
