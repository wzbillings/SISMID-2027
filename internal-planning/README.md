# Internal Planning

This directory stores course-development context for Alex and Zane. It is
excluded from the Quarto render and is not linked from the learner-facing site.

Important caution: if this Git repository is made public, files in this
directory become public too even though the website does not render them. Review
this directory before changing repository visibility or publishing a remote.

## Current policy

- Commit planning briefs, design notes, public-source summaries, and governance
  decisions.
- Do not commit raw Tier C participant-level data by default.
- Store governed raw data in `data-private/` or another approved local path.
- Record checksums and profiles for governed files when that helps
  reproducibility without exposing row-level records.
