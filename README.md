# REI-00 · The First Child

An unofficial, non-commercial *Neon Genesis Evangelion* fan-art PCB that uses white silkscreen, black solder mask, and exposed ENIG copper to turn a portrait and a pilot dossier into a two-sided collectible board.

[中文](README.zh-CN.md) · [Manufacturing notes](#manufacturing-notes) · [Validation](#validation) · [Release notes](docs/release-v1.0.0.md)

![REI-00 dimensions and the three finishes used on its two-sided PCB](assets/rei-00-social-preview.jpg)

The cover illustrates the material palette. This public edition documents the engineering workflow and recorded validation. **Manufacturing files passed design-stage acceptance. The first physical sample is pending.**

## Design overview

- The front portrait uses white silkscreen and black mask as negative space, with exposed copper picking out the frame and mechanical details.
- The reverse uses a pilot dossier layout and exposed ENIG linework. Its text is oriented to read correctly when the board is flipped over.

## Artwork as manufacturing layers

The board is **65 × 95 mm** with **2 mm corner radii**, two copper layers, and **1.6 mm FR-4**. It has zero electrical nets, pads, vias, or drill holes. Each face uses three artwork layers.

| Material | Role in the design |
| --- | --- |
| Black solder mask | Background, shadows, and negative space |
| White silkscreen | Portrait highlights, linework, and dossier text |
| ENIG | Gold areas where copper and solder-mask openings overlap on the same face |

The copper and mask artwork was imported at **100 px/mm** in JLCEDA Pro. After a lower-resolution import narrowed the gaps between copper islands, the higher-resolution import and a local frame adjustment brought the board back within the existing design rules. See the [engineering workflow](docs/engineering-workflow.md) for the six-layer import, back-side orientation, and readback workflow.

```mermaid
flowchart LR
    Artwork["Six front and back artwork layers"] --> EDA["JLCEDA Pro layout and native DRC"]
    EDA --> Gerber["Native Gerber export"]
    Gerber --> Readback["Geometry checks and both face previews"]
```

## Manufacturing notes

The design uses black solder mask, white silkscreen, and ENIG on standard two-layer FR-4. The recorded acceptance run used **JLCEDA Pro V4.1.78**. The [engineering workflow](docs/engineering-workflow.md) explains the front and back layer import, native DRC, and Gerber readback.

The original artwork, Gerbers, native EDA files, and artwork-bearing previews remain in the local project pending permission for public distribution.

## Validation

| Recorded check | Final result |
| --- | --- |
| Native strict DRC after reopening the project | 0 errors, 0 warnings |
| Minimum copper spacing, front / back | 0.1506 / 0.1387 mm |
| Minimum silkscreen-to-opening gap, front / back | 0.1821 / 0.1916 mm |
| Openings without copper and silkscreen overlap with openings | 0 mm² each |
| Total ENIG area across both faces | 1,041.432 mm², or 8.437% of the two-face board area |

The [public validation record](docs/validation.json) contains numerical results from the existing Gerber readback and native DRC record. Fine rear copper corners and the front silkscreen’s coverage remain physical checks.

## Project files

| Directory | Contents |
| --- | --- |
| [`assets/`](assets/) | Cover illustrating the board's material palette |
| [`docs/`](docs/) | Engineering workflow, recorded measurements, and release notes |

## Rights and credits

REI-00 is unofficial, non-commercial fan art based on *Neon Genesis Evangelion*. The project has no official affiliation, endorsement, or authorization. The characters, names, and related visual elements belong to their respective rights holders. No license for third-party art or other third-party material is granted.
