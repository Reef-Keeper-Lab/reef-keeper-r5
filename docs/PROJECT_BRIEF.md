# Project Brief

## Objective and current evidence

Build Reef Keeper R5 under the Reef Keeper Lab project: an experimental scheduled analyzer for an approximately 90 L reef aquarium. The owner-reported volume is a planning input, not a measured effective water volume.

Current evidence is limited to planning and the KH/PO4 source review in [BENCH_VALIDATION.md](BENCH_VALIDATION.md). No components have been qualified, no experimental data have been collected, and no instrument performance is established by these documents.

The initial success condition is trustworthy measurement and explicit failure reporting, not automatic chemical correction of the aquarium.

## Initial scope

The eventual first usable version should acquire a fresh sample for each assay, dispense reagents, mix, read the reaction, determine validity, drain, rinse, and store timestamped results. It should support local manual operation, calibration, separate schedules, and history export without requiring a cloud service.

Excluded initially: aquarium dosing control, automated saltwater compensation, remote Internet control, a native mobile app, a custom PCB, and a mass-production enclosure. Do not add them as dependencies of the bench prototype.

## Proposed measurement objectives

These are engineering targets from planning, not demonstrated accuracy or manufacturer specifications. Report repeatability and bias separately. Reference uncertainty, matrix effects, blank behavior, and day-to-day drift must be considered before judging compliance.

| Analyte | Initial validation range | Proposed absolute mean-bias limit | Proposed repeatability target |
| --- | --- | --- | --- |
| KH | 6-12 dKH | 0.2 dKH | Sample standard deviation <= 0.1 dKH |
| Ca | 350-500 mg/L as Ca | 20 mg/L | Sample standard deviation <= 10 mg/L |
| Mg | 1100-1500 mg/L as Mg | 60 mg/L | Sample standard deviation <= 30 mg/L |
| NO3 | 2-30 mg/L as NO3 | Greater of 1 mg/L or 10% of reference | Relative standard deviation <= 5%; assess absolute spread near the low end |
| PO4 | 0.02-0.30 mg/L as PO4 | Greater of 0.02 mg/L or 10% of reference | Sample standard deviation <= 0.01 mg/L |

These targets do not establish a detection limit or quantification limit. In particular, the proposed PO4 error allowance near the lower bound cannot itself prove useful discrimination from a blank. Resolve the usable reporting range from experimental evidence before enabling numeric low-range results.

Keep analyte basis explicit. Results for nitrate-nitrogen, phosphorus, total phosphorus, or total hardness are not interchangeable with the target quantities. Record any conversion and its source. Do not infer KH from a single pH reading.

## Starting architecture: provisional

| Function | Starting approach | Evidence needed before commitment |
| --- | --- | --- |
| KH | Acid titration with pH monitoring | Reference recovery, endpoint calculation, sample volume, electrode behavior |
| Ca and Mg | Separate color-endpoint titrations | Exact reagent protocols, small-volume mixing, endpoint detection, delivered titrant volume |
| NO3 and PO4 | Reaction color measured optically | Blanks, matrix-matched calibration, independent verification, timing, low-range performance |
| Fluid handling | Fresh sample per assay; dedicated reagent paths initially | Delivery repeatability, residual volume, carryover, leak and siphon behavior |
| Controller | Local development board, with ESP32-S3 as a candidate | Required interfaces, electrical isolation, safe startup, suitable software support |
| Chemistry chambers | One KH chamber and one shared optical chamber initially | Compatibility across sample volumes and assays; split the optical chamber only if evidence requires it |

Candidate families from planning include commercial liquid Ca/Mg/NO3 test reagents, a low-range phosphate color test, a dedicated pH interface, a spectral or multi-channel optical sensor, and stepper-driven syringe delivery for titration. These are not an approved bill of materials. The first KH/PO4 source-reviewed proposals, candidate BOM and remaining exact-product/SDS/reference gaps are recorded in [BENCH_VALIDATION.md](BENCH_VALIDATION.md); source review is not component or assay qualification.

## Operating constraints

Reacted sample must never return to the aquarium. Reagent and waste arrangements must follow checked chemical compatibility and disposal requirements; a shared waste bottle is not assumed safe.

Keep electrical equipment separated from wet components. Provide appropriate bounded operation, leak detection, waste-capacity checks, anti-siphon protection, and safe actuator startup before unattended liquid movement. Failure recovery must not worsen a leak or overflow.

Record all aquarium water removed, including line refreshes and sample-water rinses. Freshwater evaporation replacement must not silently compensate for saltwater removed by testing. Any compensation strategy remains under human control in the initial version.

Use local data and a local interface first. Do not expose actuator controls directly to the Internet. Treat this public repository as unsuitable for credentials, private network configuration, or personal details.

## Decisions still open

1. Exact methods, reagent protocols, reference materials, and waste compatibility.
2. Qualified optical geometry, chamber volumes, and useful low-range PO4 performance.
3. Qualified pumps, valves, tubing, electrode, electronic interfaces, and reagent mixing.
4. Actual per-assay water/reagent consumption and safe scheduling for the aquarium.
5. Firmware/toolchain choice, project license, and later enclosure design.

Resolve these through the relevant build step. Do not invent specifications or create a separate governance system for them.

## Responsibility

ChatGPT supports the objective, scope, decisions, and acceptance interpretation. Coding agents choose technical implementation and testing within that scope. The owner approves purchases and performs or supervises physical work, and retains control over merge, release, deployment, aquarium connection, and rollback.
