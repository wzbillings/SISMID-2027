# Private Local Data

This directory is ignored by Git. It is reserved for local copies of governed
data that should not be committed to a public repository.

For the QCRC workbook, prefer setting a local environment variable:

```r
Sys.getenv("SISMID_QCRC_WORKBOOK")
```

Record checksums, codebooks, and governance decisions in `internal-planning/`,
but keep raw participant-level files out of commits unless a human data steward
explicitly approves a private-repository exception.
