# Agent Instructions

These instructions apply to all work in this repository and to project work recorded on GitHub. Read any applicable, more-specific `AGENTS.md` before editing a subdirectory.

## Language: English for all persisted project work

**Write and store all agent-authored project content in English.** This includes:

- Documentation, research notes, implementation plans, decisions, progress notes, experiment records, validation reports, and handoffs.
- Source-code comments, docstrings, test descriptions, configuration explanations, and human-readable application messages.
- GitHub issue and pull request titles, descriptions, comments, reviews, commit messages, and release notes.

Use English names for newly introduced files, branches, and identifiers where naming is under project control. Preserve existing technical identifiers, commands, paths, units, vendor names, and verbatim external evidence. Where an external source is not in English, preserve the necessary original evidence and explain it in English; do not rewrite raw measurements or original errors to satisfy a language rule.

Direct conversation with the project owner remains Vietnamese unless they request another language. Before persisting information from that conversation to GitHub, translate the authored project record into English. Do not create parallel Vietnamese copies of project documentation unless explicitly requested.

## Read first and stay within scope

Read `README.md`, `docs/PROJECT_BRIEF.md`, and the current stage in `docs/BUILD_PLAN.md` when available. For measurement work, also read `docs/BENCH_VALIDATION.md`. The initial bootstrap may contain only this file.

Reef Keeper Lab is the project; Reef Keeper R5 is the device. R5 refers to five target measurements, not a fifth-generation product. The initial system is an experimental scheduled analyzer for KH, Ca, Mg, NO3, and PO4. It is not a validated instrument or an aquarium dosing controller.

Prefer the smallest change that addresses the current objective and an evidenced risk. Reuse existing tools and libraries where suitable. Do not introduce speculative services, frameworks, abstractions, cloud dependencies, custom PCBs, or extra approval workflows. Do not implement all five assays before proving the bench methods.

ChatGPT supports product scope, planning, decisions, and acceptance. Coding agents own technical design, implementation, tests, and fixes within the agreed scope. The human owner decides purchases, physical experiments, aquarium connection, merges, releases, deployment, and rollback. Do not merge, enable auto-merge, deploy, or actuate connected equipment without explicit authorization for that action.

## Measurement integrity

- Distinguish proposed targets, assumptions, simulations, and measured results. Never claim wet-bench validation from code, a simulation, a vendor specification, or a single comparison with a hobby test kit.
- Record sources and revision/access information when a manufacturer instruction or safety document is actually reviewed. Do not invent source verification, calibration constants, prices, stock availability, measurements, or completed tests.
- Preserve raw observations and link derived results to the method version, calibration, reagent lot, reference sample, units, and processing code where applicable. Label synthetic data explicitly and keep it separate from experimental evidence.
- Specify the analyte basis: nitrate as NO3, phosphate as PO4, and alkalinity as dKH for reported aquarium results. Record conversions explicitly; do not silently substitute nitrogen, phosphorus, or total phosphorus results.
- A failed or out-of-range assay must not become a valid numeric zero. Retain explicit validity states and timestamps. Do not silently clip, extrapolate, or replace failed results with older values.
- Do not change sample volumes, reagent ratios, reaction times, endpoints, or shared-fluid paths without assessing and rechecking the measurement method.

## Safety boundaries

The initial scope is measurement, logging, and local operation only. No automatic aquarium dosing, saltwater compensation, or cloud control.

Never return reacted samples or reagent-contaminated liquid to the aquarium. Follow the exact reagent instructions and Safety Data Sheets (SDS) for materials, handling, storage, waste compatibility, and disposal; do not assume different wastes can be combined. Wet-bench work requires appropriate physical supervision and equipment.

Before autonomous fluid operation, provide bounded pump operation and appropriate leak, waste-capacity, anti-siphon, and startup safeguards. Actuators must default to a safe off state. An interrupted assay is invalid; recovery must not blindly resume dispensing or rinse into a full waste container. Protect pH electrodes according to their manufacturer instructions.

Track all aquarium water removed, including line flushing and sample rinses. Do not treat removed saltwater as evaporation to be replaced automatically with freshwater. Verify the actual system water volume before using compensation calculations.

Do not publish credentials, Wi-Fi passwords, access tokens, private network details, personal information, or unreviewed third-party proprietary material. Treat this repository as public.

## Delivery and handoff

Inspect the current branch, instructions, and existing work before changing files. Preserve unrelated changes. Use a focused branch and pull request for substantive work; do not rewrite history or push directly to the default branch unless explicitly authorized. The empty-repository initialization is a one-time bootstrap, not continuing permission for direct pushes.

Run checks appropriate to the change and report the commands, results, and limitations honestly. Documentation-only changes do not imply firmware, electrical, or wet-bench tests have passed. A handoff should state what changed, what was actually checked, what remains unverified, and the next concrete action.

Use the existing documents and issue/PR discussion instead of adding duplicate tracking systems. Update a document when its underlying decision changes, not merely to create process. Optional improvements are not blockers without a demonstrated correctness or safety problem.
