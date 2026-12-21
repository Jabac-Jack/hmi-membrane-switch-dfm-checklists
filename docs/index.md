# HMI & Membrane Switch DFM Engineering Reference

Open mechanical design-for-manufacturing (DFM) checklists, material selection tables, and non-confidential CAD reference files (`CC BY 4.0`) for OEM hardware engineers designing custom membrane switches, graphic overlays, and printed conductive leak detection sensors.

---

## 1. Open Mechanical CAD Reference Package (`BSD-REF-MS01` & `BSD-REF-LDS01`)

Download free, vendor-neutral generic STEP, DXF, and PDF mechanical reference drawings to verify enclosure recess geometry, tail exit clearances, and hollow-pad mounting footprints before tooling:

- **GitHub Repository (`cad-reference/` + 11 DFM Checklists):** [Jabac-Jack/hmi-membrane-switch-dfm-checklists](https://github.com/Jabac-Jack/hmi-membrane-switch-dfm-checklists/tree/main/cad-reference)
- **Permanent CERN Zenodo Archive (DOI `10.5281/zenodo.25371258`):** [zenodo.org/records/25371258](https://zenodo.org/records/25371258)
- **Live Interactive Tool:** [Interactive Membrane Switch Stack-Up & Housing Recess Depth Calculator (PET vs. PC Matrix)](https://www.baoshengda-tech.com/membrane-switch-stackup-calculator/) — estimate nominal layer thickness and enclosure recess range directly in your browser, compare PET vs. PC overlays, and attach the stack-up summary to an RFQ.

Included generic models:

| Reference ID | Part Type | Included Formats | Purpose |
| :--- | :--- | :--- | :--- |
| `BSD-REF-MS01` | Generic Membrane Switch & Graphic Overlay Housing Recess | `.STEP`, `.DXF`, `.PDF`, `.STL`, `.PNG` | Enclosure recess clearance, adhesive ledge, and tail exit slot review |
| `BSD-REF-LDS01` | Generic Conductive Film Leak Sensor Hollow Pad | `.STEP`, `.DXF`, `.PDF`, `.STL`, `.PNG` | 0.125 mm PET sensor footprint, mounting cutout, and trace exit layout |

> **Note:** All files are generic, non-customer engineering references released under `CC BY 4.0`. Always validate final mechanical tolerances against your specific stack-up drawing.

---

## 2. PET (Polyester) vs. Polycarbonate (PC) Graphic Overlay Selection Matrix

Selecting the correct top graphic overlay film directly impacts actuation fatigue life, chemical resistance, embossing behavior, and bonding integrity across industrial, medical, and automotive HMI front panels.

| Engineering Criterion | PET (Polyester) | Polycarbonate (PC) |
| :--- | :--- | :--- |
| **Flex & Actuation Life** | Higher fatigue resistance; preferred for high-cycle tactile domes and keypad overlays | Lower flex fatigue life; best suited for low-actuation bezels, nameplates, and flat displays |
| **Chemical & Solvent Resistance** | Strong resistance to common industrial cleaners, alcohols, oils, and mild acids | More susceptible to stress cracking under aggressive ketones, aromatics, and harsh solvents |
| **Outdoor UV / Weathering** | Available in UV-stabilized hard-coated grades; slower yellowing in typical indoor/sheltered use | Standard grades yellow faster outdoors unless paired with UV-blocking hard coat |
| **Embossing & Shaping** | Supports rim, dome, and pillow embossing with defined tooling geometry | Easy to thermoform and emboss with tight radius profiles for custom bezels |
| **Optical Clarity & Anti-Glare** | Strong clarity with matte, velvet, or hard-coated anti-glare/anti-scratch finishes | Excellent optical clarity for dead-front LED windows and clear display cutouts |
| **Adhesive Bonding** | Commonly laminated with acrylic transfer adhesives such as 3M 467MP / 468MP to aluminum, stainless steel, or smooth ABS/PC housings | Commonly laminated with 3M 467MP / 468MP; match adhesive thickness to enclosure surface roughness |

---

## 3. Conductive Printed Film Leak Detection Sensor Integration Notes

Printed flexible film leak sensors offer ultra-low-profile, peel-and-stick liquid ingress monitoring for tight mechanical envelopes such as liquid-cooled server manifolds, EV/BESS coolant trays, and IVD medical equipment drip pans.

- **Typical Construction:** `0.125 mm` PET substrate + anti-migration carbon ink sensing electrodes + hollow cutouts (ring and square reference footprints) + 3M 467MP mounting adhesive.
- **Target Fluids (Strict Engineering Boundary):** **Conductive / water-based liquids only** (for example: PG25 glycol coolant, tap/cooling water, and aqueous saline or IVD fluids).
- **Explicit Exclusion:** Do **not** specify conductive resistive film sensors for **dielectric oils, Fluorinert / fluorochemical coolants, or ultrapure deionized (DI) water**.
- **Design Tip:** Always route the tail exit outside the potential pooling zone and avoid sharp creases directly over carbon-silver transition junctions.

---

## 4. Manufacturing Capabilities & Free 24h DFM Review

Maintained by **Shenzhen Baoshengda Technology Co., Ltd.** (Shenzhen, China; independently incorporated in 2007). Certified quality management systems:

- **ISO 9001:2015** (CEPREI, valid through `2029-08-30`)
- **IATF 16949:2016** (CEPREI, valid through `2029-08-25`) — supporting automotive HMI and Tier-1/Tier-2 OEM requirements.

Explore core OEM engineering pages and technical resources:

- [Interactive Stack-Up & Housing Recess Calculator](https://www.baoshengda-tech.com/membrane-switch-stackup-calculator/)
- [Custom Membrane Switch OEM](https://www.baoshengda-tech.com/custom-membrane-switch/)
- [Graphic Overlay Film Panels](https://www.baoshengda-tech.com/graphic-overlay-film-panel/)
- [Waterproof Membrane Switch Solutions](https://www.baoshengda-tech.com/waterproof-membrane-switch/)
- [Backlit Membrane Switch Engineering](https://www.baoshengda-tech.com/backlit-membrane-switch/)
- [Conductive Printed Film Leak Detection Sensors](https://www.baoshengda-tech.com/leak-detection-sensor/)
- [Request a Free 24h DFM Review / Quote](https://www.baoshengda-tech.com/request-quote/)

**Direct Engineering & RFQ Contact:** `szbld@vip.163.com`
