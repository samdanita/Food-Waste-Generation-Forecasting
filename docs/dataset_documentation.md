# Dataset source and documentation

## Source

| Item | Detail |
| --- | --- |
| Title | Food waste dataset: secondary school in Finland 2024-2025 (v1) |
| Authors | Arja Kuusisto (University of Vaasa), Jenni Latva (Uniarts Helsinki), Ella Wilén (City of Lapua) |
| Published | Zenodo, 24 June 2026 |
| DOI | https://doi.org/10.5281/zenodo.20825233 |
| Licence | CC BY 4.0: reuse allowed with credit |
| File | `Food waste data school Finland 2024-2025.xlsx`, 31.2 kB |
| MD5 | `3f7e610fedc1810f7e8bc1bd47103ee7` |

The raw file was obtained from a public GitHub copy (Febro24/Foodwaste_prediction). Its MD5 checksum matches the one published on Zenodo, so it is identical to the original.

**Citation:** Kuusisto, A., Latva, J., & Wilén, E. (2026). *Food waste dataset: secondary school in Finland 2024-2025* (v1) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.20825233

## Coverage

- One row per school day, 8 August 2024 to 11 April 2025: 155 days
- Baseline: first 135 days, to 14 March 2025
- Intervention: last 20 days, from 17 March 2025, when the school introduced artist-designed solutions to reduce waste
- Lunch menus repeat on a 25-day cycle

## Variables

| Raw column | Our name | Meaning | Unit |
| --- | --- | --- | --- |
| DATE | date | School day | date |
| MENU | menu | Lunch menu number, 1 to 25 | id |
| KSW kg | kitchen_kg | Kitchen and serving waste | kg |
| PW kg | plate_kg | Plate waste | kg |
| PW g | plate_g | Plate waste (not in the processed file) | g |
| DINERS | diners | Number of diners | people |
| PW/g/diner | plate_g_per_diner | Plate waste per diner | g |
| KSW/g/diner | kitchen_g_per_diner | Kitchen and serving waste per diner | g |
| (created) | total_kg | kitchen_kg + plate_kg, the forecasting target | kg |
| (created) | weekday | Day name | text |
| (created) | period | baseline or intervention | text |

## Known issues

| Issue | Handling |
| --- | --- |
| Kitchen waste missing on 2 September 2024 | Left missing in the processed file; interpolated only for tests that need a complete series |
| 7 April 2025: 6.51 kg but 6,751 g of plate waste | Flagged; kg value kept |
| 17 March 2025: per-diner values do not match a recalculation | Flagged; we do not use the per-diner columns |
| 22 weekdays without a record, in blocks that look like school holidays | Treated as closed days, never as zero |
| `MENU` gives numbers, not dish names | Used only as a category |
| Zenodo page does not describe the weighing procedure | Stated as a limitation |
