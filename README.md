# REI-00 · The First Child

An unofficial, non-commercial *Evangelion* fan-art PCB. Rei Ayanami’s portrait fills the front, and a gold EVA-00 drawing anchors the reverse dossier. Black solder mask, white silkscreen, and ENIG copper form the artwork.

[中文](README.zh-CN.md) · [Fabrication](#fabrication) · [Validation](#validation) · [Release notes](docs/release-v1.1.0.md)

![Rei Ayanami's portrait alongside the flipped EVA-00 dossier, rendered from the final Gerbers](assets/rei-00-social-preview.jpg)

The artwork shown here comes from the final Gerber geometry. **Manufacturing files passed design-stage acceptance. The first physical sample is pending.**

## Showcase

| Front · Rei Ayanami | Back · EVA-00, flipped for reading |
| :---: | :---: |
| [![Rei Ayanami portrait with white silkscreen and gold mechanical details](REI-00-Standalone-Starter/Rei-Ayanami/06-Validation/Native-Final/Gerber-Front-Final-2080x3040.png)](REI-00-Standalone-Starter/Rei-Ayanami/06-Validation/Native-Final/Gerber-Front-Final-2080x3040.png) | [![Reverse dossier with full ENIG EVA-00 linework](REI-00-Standalone-Starter/Rei-Ayanami/06-Validation/Native-Final/Gerber-Back-Final-2080x3040.png)](REI-00-Standalone-Starter/Rei-Ayanami/06-Validation/Native-Final/Gerber-Back-Final-2080x3040.png) |

Select either face for its 2080 × 3040 Gerber preview.

## Artwork as manufacturing layers

The board is **65 × 95 mm** with **2 mm corner radii**, two copper layers, and **1.6 mm FR-4**. It has zero electrical nets, pads, vias, or drill holes. Each face uses three artwork layers.

| Material | Role in the design |
| --- | --- |
| Black solder mask | Background, shadows, and negative space |
| White silkscreen | Portrait highlights, linework, and dossier text |
| ENIG | Gold areas where copper and solder-mask openings overlap on the same face |

The copper and mask artwork was imported at **100 px/mm** in JLCEDA Pro. After a lower-resolution import narrowed the gaps between copper islands, the higher-resolution import and a local frame adjustment brought the board back within the existing design rules. See the [engineering workflow](REI-00-Standalone-Starter/Rei-Ayanami/08-Docs/engineering-workflow.md) for the six-layer import, back-side orientation, and readback workflow.

```mermaid
flowchart LR
    Artwork["Six front and back artwork layers"] --> EDA["JLCEDA Pro layout and native DRC"]
    EDA --> Gerber["Native Gerber export"]
    Gerber --> Readback["Geometry checks and both face previews"]
```

## Fabrication

1. Clone or download the full repository. Open [REI-00-Phase1.eprj3](REI-00-Standalone-Starter/Rei-Ayanami/04-EDA-Project/Native-Final/REI-00-Phase1/REI-00-Phase1.eprj3) with its sibling folders in place, or import the [single-file EPRO2](REI-00-Standalone-Starter/Rei-Ayanami/04-EDA-Project/Native-Final/REI-00-Native-Final.epro2). The recorded acceptance run used **JLCEDA Pro V4.1.78**.
2. For an independent CAM preview, load the [final Gerber ZIP](REI-00-Standalone-Starter/Rei-Ayanami/05-Manufacturing/Native-Final/REI-00-Native-Final-Gerber.zip). The [SHA-256 manifest](docs/SHA256SUMS) covers the Gerbers and the single-file EDA archive.
3. Before ordering, use the [manufacturing specification](REI-00-Standalone-Starter/Rei-Ayanami/05-Manufacturing/Order-Specification.md) to review both faces in CAM and check the outline, finish, drill status, and factory order-mark placement. Confirm the final board’s eligibility separately if using a fabrication coupon.

## Validation

| Recorded check | Final result |
| --- | --- |
| Native strict DRC after reopening the project | 0 errors, 0 warnings |
| Minimum copper spacing, front / back | 0.1506 / 0.1387 mm |
| Minimum silkscreen-to-opening gap, front / back | 0.1821 / 0.1916 mm |
| Openings without copper and silkscreen overlap with openings | 0 mm² each |
| Total ENIG area across both faces | 1,041.432 mm², or 8.437% of the two-face board area |

The [acceptance report](REI-00-Standalone-Starter/Rei-Ayanami/06-Validation/Native-Final/Final-Acceptance.md) includes the [native DRC record](REI-00-Standalone-Starter/Rei-Ayanami/06-Validation/Native-Final/Native-DRC-and-PCB-Info.json), [Gerber readback](REI-00-Standalone-Starter/Rei-Ayanami/06-Validation/Native-Final/Native-Gerber-Readback.json), and first-sample risks. Fine rear copper corners and the front silkscreen’s coverage remain physical checks.

## Project files

| Directory | Contents |
| --- | --- |
| [`assets/`](assets/) | Cover composed from the final Gerber previews |
| [`docs/`](docs/) | Release notes and file checksums |
| [`03-Design-Assets/`](REI-00-Standalone-Starter/Rei-Ayanami/03-Design-Assets/) | Artwork and separated fabrication layers |
| [`04-EDA-Project/`](REI-00-Standalone-Starter/Rei-Ayanami/04-EDA-Project/) | Native source tree and single-file EDA archive |
| [`05-Manufacturing/`](REI-00-Standalone-Starter/Rei-Ayanami/05-Manufacturing/) | Final Gerber package and order specification |
| [`06-Validation/`](REI-00-Standalone-Starter/Rei-Ayanami/06-Validation/) | Acceptance records and full-resolution previews |
| [`08-Docs/`](REI-00-Standalone-Starter/Rei-Ayanami/08-Docs/) | Engineering workflow |

[Engineering changelog](REI-00-Standalone-Starter/Rei-Ayanami/CHANGELOG.md)

## PCB Art Studio

| Related project | |
| --- | --- |
| <a href="https://github.com/daiz95526-lang/cassell-college-pcb-card"><img src="https://raw.githubusercontent.com/daiz95526-lang/cassell-college-pcb-card/main/images/social-preview.jpg" width="320" alt="Cassell College front and back in black and gold"></a> | **[Cassell College PCB Card](https://github.com/daiz95526-lang/cassell-college-pcb-card)**<br>A Dragon Raja-inspired campus credential with a World Tree seal, Gothic academy, and double-sided ENIG artwork. |

## Rights and credits

REI-00 is unofficial, non-commercial fan art based on *Neon Genesis Evangelion*. Its characters, setting, names, and related visual elements belong to their respective rights holders. The project claims no official affiliation, endorsement or authorization. This repository grants no license to third-party artwork. Clearance for sharing artwork, renders, and manufacturing files depends on the intended use.
