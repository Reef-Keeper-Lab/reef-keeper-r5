# Build Plan

## Current position

The project foundation was merged in PR #1. On 2026-11-30, the first KH/low-range PO4 source review and candidate bench BOM were documented in [BENCH_VALIDATION.md](BENCH_VALIDATION.md). **Step 1 remains in progress:** exact selected-product SDS, batch/reference certificates, a characterized PO4 matrix, and available mV/volumetric equipment still need to be resolved. All physical build and assay-validation work remains **not started**. Do not change a step to complete based only on documentation, generated code, or synthetic data.

The immediate work package remains **Step 1 plus preparation for Step 2**. Working proposals are a 50 mL manual open-cell KH titration with raw mV acquisition and Tropic Marin 28350 PO4 Pro with a separately calibrated optical readout. Obtain the missing supplier/reference evidence and identify equipment already available before preparing chemical experiments. Dry optical acquisition is separable once electrical compatibility is checked. Preserve the eventual five-analyte goal without purchasing or implementing the entire system now.

These steps organize engineering dependencies, not extra approval ceremonies. Record progress in the existing issue/PR discussion and update this document when a real decision changes.

## 1. Select exact methods and reference materials

For each candidate assay, identify the exact product and current manufacturer protocol. Record sample volume, reagent order and quantity, required reagent-bottle agitation, mixing, timing, endpoint/readout, interferences, storage, open-bottle life, and waste instructions. Record the source URL, revision when present, and actual review date.

Obtain the corresponding SDS before choosing wetted materials or a waste arrangement. Prioritize a manual KH method and low-range PO4 method. Select appropriate reference materials and define their analyte basis, matrix, uncertainty, and preparation requirements. Do not substitute a reagent-activity check bottle for a concentration standard without evidence.

**Deliverable:** bench-ready method notes in `docs/BENCH_VALIDATION.md`, sources, unresolved items, and a minimal candidate purchase list with reasons. Hardware/reagents must be explicitly marked unpurchased and unqualified unless evidence says otherwise.

**Ready to proceed:** the owner can identify the exact safe procedure and required materials; missing information is visible rather than guessed.

## 2. Prepare the manual bench

Select appropriate volumetric tools, reference materials, a suitably checked balance, containers, pH equipment, an optical reader candidate, mixing equipment, low-voltage power, and spill/waste provisions. Match tool capability to the smallest delivered quantities actually being tested.

Verify product availability and prices only when preparing a purchase proposal. Do not buy a full reagent pump bank, final enclosure, or custom PCB at this stage.

**Deliverable:** minimal BOM with quantities, compatibility notes, acquisition status, and the setup actually used.

**Ready to proceed:** safe manual measurements can be made and recorded without automated liquid movement.

## 3. Bring up pH and optical readout

Read sensors without controlling pumps. Fix optical geometry and characterize dark response, sample baseline, saturation, ambient-light sensitivity, reinsertion effects, and acquisition settings. For pH, follow electrode/interface calibration instructions and examine response with nearby motors powered on and off.

Capture raw readings with timestamps and instrument settings. Keep any simulated transport or fake sensor values clearly labeled and separate from experiments.

**Deliverable:** the smallest useful acquisition code and raw stability records; implementation choices belong to the coding agent.

**Ready to proceed:** repeated measurements of unchanged samples are sufficiently stable to investigate assay performance.

## 4. Prove manual KH and low-range PO4

For KH, use checked sample delivery and standardized titrant. Record the titration curve rather than just a guessed endpoint. Select and document a seawater-appropriate calculation; compare against suitable standards across the target range.

For PO4, test blanks and multiple relevant concentrations, control reaction timing, construct the calibration on this optical assembly, and reserve independent samples for verification. Investigate blank discrimination and low-range bias explicitly.

Use `BENCH_VALIDATION.md` for records and evaluation. Do not claim success from a fitted curve alone.

**Deliverable:** reproducible procedures, raw observations, analysis, uncertainty limitations, and a decision on whether the methods merit automation.

**Ready to proceed:** evidence supports the intended use, or the design/range is revised openly. Stop adding hardware to a method that cannot yet measure adequately.

## 5. Qualify liquid delivery

Test candidate pumps or syringes at the actual sample and reagent volumes, tubing lengths, reservoir heights, and idle periods. Measure liquid arriving in the chamber, not commanded steps alone. Examine first delivery after idle, repeated deliveries, bubbles, backlash, residual liquid, and reagent compatibility.

Where gravimetry is used, record density/temperature assumptions, evaporation effects, and balance capability. Summed pulses only validate their combined delivery, not necessarily every individual pulse.

**Deliverable:** calibration and repeatability records for each selected fluid path.

**Ready to proceed:** delivery uncertainty is small enough for the assay error budget under realistic conditions.

## 6. Complete autonomous KH on an isolated source

Integrate sampling, titration, mixing, readout, draining, rinsing, and electrode care. Use an isolated water source and a suitable waste system, not the aquarium. Implement bounded operation and safe startup before allowing unattended cycles.

Compare automated and manual measurements. Run a practical initial endurance series, with 30 cycles as a planning baseline, including restarts and idle periods; cycle count alone is not evidence of accuracy or safety.

**Deliverable:** a functioning KH prototype, raw results, consumption measurements, and documented faults.

**Ready to proceed:** measurement and fault behavior are acceptable; unsupported or failed results are explicitly invalid.

## 7. Automate NO3 and PO4

Implement each checked protocol independently, including reagent-bottle agitation where required. Compare manual preparation, automated reading of manual samples, and fully automated preparation to isolate optical and fluid-handling errors.

Validate after idle periods as well as back-to-back runs. Add shared operation only after each assay works on its own.

**Deliverable:** independently verified automated nutrient assays and actual resource consumption.

**Ready to proceed:** the useful reporting range and calibration limits are established without extrapolation.

## 8. Add Ca and then Mg

Implement exact preparation and titration protocols. Characterize the transition and endpoint, small-volume mixing, optical coverage, and delivered titrant volume. Cap titration time and total reagent quantity.

Do not dilute or rescale an assay merely to make a chamber easier to use. Revalidate any method change. Split chamber functions only when the shared design has a demonstrated limitation.

**Deliverable:** independently validated Ca and Mg titrations with explicit failure/out-of-range behavior.

**Ready to proceed:** results remain acceptable both independently and in realistic assay sequences.

## 9. Validate washing and carryover

Test high-to-low samples and cross-assay sequences, including low PO4 after other reagent systems and small-volume assays after larger samples. Compare with independently cleaned controls. Evaluate blank changes, residual volume, and dilution.

Optimize rinsing from evidence, not an arbitrary fixed number of washes. Do not inject rinse water into reagent paths without a validated re-priming procedure.

**Deliverable:** qualified rinse procedures, sequence restrictions where needed, and measured per-assay sample, reagent, rinse, and waste volumes.

**Ready to proceed:** carryover and residual-volume effects fit within the measurement error budget.

## 10. Add scheduling and durable records

Use local scheduling and one assay at a time for shared resources. Prevent uncontrolled catch-up after downtime. Store method/calibration versions, timestamps, validity, reagent information, and sample-water removal alongside the results.

Use explicit states such as `VALID`, `BELOW_RANGE`, `ABOVE_RANGE`, and `INVALID`. Do not represent failure as zero or a stale reading. On restart, invalidate the interrupted assay and recover only when liquid-state and waste conditions permit.

**Deliverable:** scheduling, a minimal local interface, exports, and focused software tests.

**Ready to proceed:** normal and interrupted workflows preserve truthful results and safety boundaries without cloud dependence.

## 11. Integrate the enclosure and verify faults

Finalize accessible wet/dry layout only after actual component and bottle requirements are known. Test leaks, full waste, empty source/reagent, sensor failure, stalled delivery, power interruption, and network loss. Verify siphon behavior across relevant source levels.

Do not postpone basic protections until this step; this is the integrated verification of protections introduced earlier. Record what actually happened in each test.

**Deliverable:** assembled prototype, fault evidence, maintenance instructions, and remaining limitations.

**Ready to proceed:** observed faults do not cause uncontrolled dispensing, overflow, source draining, or false valid measurements.

## 12. Begin supervised aquarium trials

The owner decides when to connect the instrument. Start with observed KH tests and measured water removal, then enable a limited schedule before adding other assays. Keep an independent comparison method and an immediate way to isolate the instrument.

A provisional schedule is KH twice daily, Ca three times weekly, Mg twice weekly, and NO3/PO4 every other day. This is a planning proposal, not a requirement or an accuracy claim. Reconsider it using actual water/reagent consumption and the aquarium's needs.

Track total saltwater removal separately from evaporation. Verify actual system volume and use human-controlled compensation initially. No automatic aquarium dosing is introduced by completing this step.

**Deliverable:** real operating records, maintenance needs, comparison results, and an owner decision on continued use.

## Purchase sequence

Purchase only the minimal method/readout bench equipment first, then the qualified components for autonomous KH, then the remaining proven assays and enclosure. Candidate names do not constitute approval to purchase.

## Handoff convention

Use the existing issue or PR to state the current step, completed changes, actual checks, unverified assumptions, and the next action. Keep all persisted notes in English. Do not create parallel status documents or mark wet-lab work complete from software-only tests.
