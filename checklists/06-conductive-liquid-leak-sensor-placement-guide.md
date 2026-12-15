# Conductive-liquid leak sensor placement checklist

> **Engineering Reference Note:** Editable pre-sampling DFM review aid maintained by [Shenzhen Baoshengda Technology Co., Ltd.](https://www.baoshengda-tech.com/) (ISO 9001:2015 & IATF 16949:2016 certified). Verify final tolerances, materials, and qualification tests against approved project drawings and applicable equipment standards.

For liquid-cooled equipment and controls teams. This sensing principle requires a sufficiently conductive liquid to bridge the electrodes and reduce resistance; suitability must be established with the actual liquid, mounting surface and readout. Insulating oils and dielectric fluids are unsuitable; do not claim detection of ultrapure/deionized water without project-specific evidence.

## Inputs
- Actual liquid identity, concentration, additives and temperature ___; substrate and surface condition ___
- Expected leakage points, flow path, operating orientations and low points ___
- Sensor/fixture/board revisions, outline, electrode and connector positions ___
- Readout/excitation, thresholds, sampling, any required and controller-supported open-circuit diagnostics, and acceptance criteria ___

## Inspect and record
- [ ] Map where liquid can run, collect or bypass the sensor, including channels, gaps and ring openings.
- [ ] Check that the active electrodes face the expected liquid path and that mounting, liner removal and adhesive are suitable for the substrate.
- [ ] Record the actual connector, tail restraint and cable routing; keep unintended conductive bridges out of the sensing region.
- [ ] Establish a dry baseline using the intended controller and mounting, with agreed sample and safety procedures.
- [ ] Test the actual project liquid and representative release paths at agreed quantities and orientations; record whether liquid reaches and bridges the electrodes.
- [ ] Record controller response, threshold and time only using the defined method; assess slow leakage, bypass and drying/contamination where the project requires them. Separately test open-circuit or disconnection detection when the project requires it and the controller supports it.
- [ ] Assign the equipment owner responsibility for alarm logic, fault handling and equipment-level validation.

## Approved operating conditions and false-alarm review

- [ ] On the representative mounted sample, record actual tray/substrate material, finish, slope/orientation, local low points, mounting datum, adhesive and electrode-facing direction; identify gaps, contaminants or surface features that can divert or retain liquid. Record specimen, housing and sensor revisions and lot where traceable ___ . A dry electrical baseline does not establish that the intended leak reaches the electrodes.
- [ ] Before any liquid exposure, obtain the equipment owner's approved test plan, safe energy state, containment, sensor handling and cleanup procedure. Use a representative fixture or installation only where the owner authorizes it. Define the actual sufficiently conductive water-based leak liquid and composition ___, quantity/rate ___, release position ___, operating condition ___, timing ___, and detection/response criteria ___ . Test the liquid path as well as the response at the electrodes; do not infer performance for another liquid or untested location.
- [ ] Where relevant to the intended use, separately evaluate **condensation** and **cleaning residue** under OEM-defined, representative conditions. Record the source, composition where known, placement, surface condition, humidity/temperature or cleaning/drying state, controller setting, observed signal/alarm and expected response for each scenario ___ . Use independent evidence of source and test conditions to label the scenario. A conductance-only reading cannot by itself identify whether liquid came from condensation, cleaning or an actual leak; do not suppress an alarm or change thresholds without the equipment owner's risk assessment and approval. Unknown behavior remains OPEN.

## Reset and retest record

- [ ] Record the first dry baseline and leak-test response, then follow the equipment owner's and sensor supplier's approved handling, cleanup, drying and reset or replacement procedure. Record actual action, time and conditions ___; check the sensor, mounting face, electrodes and cable for residue or damage as required. Do not assume that rinsing, wiping, drying or reuse is permitted for every sensor or fluid.
- [ ] Using the same identifiable sensor and fixture **only if reuse is approved**, record the post-cleaning/drying baseline and reset or alarm state ___; compare against the project-defined baseline and reset acceptance criteria ___ . If reuse is not approved or the sensor is damaged, replace it per the approved procedure and record the new sample ID; do not describe the new unit as a same-sensor recovery result. Once the specified ready state is established, repeat the agreed actual-liquid detection test and record response, timing, leak path and any deviation ___ . An unreset condition or unresolved residue remains FAIL or OPEN according to the agreed plan.

| State / condition | Sensor and mounting / actual setup | Signal, alarm and observation | Agreed criterion / disposition |
| --- | --- | --- | --- |
| Initial dry baseline ___ | ___ | ___ | PASS / FAIL / OPEN ___ |
| Actual conductive leak scenario ___ | ___ | ___ | PASS / FAIL / OPEN ___ |
| Condensation or cleaning residue, if required ___ | ___ | ___ | PASS / FAIL / OPEN / N/A ___ |
| Approved reset and repeat leak test ___ | ___ | ___ | PASS / FAIL / OPEN / N/A ___ |

## Recheck triggers, responsibility and engineering sign-off

Review changes in liquid composition, cleaning method, substrate or finish, slope/orientation, sensor, adhesive, electronics, threshold, alarm logic or housing. Record changed configuration ___; affected tests, methods and project limits ___; results and evidence ___; owner and next action ___ . A successful droplet test alone does not prove complete leak-path coverage, source identification or equipment safety. Insulating oils and dielectric fluids remain unsuitable; ultrapure/deionized water is not assumed detectable. The equipment owner controls alarm logic, test authorization and equipment-level validation.


Reference: [Printed film leak detection sensors](https://www.baoshengda-tech.com/leak-detection-sensor/), supplier-published guidance read 2026-12-11; not an independent test of the proposed installation.

Engineer and sensor specialist name/role ___; approved actual fluid and conductivity suitability evidence ___; procedure, safe condition and reset/reuse criteria ___; decisions and date ___. No customer deployment, sample result, or unverified numerical specification is claimed.
