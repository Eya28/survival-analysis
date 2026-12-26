# Survival Analysis (`lung` dataset)

Kaplan-Meier survival analysis and Cox proportional hazards modelling of the `lung` dataset
shipped with the R survival package (NCCTG advanced lung cancer study, 228 patients,
165 events). Coursework project.

## What this project does

1. Data exploration: structure of the dataset and identification of the time-to-event
   variables (`time` in days, `status` with 1 = censored, 2 = dead).
2. Overall survival: null Kaplan-Meier model and survival curve (`survfit` + `ggsurvplot`).
3. Exploratory age split: cut-point chosen with `surv_cutpoint` (70 years), Kaplan-Meier
   curves by age group with a risk table, and a log-rank test (`survdiff`).
4. Cox proportional hazards models:
   * univariate model with continuous age,
   * multivariate model with age, sex and caloric intake (`meal.cal`),
   * formal and graphical checks of the proportional hazards assumption (`cox.zph`,
     `ggcoxzph`), removal of the variable violating the assumption, and hazard ratios
     reported with `gtsummary` regression tables.

## Key results

* Median survival: 310 days (95% CI: 285-363).
* Univariate Cox model: age is associated with survival (HR = 1.02 per year, p = 0.042);
  proportional hazards assumption satisfied (p = 0.56).
* Multivariate model (age, sex, `meal.cal`; 181 patients, 47 excluded for missing values):
  `meal.cal` violates the proportional hazards assumption (p = 0.031) and is not significant
  (p = 0.57), so it is dropped.
* Final age + sex model (all 228 patients): sex is a significant protective factor
  (HR = 0.60, 95% CI 0.43-0.83, p = 0.002; female vs male), while age is borderline
  (HR = 1.02, p = 0.065). Proportional hazards assumption satisfied (global p = 0.25).

## Limitations

* The age cut-point is chosen to maximise the group difference, so the age-group comparison
  is exploratory; the continuous Cox models are the more reliable analysis.
* Complete cases are used in the three-variable model, so missing values are not imputed.
* The data come from a clinical study, not from real-world data sources.

## Repository structure

    02b_survival_assignment.Rmd   # full analysis source (R Markdown)
    README.md
    .gitignore

## How to reproduce

    install.packages(c("survival", "survminer", "tidyverse", "dplyr", "gtsummary", "rmarkdown"))
    rmarkdown::render("02b_survival_assignment.Rmd")

The dataset is loaded directly from the `survival` package, so no download is needed.
Rendered with R 4.4.2.

## Data source

Therneau TM. A Package for Survival Analysis in R: the `lung` dataset (NCCTG lung cancer
study), distributed with the [survival](https://cran.r-project.org/package=survival) R package.
The data are de-identified and publicly distributed as package data.
