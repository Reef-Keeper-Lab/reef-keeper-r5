# Bench Validation

## Status and decisions

**Source review: 2026-11-30. No wet-bench results, qualified components, purchases, or instrument-performance claims.** This document advances Build Plan Step 1 and prepares Step 2. Supplier-dependent SDS, certificates, and hardware details remain unresolved below; the chemical bench is **not yet ready to run**. Dry optical acquisition can proceed separately once its exact electrical setup is checked.

| Item | Proposed first-bench decision | Evidence boundary |
| --- | --- | --- |
| KH | Manual, open-cell seawater alkalinity titration; use the GOA-ON 50 mL adaptation as the working procedure and SOP 3b as its reference | Extending the procedure to the project's 6-12 dKH interval must be demonstrated, not assumed |
| KH readout | Record actual electrode EMF in mV, titrant delivery, and temperature; process the curve offline | A pH-only output is not a verified substitute for the selected calculation input |
| KH titrant | Seek ready-to-use Dickson laboratory Alkalinity Titrant with its batch concentration, density, and SDS | No batch, shipment, certificate, or supply availability confirmed |
| PO4 | Tropic Marin Phosphate Test Professional / PO4 Pro, product 28350, saltwater procedure | The visual kit protocol is source-reviewed; the R5 optical adaptation is unvalidated |
| PO4 references | Obtain a documented concentration stock and a characterized saline matrix; reserve independent verification samples | The kit's activity-check bottle is not a quantitative concentration calibration |
| Acquisition | Manual additions; one exploratory optical assembly; borrow suitable metrology equipment where possible | No pumps, final enclosure, custom PCB, cloud service, or automatic dosing |

Selections are proposals for owner review, not purchase orders. Sources below distinguish manufacturer instructions, reference procedures, product pages, and actual SDS. No missing value is an instruction to guess.

## KH: working method `KH-OC-01` (draft)

### Procedure and scope

The GOA-ON guide, updated 2026-06-15, adapts Dickson SOP 3b to a 50 mL sample. It describes ready-made titrant nominally 0.1 N HCl in 0.6 M NaCl, electrode voltage acquisition, manual small additions, ten minutes of stirred CO2 removal, and curve processing. Its example voltages belong to its electrode setup. **Do not copy those voltages as universal endpoints.** [K1]

SOP 3b version 3.02, dated 2016-01-05, is the underlying seawater method: acidification into approximately pH 3.5-4, CO2 removal, further measurements toward pH 3, and nonlinear evaluation. Its original oceanic concentration scope and larger sample setup do not themselves validate the full reef range or the 50 mL adaptation. [K2]

Use the complete working procedure in [K1], not a mixture of its timings and the larger-volume SOP's dosing instructions. R5-specific trial requirements are:

1. Use fresh, identified samples on an isolated bench. Do not adopt the source's mercury-preservation workflow for this project. Record salinity, temperature, sample delivery/mass, and elapsed time.
2. Obtain the exact titrant batch information before calculation. Keep mol/L, mol/kg, density, and reference temperature distinct. Do not use a software default or nominal label as a measured concentration.
3. Check electrode preparation, calibration, immersion, raw mV acquisition, and stirring with the selected meter's instructions. Check that motor operation does not corrupt readings.
4. Determine the initial acid addition for the actual sample rather than transplanting a fixed dose from a different volume or alkalinity. Retain all additions and the subsequent stable titration observations.
5. Use manual additions sufficiently resolved to characterize the curve. Qualify the dispenser at the intended increments, including approximately 50 microlitres if that working increment is retained. Use a capacity with headroom for the upper reef range; a 5 mL instrument is a candidate, not a verified delivery specification.
6. Test independent low, middle, and high reference levels across 6-12 dKH before claiming that range. A successful natural-seawater reference near one level is not a three-level validation.

This defines a method-development trial, not an unattended execution recipe. The exact initial dosing, meter-specific setup, reference panel, and titrant certificate must be attached to the run record before work starts.

### Calculation and readout

Calkulate is the preferred **candidate for offline reuse**, not newly implemented firmware. Its documented titration inputs include titrant amount in mL or g, EMF in mV, and temperature in degrees Celsius. Metadata includes salinity, sample quantity, and titrant information. Do not feed pH numbers into an mV column. Do not reconstruct electrode voltage from pH using an assumed offset or slope. [K3]

Record the actual package version and settings when analysis is implemented. Its GPLv3 license must be considered before copying or integrating code into this currently unlicensed repository; no code or dependency has been imported in this change. The GOA-ON calculation workbook has not been downloaded or tested here. [K1, K3]

Retain the method's native alkalinity result in micromoles per kilogram. A future dKH report needs an explicit mass-to-volume conversion using the sample density at recorded salinity and temperature. Unit convention: approximately 1 dKH = 0.357 meq/L; with TA in micromoles/kg, `dKH ~= TA * density_kg_per_L / 357`. This dimensional conversion is not an endpoint algorithm or a measurement result. Do not substitute titrant density for seawater density.

**Equipment correction:** the reviewed Atlas EZO-pH product page documents pH output and digital interfaces, but does not establish a raw-electrode-mV output for this workflow. Therefore the earlier EZO-pH suggestion is not yet a qualified acquisition choice. Prefer borrowing a suitable laboratory pH meter with a documented mV mode, or a documented high-impedance electrode preamplifier/readout. Do not connect a glass electrode straight to a normal microcontroller ADC or ordinary multimeter. [K1, H1]

### Titrant and reference choices

The first procurement inquiry is for the ready-made, salt-matched titrant described by [K1], with exact concentration basis, density, batch certificate, storage/open-life instructions, and SDS. Do not prepare it from concentrated acid at a domestic bench.

Merck/Supelco Titripur **1.09060 / 109060**, 0.1 mol/L HCl, was screened as an accessible commercial alternative. Its product documentation and SDS are available, but it is **not the same documented HCl/NaCl formulation**. It is not selected as a drop-in substitute; using it would require an explicit method modification and revalidation. Its SDS must not be relabeled as the SDS for Dickson titrant. [K4, S1]

For reference recovery, seek a current batch of Scripps/Dickson seawater CRM through a laboratory or supplier, with assigned TA, uncertainty, salinity, certificate, and handling information. NOAA's batch archive is a certificate source, not an inventory or proof of availability. If reference material is preserved, its actual SDS governs handling; a partner laboratory can retain it and assign comparison samples instead. No preservative handling is proposed at home. [K5]

A fresh, independently assigned seawater panel around 6, 9, and 12 dKH is a project proposal for extending the range, not a product already found or purchased. Require its assignment method, uncertainty, storage and useful lifetime. Keep standardization material distinct from verification samples. Tropic Marin Multi-Standard is only an optional gross check until the supplied bottle's KH value, matrix, and uncertainty are documented; a marketing reference to elemental analysis does not establish a KH reference procedure. [R2]

## PO4: working method `PO4-TM-01` (draft)

### Source-reviewed saltwater preparation

Use **28350 PO4 Pro / Phosphate Test Professional**, not a different phosphate kit. The current manufacturer page describes shaking the reagent bottles, preparing two 15 mL sample portions, leaving one untreated for comparison, adding 10 drops A to the other, mixing, adding 3 drops B, mixing again, and reading after four minutes of colour development. Follow its complete handling instructions. The stated opened life is six months in cool, dark storage; a numerical storage-temperature limit was not established. [P1]

For the first comparison, retain the supplied dropper bottles and manual additions. No assumed drop-to-mL conversion, premixed replacement reagent, or rescaled sample is authorized. R5 timing records should identify addition, mixing, and read times, with the chosen timer-start convention explicitly documented.

The **visual comparator uses 30 mL of sample before rinsing**, not 15 mL: one reacted aliquot and one untreated aliquot. A later single-cell pre/post-read design would be a separately tested optimization. The untreated sample corrects sample appearance; it is not a phosphate-free reagent blank. [P1]

### Optical adaptation and references

The proposed Adafruit AS7341 breakout is an exploratory detector, not a calibrated phosphate meter. Build a fixed transmission path, separate stable illumination, repeatable cuvette orientation, and a dark enclosure. Screen dark response, blank signal, saturation, bubbles, reinsertion, ambient-light sensitivity, and useful channels before selecting a calibration. Do not assume the onboard illumination geometry or a wavelength used by another chemical method is suitable. [H2]

The exact Adafruit board documents 3-5 V VIN and level-shifted I2C; this does not apply to a bare AS7341 or arbitrary clone. A checked 3.3 V board-level configuration is the starting proposal. No assembly or electrical test has been performed. [H2]

The included bottle called "standard" is described by the manufacturer as a reagent-activity check. It has no reviewed assigned concentration/uncertainty suitable for an R5 calibration. Do not use the printed colour chart, a coloured filter, or the kit's advertised performance as evidence that R5 meets its low-range target. [P1]

Use the following reference choices without confusing their roles:

| Candidate | Intended role | Information still needed |
| --- | --- | --- |
| Hach 1420416, advertised 10 mg/L phosphate standard | Preferred concentration-stock inquiry | Confirm explicitly **as PO4**, lot value/uncertainty, matrix/preservatives, expiry, storage and SDS; the reviewed product page is not the lot certificate |
| Tropic Marin NP-Standard 28160 | Optional signal/recovery scouting | The manufacturer assigns 7.5 mg/L PO4 and 75 mg/L NO3, but a lot-specific uncertainty and matrix qualification were not established; not proof of low-range accuracy |
| Independently characterized saline samples | Blank/background and held-out verification | Assigned concentration, uncertainty, salinity and stability; not simply freshly mixed saltwater presumed to contain zero phosphate |

The Hach SDS portal redirected to a login during review; the actual product SDS was not obtained. Neither a product name nor the NP-Standard label resolves reference uncertainty. Choose one documented stock, not all candidates by default. [R1, R3]

### Calibration design

Propose an appropriate blank and approximately 0.02, 0.05, 0.10, 0.20, and 0.30 mg/L **as PO4**, subject to achievable reference uncertainty. Reserve independent verification samples or independently prepared levels not used for fitting. Evaluate blank discrimination explicitly; the project's allowed absolute error is not a detection-limit demonstration.

For dilution planning only, a verified 10 mg/L-as-PO4 stock would require 0.20, 0.50, 1.00, 2.00, and 3.00 mL respectively in **100.00 mL final volume** for those levels, **only if matrix background is negligible and the stock value is confirmed**. These are arithmetic examples, not a certified preparation recipe. Include matrix background and dilution of salinity:

```text
C_final = (C_stock * V_stock + C_matrix * (V_final - V_stock)) / V_final
```

Do not make a freshwater calibration and silently treat it as a seawater calibration. Do not call a standard addition an absolute reference without knowing the starting concentration. Record stock and matrix identity, final volume, delivery uncertainty, temperature, preparation time, and independently established useful life. Do not store low-level working standards indefinitely by assumption.

The manufacturer specifies a tap-water/sample rinse sequence. Check it with low-level blanks; any supplementary RO/DI rinse is an R5 method variation whose residue and carryover effects must be assessed. Keep dedicated clean PO4 vessels rather than testing low PO4 immediately after unrelated reagents during feasibility work. [P1]

## Safety and unresolved chemical information

| Product/document | What was actually reviewed | Consequence |
| --- | --- | --- |
| Merck 1.09060 SDS | Generic EU SDS v6.12, revised 2026-06-23; mixture classification H290, metal-corrosion precautions, handling/storage and disposal sections | Applies only to that product; does not qualify the chosen salt-matched titrant or local disposal arrangements |
| Tropic Marin 28350 | Current instructions plus a historical manufacturer leaflet mirrored by a retailer; the leaflet warns that A contains sulfuric acid and can cause serious burns/eye injury | A leaflet is **not** a current full SDS. Obtain exact current A/B SDS, and check-solution SDS if used, before wet work |
| Tropic Marin 28250 SDS encountered in search | Different product number | Rejected as a substitute for 28350 documentation |
| Dickson titrant and actual reference lots | Source/product descriptions, but no received batch paperwork | Obtain exact supplier SDS, certificates and preservation information |
| Hach 1420416 and optional reference products | Product descriptions only; no exact reviewed SDS/lot certificate | Not qualified for chemical handling or quantitative calibration |

Sources: [S1, P2, K1, K5, R1-R3]. Historical leaflet composition is not asserted to be the composition of a current purchased batch. No current 28350 SDS was verified; no local stock, price, shipping, or purchase was verified.

Use an appropriate supervised work area with spill containment, accessible rinsing facilities, eye protection, protective clothing and gloves selected from the exact SDS. Keep electronics dry and low-voltage. Keep reagents in their labelled containers and log lot, expiry and opening date. Protect the electrode according to its own instructions; do not leave it dry or assume RO/DI is a storage solution.

Provide **separate KH and PO4 waste streams**, including contaminated rinses, until exact compatibility is established. Confirm container material and disposal with the supplier/laboratory; no universal tubing, metal fitting or mixed-waste approval is given. Do not discharge reacted samples to the aquarium or drain, improvise neutralization, or return dispensed excess to stock. Mercury-preserved references, if encountered, belong in a suitably equipped laboratory workflow.

The screened Merck product lists 15-25 degrees Celsius storage. The selected titrant's storage remains supplier-dependent, and Tropic Marin's "cool" wording is not an invented numerical limit. Verify the actual storage environment rather than assuming an aquarium cabinet is acceptable. [K4, P1]

## Minimal candidate bench BOM

Every row is **proposed, not purchased and not qualified by this project**. Existing owner inventory has not been established. Borrow/share general metrology equipment first. Quantities describe a first bench, not a final analyzer; do not buy all alternative reference products.

| Item | Initial quantity | Purpose / requirement |
| --- | --- | --- |
| Ready-made salt-matched KH titrant | 1 documented batch | Exact concentration/density/SDS; seek ready-made material, no concentrated-acid preparation |
| Tropic Marin PO4 Pro 28350 | 1 kit | Manual saltwater chemistry, comparator and supplied cuvettes; exact SDS still required |
| KH and PO4 reference materials | 1 selected route per assay | Independent reference assignment and uncertainty; optional check bottles do not replace this |
| Laboratory pH/mV meter and suitable electrode | 1 borrowed setup | Documented raw mV mode, temperature measurement and suitable electrode impedance; manual recording is acceptable |
| Electrode care/calibration supplies | 1 matched set | Correct buffers, storage/fill solution and reference-temperature instructions for the exact electrode |
| Checked 50 mL sample pipette and filler | 1 | KH sample delivery; retain the kit's checked 15 mL delivery for PO4 |
| Manual microburette or equivalent | 1, candidate 5 mL capacity | Verify smallest additions and cumulative delivery; capacity margin for upper KH range |
| Standard-preparation volumetric tools | 1 shared set | Ranges covering the proposed dilution volumes and suitable final-volume flasks; checked, not decorative graduations |
| Checked balance, thermometer and salinity meter | 1 shared set | Sample/delivery checks and mass-volume conversions; balance capability must match the quantity being evaluated |
| KH vessel, stirrer, stir bar and electrode stand | 1 setup | Stable immersion and non-splashing mixing at 50 mL; thermal insulation/control as the chosen method requires |
| Adafruit AS7341 breakout, stable light and dark holder | 1 exploratory assembly | Fixed transmission geometry; inspect exact board documentation and measure stability before chemistry |
| Local readout board and low-voltage supply | 1; ESP32-S3 remains a candidate | Optical logging only initially; no actuator wiring, scheduling service or custom PCB |
| Rinse containers, dedicated PO4 vessels, PPE, spill tray and compatible waste containers | 1 bench set; at least 2 waste streams | Final materials and additional waste segregation follow actual SDS; include separate sample/preparation labels |

Do not specify a balance merely by its displayed digits or claim single 10-microlitre delivery accuracy from a 0.01 g scale. Summed-dose checks establish the total, not every pulse. No procurement budget is quoted because Vietnam availability and landed costs were not checked for this research-only change.

## Trial evidence and records

After the missing chemical and equipment information is resolved, perform at least five independent complete assay preparations at representative levels, plus another session/idle condition. This is an initial feasibility design, not certification or a universally sufficient sample count. Separate repeated instrument reads from independently prepared assays.

For KH, retain the full titration observations and reference recovery across the proposed range. For PO4, retain dark/baseline/reaction readings, timing, calibration fit and held-out performance. Test high-to-low carryover separately after independent feasibility. A fitted curve or a single hobby-kit agreement is not validation.

Report reference identity/value/uncertainty, mean, bias, sample standard deviation, count, range and session. Assess drift and reference uncertainty against [PROJECT_BRIEF.md](PROJECT_BRIEF.md), keeping low-level blank separation visible. Do not force a numeric result outside a demonstrated range; use explicit invalid/out-of-range states.

When actual runs exist, use simple CSV plus a short Markdown account. Retain run ID, timezone-aware timestamp, operator, method revision, hardware configuration, sample matrix, titrant/reagent lot and opening date, reference/certificate, temperature, salinity, delivered quantities, raw readings, processing version, result units, validity and anomalies. Preserve corrections rather than overwrite raw data. No example measurements or empty tracking framework are added here.

## Next concrete work

1. Request exact 28350 A/B SDS and titrant/reference batch documents through the supplier or laboratory. Confirm storage, expiry, matrix, analyte basis and uncertainty. No requests have been sent by the agent.
2. Identify available borrowed/owned equipment, especially a true mV-capable pH setup and checked volumetric delivery. Verify the actual model before selecting electronics or wiring.
3. Select the documented reference route and characterized saline matrix; resolve the high-KH panel and PO4 blank before accuracy trials. Update this document with received evidence, not assumed lot data.
4. Prepare dry optical acquisition independently once the board configuration is known. Begin supervised manual chemical work only when its specific missing information and physical protections are resolved.

Step 1 remains in progress for those specific dependencies. No firmware, pump bank, unattended chemical operation, aquarium connection, automatic dosing, or automatic saltwater compensation is introduced.

## Source register

All links below were reviewed on **2026-11-30**. Dates describe the source, not product expiry. PDFs are linked rather than copied into this public repository. No supplier response, current inventory, or purchased lot is implied.

- **[K1]** [GOA-ON practical manual alkalinity method](https://oceanacidificationcookbook.org/total-alkalinity/), updated 2026-06-15. Source for the 50 mL adaptation and ready-made titrant route. The concentrated-acid and sample-preservation workflows are not adopted here.
- **[K2]** [Dickson SOP 3b, NOAA-hosted PDF](https://www.ncei.noaa.gov/access/ocean-carbon-acidification-data-system/oceans/Handbook_2007/sop03b.pdf), version 3.02, 2016-01-05. Reference open-cell method; parsed text and selected procedure-page screenshots reviewed, not a validated R5 recipe.
- **[K3]** Calkulate official [input format](https://calkulate.readthedocs.io/en/latest/read/), [metadata](https://calkulate.readthedocs.io/en/latest/metadata/) and [overview/license](https://calkulate.readthedocs.io/en/latest/). Living documentation, not a pinned or executed dependency.
- **[K4]** [Merck/Supelco 109060 product page](https://www.sigmaaldrich.com/US/en/product/mm/109060). Current product information only; actual lot certificate not obtained.
- **[K5]** [Reference-material guidance](https://oceanacidificationcookbook.org/reference-materials/), updated 2024-11-15, and [NOAA Dickson CRM batch archive](https://www.ncei.noaa.gov/access/ocean-carbon-acidification-data-system/oceans/Dickson_CRM/batches.html). No current batch availability or exact preserved-sample SDS established.
- **[P1]** [Tropic Marin PO4 Pro instructions](https://www.tropic-marin-smartinfo.com/po4-test-professional?lang=en). Current manufacturer HTML, no visible revision number. Saltwater protocol, functional-check bottle and open-life information reviewed.
- **[P2]** [Historical manufacturer leaflet for 28350, retailer mirror](https://www.shop-meeresaquaristik.de/downloads/19450_1_28350-ga-phosphate-test-professional_11_2016.pdf). Filename suggests 11/2016; not verified as a current revision. English safety text parsed; German spread visually inspected. English-spread screenshot retrieval timed out. Not an SDS.
- **[R1]** [Hach 1420416 product page](https://uk.hach.com/p-phosphate-standard-solution-10-mgl-946-ml/1420416) and [Hach SDS portal](https://sds.hach.com/). Product identity reviewed; portal required login. Concentration basis, lot certificate, matrix and actual SDS remain unverified.
- **[R2]** [Tropic Marin Multi-Standard](https://www.tropic-marin-smartinfo.com/multi-standard?lang=en). Product-role information only; no supplied bottle value, matrix qualification or uncertainty reviewed.
- **[R3]** [Tropic Marin NP-Standard](https://www.tropic-marin-smartinfo.com/np-standard?lang=en). Manufacturer's assigned PO4/NO3 concentrations reviewed; not a reviewed lot-specific certificate.
- **[S1]** [Merck 1.09060 SDS](https://www.merckmillipore.com/Web-DE-Site/en_US/-/EUR/ShowDocument-File?Country=EU&DocumentId=109060_SDS_EU_EN.PDF&DocumentType=MSD&DocumentUID=391328&Language=EN&Origin=null&ProductSKU=MDA_CHEM-109060), generic EU v6.12, revised 2026-06-23. Product classification, handling, storage and disposal text and selected page screenshots reviewed. Not a Vietnam-specific disposal determination or another product's SDS.
- **[H1]** [Atlas EZO-pH product documentation](https://atlas-scientific.com/embedded-solutions/ezo-ph-circuit/). pH output documented; raw electrode mV suitability not established by this review.
- **[H2]** Adafruit AS7341 breakout [overview](https://learn.adafruit.com/adafruit-as7341-10-channel-light-color-sensor-breakout/overview) and [pinouts](https://learn.adafruit.com/adafruit-as7341-10-channel-light-color-sensor-breakout/pinouts). Board-specific electrical facts reviewed; no electrical or analytical performance tested.
