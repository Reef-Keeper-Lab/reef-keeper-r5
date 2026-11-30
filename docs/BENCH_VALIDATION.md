# Bench Validation

## Status and purpose

**Status: planning only; no wet-bench results exist.** This document is an experiment-design starting point, not an executable chemical protocol. Exact reagent instructions, reference materials, SDS, and an appropriate physical setup must be established before liquid experiments begin.

The first aim is to determine whether manual KH titration and low-range PO4 optical measurement are worth automating. The first experiment should not depend on a complete machine.

## Method selection record

For each selected method, add a concise record here rather than building another tracking system:

| Field | Information to capture |
| --- | --- |
| Assay and reported quantity | Exact analyte, units, and chemical basis |
| Method identity | Reagent product, instruction revision, and internal method version |
| Source review | Manufacturer protocol URL, SDS URL, actual access date, and unresolved conflicts |
| Sample and reagents | Volumes, order, preparation, mixing/agitation, timing, and endpoint |
| Conditions | Matrix/salinity, temperature, interferences, storage, and open-bottle limits |
| Reference | Material identity, assigned value, uncertainty, matrix, lot, and expiry |
| Waste and equipment | Checked material compatibility, separation, collection, and disposal |

The planning conversation mentioned commercial liquid Ca/Mg/NO3 kits and a low-range phosphate color kit. These remain candidate families. No manufacturer's current protocol or SDS has been verified as part of this repository bootstrap. Do not copy remembered quantities or times into executable firmware as established facts.

Do not prepare dangerous concentrated chemicals or substitute a homemade reagent recipe for an available standardized method without a separately justified and appropriately supervised plan. Start with suitable commercial reagents and reference materials where practical.

## Minimal first-bench equipment

Prepare a candidate list, not a purchase order: suitable volumetric tools; a sufficiently capable checked balance where gravimetry is used; reference materials; a pH electrode/interface with specified calibration and storage supplies; a stable light source, detector, and fixed optical cell; mixing equipment; low-voltage control/readout hardware; and appropriate spill, personal-protection, and waste provisions.

Record which equipment is already owned, borrowed, proposed, or acquired. Validate voltage/interface compatibility from the exact module documentation before wiring it. Do not infer a breakout board's requirements from a sensor name alone.

## KH experiment outline

1. Select a seawater-appropriate reference procedure and calculation. Document titrant concentration and how it is established, not merely its label.
2. Check sample delivery and electrode operation. Record calibration, temperature, and sample conditions.
3. Perform manual titration while collecting delivered titrant volume, pH, time, and relevant temperature observations.
4. Evaluate standards spanning low, middle, and high parts of the intended range. Use independent verification material or independently prepared samples where possible.
5. Repeat measurements, including after idle time and on another session. Separate repeatability, bias, drift, and delivery effects.
6. Save raw observations and derived results. Explain the endpoint/calculation method and limitations before simplifying it for a controller.

Do not assign KH from the initial pH alone. Do not assume a single fixed endpoint provides adequate seawater accuracy without verification against the chosen reference method and materials.

A 50 mL manual sample is a planning candidate, not a finalized protocol. Final volume must be compatible with the checked method, tool capability, electrode immersion, and eventual sample-water budget.

## PO4 experiment outline

1. Establish a suitable blank and matrix-matched reference samples. Confirm results are expressed as mg/L of PO4, not mg/L of phosphorus.
2. Characterize dark response, sample baseline, signal range, and optical geometry before fitting any concentration curve.
3. Use the exact checked reagent procedure and timing. Record mixing and preparation independently of the optical reading.
4. Explore concentrations spanning the target interval. Candidate planning points include approximately 0.02, 0.05, 0.10, 0.20, and 0.30 mg/L, subject to reliable standard preparation and uncertainty.
5. Fit a justified calibration and verify it on held-out samples. Do not use fitting points as the sole evidence of accuracy.
6. Evaluate blank separation, repeated low-level results, interference, drift, and high-to-low carryover. State a supported reporting range; do not extrapolate below it.

A colored optical filter, printed chart, or reagent-activity check does not by itself establish concentration accuracy for the full assay. Do not assume vendor coefficients apply to a different light source, optical path, or sensor.

## Replicates and evaluation

For initial feasibility, plan at least five independent full assay preparations at representative levels, rather than repeatedly reading one prepared cuvette. This is a practical starting design, not a formal certification or a universal sufficient sample count. Expand where variability or uncertainty makes conclusions weak.

Report the reference value and uncertainty, mean result, bias, sample standard deviation, number of preparations, and the observed range. Report relative spread only where meaningful; it becomes unstable close to zero. Keep cross-session results visible rather than pooling away drift.

Compare against `PROJECT_BRIEF.md` targets only after considering the reference material and measurement limitations. A stable but biased result does not pass. A fitted calibration alone does not pass. A single match with a hobby test kit is a useful observation, not traceable validation.

## Data to retain

Each real run should identify the run, timestamp with timezone, operator, assay/method version, hardware setup, sample identity and matrix, reagent lot/open date, reference identity/value/uncertainty, calibration, temperature, raw observations, derived result, validity, and anomalies. Record consumed aquarium water when connected; isolated bench-source water is not aquarium-water consumption.

Use simple CSV plus a short Markdown explanation when data exist. Raw readings and derived summaries can be separate files linked by run ID. Units must be explicit in column names or metadata. Do not invent readings to populate an empty dataset; label simulations as synthetic and keep them in a separate location.

Preserve raw data. Corrections should be explained and traceable rather than silently overwriting measurements. Record the processing script/version when code calculates results.

## Reference and safety status

No reference solution has been selected, no SDS has been qualified, no bill of materials is approved, and no chemical procedure is ready for unattended execution in this bootstrap. Resolve these in Build Plan Step 1. The human owner remains responsible for authorizing and supervising physical experiments.
