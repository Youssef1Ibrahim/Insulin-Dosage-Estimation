# Data: AZT1D

## Source

AZT1D: A Real-World Dataset for Type 1 Diabetes.
Mendeley Data, Version 1, published 27 May 2025.
DOI: 10.17632/gk9m674wcx.1
URL: https://data.mendeley.com/datasets/gk9m674wcx/1

Authors: Saman Khamesian, Asiful Arefeen, Bithika M. Thompson, Adela Grando,
Hassan Ghasemzadeh. Mayo Clinic Arizona and Arizona State University.

## License

Creative Commons Attribution 4.0 International (CC BY 4.0).
https://creativecommons.org/licenses/by/4.0

You may share, copy and modify the data, including commercially, as long as you
give appropriate credit, link to the license, and say if changes were made. If
you use this data in a report or paper, cite the publication above.

## What is here

`cgm/Subject 1.csv` to `cgm/Subject 25.csv` are the 25 per-subject files exactly
as published. They were not edited, renamed or re-encoded.

Each row is one event, not a fixed time grid. Columns:

| Column | Meaning |
|---|---|
| EventDateTime | timestamp, local time (Arizona) |
| DeviceMode | pump mode: regular, sleep or exercise |
| BolusType | type of bolus event |
| Basal | basal insulin rate |
| CorrectionDelivered | correction insulin delivered |
| TotalBolusInsulinDelivered | total bolus insulin delivered |
| FoodDelivered | insulin delivered for food |
| CarbSize | carbohydrate amount |
| CGM | continuous glucose reading |

25 files, 306,712 rows in total, 10.67 MiB.

`manuscript/AZT1D_manuscript.pdf` is the paper describing the dataset.
`AZT1D_original_README.txt` is the README that ships inside the published archive.

## What is not here

The published archive also contains a `Visual Statistics/` folder: 1,148 PNG and
95 PDF charts, 861 MiB in total. It holds generated per-subject charts only, no
additional data, so it is left out of this repository.

The archive itself is a single 740 MiB zip (`AZT1D 2025.zip`, sha256
2c6b4183fdc729c708c1b3230ab1988d2c9006dd35729537f2de07f649f0d113). Download it
from the DOI above if you need the charts.

## Provenance

Downloaded on 29 November 2026, checked against the sha256 published by Mendeley,
then the 25 CSVs were copied out unmodified.
