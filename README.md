# SISMID 2027 Modern Regression Materials

This repository is the planning and website home for the 2027 SISMID course
being redesigned by Alex Edwards and Zane Billings.

The course is pivoting from general R programming for infectious-disease
modeling toward modern regression analysis in R for infectious-disease
epidemiology.

## Repository structure

- `index.qmd`, `course-map.qmd`, `schedule.qmd`, and `references.qmd` are the
  public Quarto site shell.
- `support/` contains learner-facing setup, dataset, and troubleshooting pages.
- `modules/` contains draft lesson modules, beginning with a single scaffold.
- `data-raw/` and `data-derived/` are placeholders for public or redistributable
  data workflows.
- `data-private/` is ignored by Git and is reserved for local governed data.

## Development

Open `SISMID-2027.Rproj`, then render the site with:

```sh
quarto render
```

Generated website files are written to `docs/`.
