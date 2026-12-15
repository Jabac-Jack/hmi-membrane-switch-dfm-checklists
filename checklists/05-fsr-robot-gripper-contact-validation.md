# FSR gripper contact and release validation checklist

> **Engineering Reference Note:** Editable pre-sampling DFM review aid maintained by [Shenzhen Baoshengda Technology Co., Ltd.](https://www.baoshengda-tech.com/) (ISO 9001:2015 & IATF 16949:2016 certified). Verify final tolerances, materials, and qualification tests against approved project drawings and applicable equipment standards.

For robot mechanics, electrical and control engineers. A force sensing resistor (FSR) signal can support a relative-force trend or a defined contact-threshold decision; it does not alone establish secure grasp, holding force or safety. Calibrated force measurement requires an agreed actuator, fixture, readout, reference loads and acceptance criteria.

## Inputs
- Sensor and fixture revisions ___; active zones and separate readout channels ___
- Pad material, geometry, footprint, travel, offsets, support and preload ___
- Intended loads and directions; motion and environment ___
- Circuit, supply, sampling/filtering, press/release criteria and their owner ___
- Independent seating, load or slip verification and system acceptance owner ___

## Inspect and record
- [ ] Map each active zone to a named channel; record the installed support, adhesive and cover layer.
- [ ] Record unloaded signal and baseline after routing and fastening the tail; inspect for unintended preload.
- [ ] Record agreed loading, holding and release observations with fixture identity, load method, timing and raw per-zone traces.
- [ ] Challenge partial and edge contact, tilted object, missing opposing contact and obstructed seating as applicable to the agreed design.
- [ ] Check zone responses against approved press and release bands and timing; distinguish sensor evidence from controller decisions.
- [ ] Check seating and stability by methods independent of the FSR contact threshold, selected and approved by the equipment owner; use authorized disturbance and load conditions.
- [ ] Record which checks are not applicable or remain open; do not infer system safety or holding force from a contact signal.

## Unloaded baseline and repeat installation record

- [ ] Under the equipment owner's approved safe state, record the **unloaded baseline** for each named zone after assembly, support, cover, tail route and connector are in their intended positions. Identify sensor ID/lot and revision ___; fixture, finger and mounting revisions ___; pad ID/revision and actual position ___; circuit, firmware and settings ___; environment and agreed settling interval ___; raw baseline and units ___; baseline acceptance band and method ___ . Unloaded means no intended test load; record residual assembly preload or unknown contact separately. Do not silently zero, tare or filter away a baseline change: record raw and processed readings, any authorized zeroing and its timing.
- [ ] Where the project requires repeat installation, define the number of installations, authorized disassembly/reassembly method and acceptance limits in advance: ___ . Use the **same identifiable sensor, fixture and contact pad** if their condition and approved construction permit reuse. If a bonded part or pad cannot safely be reused, use separately identified replacement specimens and record this limitation; do not treat their readings as repeatability of the same specimen.
- [ ] For each installation record fixture locators/position, mounting or clamp setting, support and cover, pad orientation, tail restraint and connector state; take the unloaded baseline and repeat the approved load, hold and release sequence using the agreed actuator/contact position, readout and environment. Keep individual zone traces, actual observations, changes and acceptance decisions: ___ . A change in mounting, preload or pad condition may affect the reading and needs engineering assessment; it is not by itself proof of sensor failure.
- [ ] Before and after a **change affecting the same identified contact pad** (for example its position or orientation), keep the pad identity, initial and revised state, fixture/sensor revisions and change authorization: ___ . Repeat the same unloaded baseline and the agreed loading/release checks and preserve separate raw traces; document any other changed condition and its effect on comparability. If the pad itself is replaced or its material/geometry changes, record old and new pad IDs, revisions and samples rather than claiming it is the same pad. Record method and limits for any comparison ___; no result is assumed.

| Installation / pad state | Configuration and unloaded baseline | Load, hold and release traces / independent check | Agreed limit, result and disposition |
| --- | --- | --- | --- |
| Initial mounted state ___ | ___ | ___ | PASS / FAIL / OPEN ___ |
| Repeat installation ___ | ___ | ___ | PASS / FAIL / OPEN / N/A ___ |
| Before / after authorized pad change ___ | ___ | ___ | PASS / FAIL / OPEN / N/A ___ |

## Recheck triggers and result

References: [FSR contact versus grasp validation](https://www.baoshengda-tech.com/insights/can-fsr-confirm-robot-grasp-contact-validation.html) · [FSR sensor inputs](https://www.baoshengda-tech.com/fsr-pressure-sensor/). Both are supplier-published guidance, read 2026-12-11, not independent tests of this proposed configuration.

Recheck when pad, fixture, mounting, tail route, circuit, algorithm or threshold changes. PASS / FAIL / OPEN ___; state and measured signals ___; fixture and firmware versions ___; acceptance criteria ___; independent evidence ___; reviewer/date/action ___. Project engineer and equipment owner agree the applicable sample count, load sequence, baseline band, comparison limits and authorization. FSR contact or baseline evidence alone does not establish holding force, grasp stability or system safety. No customer deployment, sample result, or unverified numerical specification is implied.
