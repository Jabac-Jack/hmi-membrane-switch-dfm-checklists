# OEM HMI, Membrane Switch & Thin-Film Sensor DFM Checklists

Open, editable Design-for-Manufacturing (DFM) engineering checklists for hardware, industrial controls, medical device, automotive, and robotics OEM teams specifying custom front-panel interfaces and thin-film sensors.

Maintained by **[Shenzhen Baoshengda Technology Co., Ltd. (Baoshengda)](https://www.baoshengda-tech.com/)** — an **ISO 9001:2015** and **IATF 16949:2016** certified custom OEM manufacturer in Shenzhen, China (incorporated 2007).

> **Live Interactive Engineering Tools & Docs**
> - **Stack-Up & Housing Recess Depth Calculator (PET vs. PC Matrix):** [baoshengda-tech.com/membrane-switch-stackup-calculator/](https://www.baoshengda-tech.com/membrane-switch-stackup-calculator/) — estimate nominal layer thickness & enclosure recess range online and attach the summary straight to an RFQ.
> - **Formatted Documentation (Read the Docs):** [hmi-membrane-switch-dfm-checklists.readthedocs.io](https://hmi-membrane-switch-dfm-checklists.readthedocs.io/en/latest/)
> - **Permanent CAD Archive (CERN Zenodo DOI):** [10.5281/zenodo.25371258](https://zenodo.org/records/25371258)

---

## Why Use These Checklists?

Most sampling delays and field failures on custom front panels come from missing interface details between the enclosure, PCB connector, adhesive stack-up, and artwork revision — not from the printing itself. Each checklist gives your mechanical, electrical, and sourcing engineers a structured pre-RFQ and pre-sampling sign-off record.

- **Vendor-neutral & editable**: Copy directly into your PLM, Notion, Confluence, or RFQ package.
- **No fabricated specs**: Mark unknown items `OPEN` until verified against approved drawings and qualification tests.
- **Covers real field failure modes**: Tail crease fractures, LED light bleed, washdown seal lifting, false FSR triggers, and conductive coolant leak placement.

---

## Checklist Index (11 Engineering Templates)

### Core Membrane Switches & Graphic Overlays
| # | Engineering Checklist | Target Application | Technical Reference |
|---|---|---|---|
| 01 | [Custom Membrane Switch RFQ & DFM Checklist](checklists/01-custom-membrane-switch-rfq-dfm-checklist.md) | New OEM membrane switch RFQ & stack-up freeze | [Custom Membrane Switches](https://www.baoshengda-tech.com/custom-membrane-switch/) |
| 02 | [Waterproof Adhesive Seal, Fastening & Tail Exit Checklist](checklists/02-waterproof-ip67-tail-exit-sealing-checklist.md) | Washdown, outdoor & IP-sealed control panels | [Waterproof Membrane Switches](https://www.baoshengda-tech.com/waterproof-membrane-switch/) |
| 03 | [LED / LGF Backlight Isolation & Light-Bleed Checks](checklists/03-led-lgf-backlit-light-bleed-checks.md) | Night-readable backlit keypads & light-guide films | [Backlit Membrane Switches](https://www.baoshengda-tech.com/backlit-membrane-switch/) |
| 04 | [FPC / ZIF Connector & Installed Bend Radius Checklist](checklists/04-fpc-zif-connector-bend-radius-checklist.md) | FPC tail routing, stiffener & ZIF contact alignment | [FPC Membrane Switches](https://www.baoshengda-tech.com/fpc-membrane-switch/) |
| 07 | [Graphic Overlay & Housing Assembly DFM](checklists/07-graphic-overlay-housing-assembly-dfm.md) | PET/PC overlays mating to ABS/sheet-metal housings | [Graphic Overlay & Film Panels](https://www.baoshengda-tech.com/graphic-overlay-film-panel/) |
| 09 | [OEM Keypad Replacement Interface DFM](checklists/09-oem-keypad-replacement-interface-dfm.md) ([Short Version](checklists/09a-oem-keypad-replacement-short-checklist.md)) | Legacy equipment keypad & faceplate refurbishment | [HMI Panel Solutions](https://www.baoshengda-tech.com/hmi-panel-solution/) |

### Medical, Automotive, Robotics FSR & Liquid Leak Sensors
| # | Engineering Checklist | Target Application | Technical Reference |
|---|---|---|---|
| 08 | [Automotive HMI Flex Tail & Connector DFM](checklists/08-automotive-hmi-flex-tail-connector-dfm.md) | Automotive & commercial-vehicle HMI assemblies (IATF 16949) | [Automotive HMI Solutions](https://www.baoshengda-tech.com/automotive-hmi/) |
| 10 | [Medical Device Overlay Cleaning & Readability DFM](checklists/10-medical-overlay-cleaning-readability-dfm.md) | Wipe-down hospital & IVD front panels | [Medical Device HMI](https://www.baoshengda-tech.com/medical-device-hmi/) |
| 05 | [Thin-Film FSR Robot Gripper Contact Validation](checklists/05-fsr-robot-gripper-contact-validation.md) | Robotic gripper contact & thin-film force sensing | [FSR Pressure Sensors](https://www.baoshengda-tech.com/fsr-pressure-sensor/) |
| 06 | [Conductive Liquid Leak Sensor Placement Guide](checklists/06-conductive-liquid-leak-sensor-placement-guide.md) | AI liquid-cooled servers (PG25), EV/BESS coolant & IVD trays *(conductive/water-based liquids only)* | [Printed Leak Detection Sensors](https://www.baoshengda-tech.com/leak-detection-sensor/) |

> **Scope Boundary for Leak Detection (`06`)**: Printed carbon-ink leak detection film sensors operate via electrical conduction and are designed for **conductive / water-based liquids only** (e.g., water-glycol coolants such as PG25, tap/condensate water, aqueous IVD reagents). They are **not** intended for non-conductive dielectric oils, fluorinert fluids, or ultrapure deionized water.

---

## Open 3D CAD & DXF Reference Packages (`cad-reference/`)

Ready-to-import neutral `.STEP`, `.STL`, `1:1 .DXF`, `.PNG`, and `.PDF` engineering packages (CC BY 4.0, 100% original vendor-neutral geometry):

| Package | CAD & Drawing Files | Engineering Scope | Technical Reference |
|---|---|---|---|
| **BSD-REF-MS01** | [cad-reference/README.md](cad-reference/README.md#1-bsd-ref-ms01--membrane-switch--graphic-overlay-housing-recess-reference) | Recessed housing pocket, adhesive sealing land & ZIF tail clearance (`.STEP`, `.STL`, `.DXF`, `.PNG`, `.PDF`) | [Custom Membrane Switches](https://www.baoshengda-tech.com/custom-membrane-switch/) · [Graphic Overlays](https://www.baoshengda-tech.com/graphic-overlay-film-panel/) |
| **BSD-REF-LDS01** | [cad-reference/README.md](cad-reference/README.md#2-bsd-ref-lds01--conductive-liquid-leak-detection-sensor-hollow-cutout-pet-pad-reference) | `0.125 mm` PET hollow-cutout pad & `3M 467MP` liner *(conductive/water-based liquids only; excludes dielectric oils/Fluorinert/DI water)* | [Printed Leak Detection Sensors](https://www.baoshengda-tech.com/leak-detection-sensor/) |

---

## How to Use in Your Engineering Workflow

1. Pick the checklist matching your front-panel or sensor sub-assembly.
2. Fill in project revision, owner, and target housing/connector drawings; leave unverified parameters marked `OPEN`.
3. Attach the completed markdown/PDF checklist to your supplier RFQ package so DFM questions are resolved before tooling.

---

## Need a Pre-Tooling DFM Review or Custom Sample?

- **Engineering & RFQ Portal**: [Request a Quote / DFM Review](https://www.baoshengda-tech.com/request-quote/)
- **Direct Engineering & Sourcing Desk**: `szbld@vip.163.com`
- **Verified Quality Systems**: ISO 9001:2015 & IATF 16949:2016 (Shenzhen, Guangdong, China)
- **More Engineering Guides**: [Baoshengda Technical Insights](https://www.baoshengda-tech.com/insights/)

---

## License

Documentation and checklists in this repository are licensed under **[Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE)**. You are free to use, adapt, and include them in internal OEM engineering reviews with attribution.
