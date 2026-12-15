# OEM Membrane Keypad Replacement: Interface Baseline and First-Article Review

> **Engineering Reference Note:** Editable pre-sampling DFM review aid maintained by [Shenzhen Baoshengda Technology Co., Ltd.](https://www.baoshengda-tech.com/) (ISO 9001:2015 & IATF 16949:2016 certified). Verify final tolerances, materials, and qualification tests against approved project drawings and applicable equipment standards.

Audience: equipment OEM mechanical and electrical engineers, service owners and buyers. This document proposes project checks; it is not a test report or proof that two parts are interchangeable.

## 1. Define what the replacement must fit

An existing keypad's front appearance alone does not establish mechanical, electrical or functional interchangeability. Before requesting a replacement, identify the exact equipment configuration and the interfaces that must remain unchanged. Treat an old sample or photo as evidence to investigate, not as an authoritative drawing where damage, wear, rework or undocumented revisions may have changed the part.

Record the equipment model and serial/configuration range ___; housing revision ___; controller and, where relevant, firmware revision ___; outgoing keypad part number/revision ___; and proposed replacement part number/revision ___. Identify the owner of the original drawings, the current approved drawings and the person who can resolve conflicts. Mark any missing item **OPEN**. Define the intended sample purpose, quantity, supplier scope and the equipment configurations covered by the review.

## 2. Capture the original and the mating structure

- With the equipment isolated and the part handled according to its owner's service procedure, record legible front, rear and installed-tail photographs where permitted. Identify the datum and viewing direction in every photo or sketch. Retain identification and condition of the outgoing part; do not assume a removed adhesive layer preserves original thickness or geometry.
- Compare controlled drawings and available physical evidence: outline and mounting orientation; key centers and legends; display and indicator windows; holes, slots and tail exit. Relate them to named housing datums. Record observed differences against the project drawing and agreed inspection limits, rather than inferring a universal tolerance.
- Inspect the representative mating housing and installed stack: recess and usable bonding land, window and lens position, ribs, bosses, fasteners, cable opening, gasket interface and available depth behind keys and lighting features. Identify interference, unsupported areas and possible tail pinch points with the actual assembly hardware.
- Define the installation interface: housing material and finish, adhesive or other fastening scope, surface preparation, alignment method and any fixture. Agree how the separate dry fit and bonded or otherwise installed specimen will be checked. A dry fit does not establish bond performance.

## 3. Freeze the electrical and lighting interface

1. Establish the function-to-contact or row/column map from the controlled circuit and controller documentation. For each key, record its intended function, contacts/pins and any unused pins. Distinguish passive contacts from indicator or lighting circuits. Resolve contradictions with the equipment owner before connection.
2. Identify the mating connector part number and revision, pin count, pitch, keying, contact face, tail termination and finished insertion thickness where applicable. On the numbered drawing label **Pin 1** and explicitly state the viewing direction: mating face or cable side. Verify the same convention on the supplier and board drawings; matching pin count is insufficient.
3. Confirm the installed tail exit, route, access for insertion and latch operation, supported bend and clearance under the closed cover using the applicable connector and tail documentation. Missing connector details remain **OPEN**; do not force mating or use the powered equipment to discover an unknown pinout.
4. Where lighting or indicators are included, map each zone and polarity, supply and current limits, driver/current-limiting and dimming ownership to the appropriate pins. Verify the design against the actual controller interface before powered checks. Lighting acceptance includes the specified on/off states and viewing conditions; no brightness or uniformity is assumed.

## 4. Agree a first-article plan before release

| Review | Specimen and configuration | Method, acceptance criteria and result | Owner/status |
| --- | --- | --- | --- |
| Identity and drawings | Old and proposed part IDs; artwork/circuit/housing revisions ___ | Compare against controlled reference; discrepancies ___ | ___ / PASS, FAIL or OPEN |
| Unbonded mechanical fit | Representative housing, alignment datum and hardware ___ | Outline, windows, ribs, holes, tail path and interference ___ | ___ / PASS, FAIL or OPEN |
| Installed/bonded fit | Surface, preparation, fixture and installation conditions ___ | Alignment, edge and bonding or mounting checks ___ | ___ / PASS, FAIL or OPEN |
| Electrical, unpowered | Agreed isolation, meter/test method and pin-view drawing ___ | Each key-to-pin mapping; unactuated and unrelated-circuit checks per agreed limits ___ | ___ / PASS, FAIL or OPEN |
| Installed function | Equipment/controller/firmware configuration and assembly state ___ | Each key: command, acknowledgement and release; indicators and lighting where applicable ___ | ___ / PASS, FAIL or OPEN |
| Exposure/sealing if required | Mounted configuration, exposure and project test plan ___ | Method, boundary, criteria and recorded outcome ___ | ___ / PASS, FAIL, OPEN or N/A |

Use the equipment owner's authorized service and test procedures. Agree specimen IDs, quantities, measurement methods, electrical limits and acceptance criteria in advance; this guide supplies no numeric limits. Record actual observations and relevant deviations. A check box is not a result. Failed or open release-critical items prevent approval until the responsible owner records disposition. Restrict any conditional acceptance to its stated scope.

For a sealing requirement, review housing, border, gasket and tail exit as one mounted assembly; a component or photograph does not establish an equipment ingress rating. For an illuminated panel, check the relevant assembled lighting states, supply and viewing conditions under the agreed plan. The supplier and buyer agree component inspection responsibility; the OEM or authorized equipment owner retains controller behavior, safety functions, equipment validation and return-to-service decisions.

## 5. Control changes and package the request

Reassess affected checks when the housing, artwork, circuit/pinout, connector, tail route, mounting, sealing or lighting stack changes. Retain the released drawing revisions, specimen ID and state, results, deviations, action owner, date and approval scope. If evidence conflicts, record the unresolved question; do not declare interchangeability until the relevant owner closes it.

For a quotation, provide existing drawings or photos, the known mating references and configuration, sample and expected production quantities, plus the open points. Pricing and manufacturing feasibility are assessed for the project. Companion concise form: [Replacement input and first-article checklist](09a-oem-keypad-replacement-short-checklist.md).

## Sources and review notes

Supplier-published sources read 2026-12-11: [Custom membrane switch — existing keypad review](https://www.baoshengda-tech.com/custom-membrane-switch/#replacement-review); [waterproof membrane switch — mounted sealing](https://www.baoshengda-tech.com/waterproof-membrane-switch/); [backlit membrane switch — mounted sample review](https://www.baoshengda-tech.com/backlit-membrane-switch/); [sample approval checklist](https://www.baoshengda-tech.com/insights/sample-approval-checklist-membrane-switch-mass-production.html). These are manufacturer guidance, not independent standards, project-specific test results or evidence of interchangeability.

Engineering review needed: confirm datum scheme and housing sections; approved key/pin map and connector view, dimensions and tolerances; installation process and fixture; lighting supply and driver scope; project-specific exposure, test methods, limits, specimen count, authorized functional checks and acceptance owner. Confirm author, source/image rights and publication permission before external use. No customer, measured sample, certification, rating or completed test is claimed.
