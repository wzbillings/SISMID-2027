# QCRC Governance Notes

The QCRC workbook is treated as Tier C governed data.

## Storage decision for this scaffold

The raw workbook is not committed in this initial public-site scaffold. The
reason is practical: a GitHub repository exposes committed files even if Quarto
does not link or render them. A future private-repository exception should be
approved explicitly by the data steward.

## Local access pattern

Store the workbook outside Git or in ignored `data-private/`, then point R to it
with:

```r
Sys.setenv(SISMID_QCRC_WORKBOOK = "path/to/QCRC_FINAL_Deidentified.xlsx")
```

Course scripts should read from `Sys.getenv("SISMID_QCRC_WORKBOOK")` and fail
with a clear message if the file is absent.

## Current workbook fingerprint

Source path used for the initial scaffold:
`C:/Users/Zane/Documents/SISMID-2026/data/QCRC_FINAL_Deidentified.xlsx`

SHA-256:
`2A441C242AB086ECFB2D2B4B9C862634FA53C68911B02F2EDC574BF25FF0B6D7`

The workbook-level profile is stored in `qcrc-workbook-profile.md`.

## Before course use

- Create or obtain an authoritative codebook.
- Record approved audience, storage rules, and derived-data release rules.
- Define patient and time keys for every sheet used in a lesson.
- Resolve units, missing-value strings, and mixed-type columns in scripts.
- Build derived teaching views with assertions and disclosure review.
- Use patient-level resampling for any validation or prediction exercise.
- Avoid printing rare timestamped trajectories or exact shifted dates.
