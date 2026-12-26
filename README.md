# Survival Analysis in R: the `lung` dataset

Kaplan-Meier survival analysis and Cox proportional hazards modelling of the
[`lung`](https://www.rdocumentation.org/packages/survival/topics/lung) dataset
shipped with the R **survival** package (NCCTG advanced lung cancer study,
228 patients, 165 events).

## What this project does

1. **Data exploration** — structure of the dataset, identification of the
   time-to-event variables (`time` in days, `status` with 1 = censored /
   2 = dead).
2. **Overall survival** — null Kaplan-Meier model and survival curve
   (`survfit` + `ggsurvplot`).
3. **Dichotomized age** — optimal age cut-point found with `surv_cutpoint`
   (70 years), age-group Kaplan-Meier curves with risk table, and log-rank
   test (`survdiff`).
4. **Cox proportional hazards models** —
   - univariate model with continuous age,
   - multivariate model with age, sex and caloric intake (`meal.cal`),
   - formal and graphical checks of the proportional hazards assumption
     (`cox.zph`, `ggcoxzph`), removal of the variable violating the
     assumption, and interpretation of hazard ratios via `gtsummary`
     regression tables.

## Key results

- Median survival: **310 days** (95% CI: 285–363).
- Survival differs strongly by age group (cut-point 70 years):
  log-rank χ² = 113, **p < 2e-16**.
- Univariate Cox model: age is associated with survival
  (HR = 1.02 per year, p = 0.042); PH assumption satisfied (p = 0.56).
- Multivariate model: `meal.cal` violates the PH assumption (p = 0.031) and
  is dropped. In the final age + sex model, sex is a significant protective
  factor (HR = 0.60, 95% CI 0.43–0.83, p = 0.002; female vs male), while age
  is borderline (HR = 1.02, p = 0.065). PH assumption satisfied
  (global p = 0.25).

## Repository structure

```
├── 02b_survival_assignment.Rmd   # full analysis source (R Markdown)
├── 02b_survival_assignment.pdf   # rendered report
├── README.md
└── .gitignore
```

## How to reproduce

```r
install.packages(c("survival", "survminer", "tidyverse", "dplyr", "gtsummary", "rmarkdown"))
rmarkdown::render("02b_survival_assignment.Rmd")
```

The dataset is loaded directly from the `survival` package — no download
needed. Rendered with R 4.4.2.

## Data source

Therneau TM. *A Package for Survival Analysis in R* — the `lung` dataset
(NCCTG lung cancer study), distributed with the
[survival](https://CRAN.R-project.org/package=survival) R package. The data
are de-identified and publicly distributed as package data.
