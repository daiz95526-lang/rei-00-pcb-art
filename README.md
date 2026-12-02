# REI-00 · The First Child

A portrait of Rei Ayanami in white silkscreen on the front. A pilot dossier with gold EVA-00 linework on the back. REI-00 is an unofficial, non-commercial *Neon Genesis Evangelion* fan-art PCB designed in JLCEDA Pro.

**65 × 95 mm · Two-layer FR-4 · Black solder mask, white silkscreen and ENIG**

[中文](README.zh-CN.md) · [Engineering workflow](docs/engineering-workflow.md) · [Validation](#validation) · [Download engineering notes](https://github.com/daiz95526-lang/rei-00-pcb-art/releases/tag/v1.0.0)

## Artwork and fabrication

- **Front.** White silkscreen and black negative space shape the portrait. Exposed copper picks out the frame and mechanical details.
- **Back.** The EVA-00 linework is in ENIG. The dossier reads upright when the board is flipped over.

Copper, solder-mask openings and silkscreen form each face. Gold appears where copper and mask openings overlap. The substrate is 1.6 mm FR-4 with 2 mm corner radii. The board has zero electrical nets, pads, vias or drill holes.

The copper and mask artwork was imported at **100 px/mm**. Higher-resolution import and a local adjustment at the outer frame brought tight copper gaps and board-edge clearances within the existing rules. The [engineering workflow](docs/engineering-workflow.md) describes the layer setup, flip orientation and native Gerber readback.

## Validation

| Recorded check | Final result |
| --- | --- |
| JLCEDA Pro V4.1.78 strict DRC after reopening | 0 errors, 0 warnings |
| Minimum copper spacing, front / back | 0.1506 / 0.1387 mm |
| Minimum silkscreen-to-opening gap, front / back | 0.1821 / 0.1916 mm |
| Openings without copper and silkscreen overlap with openings | 0 mm² each |
| Total ENIG area on both faces | 1,041.432 mm², or 8.437% of the two-face board area |

The [validation record](docs/validation.json) contains values from the archived DRC and Gerber readback. The first physical sample is pending. Fine rear copper corners and front silkscreen coverage remain first-sample checks.

## Public files and rights

The [v1.0.0 package](docs/release-v1.0.0.md) contains the workflow and numerical validation record. The character artwork, six manufacturing layers, native EDA project, Gerber package and artwork-bearing previews remain local pending confirmation of public-distribution rights.

REI-00 has no official affiliation, endorsement or authorization. The characters, names and related visual elements belong to their respective rights holders. No license for third-party art is granted. [khara fan-creation guidelines](https://www.khara.co.jp/guideline-en/)
