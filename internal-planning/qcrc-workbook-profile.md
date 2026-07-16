# QCRC Workbook Profile

This profile records workbook structure without participant-level values.

Source file: `C:/Users/Zane/Documents/SISMID-2026/data/QCRC_FINAL_Deidentified.xlsx`

SHA-256:
`2A441C242AB086ECFB2D2B4B9C862634FA53C68911B02F2EDC574BF25FF0B6D7`

Profile date: 2026-07-16

| Sheet | Rows | Named columns |
|---|---:|---:|
| `Main_Dataset` | 288 | 37 |
| `Oxygen_Delivery` | 42,606 | 6 |
| `SOFA` | 288 | 8 |
| `Long_Labs` | 15,919 | 29 |
| `Long_Vitals` | 143,220 | 11 |
| `Static_Compliance` | 18,281 | 11 |
| `PAO2_FIO2` | 5,252 | 5 |
| `ICU_Meds` | 869,554 | 7 |
| `Intake_Form` | 288 | 71 |
| `Daily_Form` | 3,612 | 36 |

## Teaching implications

- `Main_Dataset`, `SOFA`, and `Intake_Form` are feasible patient-level
  starting points.
- `Long_Labs`, `Long_Vitals`, and respiratory-support sheets are useful for
  longitudinal and irregular-observation lessons, but require explicit time
  indexing and disclosure review.
- `ICU_Meds` is large enough that it should not be used in a first-pass lab
  without a narrowed drug class, time window, and audited derived view.
- The row counts above do not validate clinical meaning, units, missing-value
  codes, or date-shifting rules.
