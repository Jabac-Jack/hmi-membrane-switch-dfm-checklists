# LED and light-guide film light-bleed checklist

> **Engineering Reference Note:** Editable pre-sampling DFM review aid maintained by [Shenzhen Baoshengda Technology Co., Ltd.](https://www.baoshengda-tech.com/) (ISO 9001:2015 & IATF 16949:2016 certified). Verify final tolerances, materials, and qualification tests against approved project drawings and applicable equipment standards.

For OEM electrical, optical, mechanical and assembly teams. Define acceptance limits for the actual panel; no generic brightness or leakage threshold is implied.

## Inputs
- Artwork/stack/housing revisions ___; zone-to-driver map ___; light-source and driver owner ___
- ON/OFF state table, duty and dimming ___; ambient, viewing angle and distance ___
- Measured or visual acceptance criteria, instruments, exposure and required records ___

## Inspect and record
- [ ] Identify legends that must illuminate and adjacent legends that must stay dark for each state.
- [ ] Review LED position, guide entry, diffusion, blocking print, openings and housing clearance on the actual stack.
- [ ] Mount the representative sample; record supply, driver setting, environmental lighting and observation point.
- [ ] Capture all sources off; enable one keypad zone at a time with the display off; verify inactive LEDs are electrically off.
- [ ] With keypad off, test display illumination separately, then test intended combined and dimmed states.
- [ ] Inspect edge light, hotspot, dark zones and leakage; compare pressed and released states where relevant.
- [ ] Fix one candidate variable per iteration; repeat the same observation sequence on the revised mounted sample.

## Record a repeatable mounted comparison

Before powered checks, obtain the equipment owner's approved test and safe-access procedure. Identify sample ID and lot ___; artwork, blocking mask, light-guide/diffuser, circuit/LED, driver and housing revisions ___; assembly/fastener state ___; deviations and protective-film state ___ . Record whether a sample is representative or provisional; a checked box alone is not a test result.

- **Drive and states:** record supply voltage/current as applicable ___, driver and control configuration ___, zone, electrical ON/OFF verification method ___, duty/dimming setting ___, display setting ___, stabilization time and temperature if specified ___ . Use the same approved settings for comparison unless the deliberate change is a drive setting. Actual electrical state, not just a controller command, must be verified by the authorized electrical team.
- **Optics and geometry:** identify each intended and neighboring mark, blocking layer, opening and reference location on the controlled stack drawing ___; ambient lighting ___; viewing angle, distance and position ___; test and acceptance method ___ . Record changes in bezel, gasket or support where they affect the optical path.
- **Photographs:** identify camera/device ___, position and angle ___, exposure time ___, aperture ___, ISO ___, white balance ___, focus ___ and image ID ___ where adjustable. Hold these and ambient lighting constant for the intended comparison. Record automatic or unavailable settings and any deviation; if the conditions do not support comparison, mark the result OPEN. Images document appearance and location; they do not establish quantitative brightness or leakage.
- **Measured checks where required:** record the agreed instrument/model and calibration status ___, measured quantity and units ___, measurement area and geometry ___, reference or background treatment ___, actual reading ___ and project acceptance limit ___ . Do not infer a numeric result from a photograph or prescribe a universal threshold. Where only a visual criterion is agreed, record that criterion and reviewer observation instead.

| State / location | Actual drive, ambient and view | Reading or visual observation / image | Project criterion / decision |
| --- | --- | --- | --- |
| All sources off ___ | ___ | ___ | PASS / FAIL / OPEN ___ |
| One zone on, display off ___ | ___ | ___ | PASS / FAIL / OPEN ___ |
| Display on, keypad off ___ | ___ | ___ | PASS / FAIL / OPEN ___ |
| Intended combined/dimmed state ___ | ___ | ___ | PASS / FAIL / OPEN ___ |

## Recheck triggers and approval

After a change to LEDs, driver settings, artwork, mask, guide, adhesive, fasteners or housing, record baseline and revised sample IDs, revision and the specific changed variable ___; repeat the affected states with the same approved measurement and viewing conditions. If another condition differs, identify it and assess comparability rather than attributing the result to one change. Log measured values or visual findings, limits, image/instrument records, discrepancies and next action ___ .


References: [LED-zone isolation guide](https://www.baoshengda-tech.com/insights/backlit-membrane-switch-led-zone-light-blocking-checks.html) · [Backlit keypad construction](https://www.baoshengda-tech.com/backlit-membrane-switch/). Both are manufacturer-published guidance, read 2026-12-11; neither supplies project-specific measured results or acceptance limits.
