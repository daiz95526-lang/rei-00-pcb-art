# REI-00 v1.0.0 · Public engineering notes

This public documentation release records the fabrication workflow and design-stage validation for REI-00, an unofficial, non-commercial Evangelion fan-art PCB. The project has no official affiliation, endorsement, or authorization. The first physical sample is pending.

## Highlights

- Front portrait and flipped reverse dossier built across copper, solder-mask openings, and silkscreen on both sides of a two-layer FR-4 board.
- Reimported the copper and mask artwork at 100 px/mm and adjusted the outer frame locally. The final native strict DRC record shows 0 errors and 0 warnings after reopening the project.
- Gerber readback measured 0.1506 mm front and 0.1387 mm rear minimum copper spacing. Areas with copper-free mask openings or silkscreen over openings were both 0 mm².

## Public download

`REI-00-v1.0.0-Engineering-Notes.zip` contains the [engineering workflow](engineering-workflow.md) and [recorded numerical measurements](validation.json). Artwork, native EDA projects, Gerbers, and artwork-bearing previews await clearance for public distribution and remain in the local project.

Factory CAM approval and first-sample fabrication remain pending.
