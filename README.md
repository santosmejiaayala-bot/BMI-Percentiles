# CDC 2022 BMI-for-Age Percentile Explorer

## Overview

An R Shiny application that visualizes BMI-for-age reference curves and estimates a percentile from a user's age, sex, and BMI. It also displays the corresponding CDC weight-status category.

## Features

- Interactive 5th, 50th, 85th, and 95th percentile curves.
- Filters for sex, age range, and visible percentile curves.
- BMI percentile calculator with age input in years or months.
- A second visualization showing the BMI category bands and the user's position.

## Data and calculation

The app reads `bmi-age-2022.csv`, which contains age-in-months reference values, LMS parameters, and percentile values. The calculation uses the LMS transformation for values through the 95th percentile and the supplied upper-tail `sigma` field above the 95th percentile.

The reference data covers 24–240 months (2–20 years). The application validates the calculator age against this supported range; it should not extrapolate beyond the supplied reference data. Weight-status labels follow the CDC categories: underweight (<5th percentile), healthy weight (5th to <85th), overweight (85th to <95th), obesity (≥95th), and severe obesity (≥120% of the 95th percentile or BMI ≥35 kg/m²). See the [CDC child and teen BMI categories](https://www.cdc.gov/bmi/child-teen-calculator/bmi-categories.html).

Include the original CDC data citation and any applicable usage notes when redistributing the dataset.

## Run locally

Install R, then install the packages used by the app:

```r
install.packages(c("shiny", "ggplot2", "plotly", "dplyr", "tidyr"))
```

Open this directory in RStudio and run:

```r
shiny::runApp()
```

The app expects `bmi-age-2022.csv` to be in the same directory as `app.R`.

## Important interpretation note

This is an educational percentile explorer, not a diagnostic tool or substitute for clinical assessment. BMI-for-age interpretation depends on the relevant clinical context and the reference standard being used. The CDC notes that the child/teen BMI calculator is intended for ages 2 through 19; age 20 is included here because the supplied reference series extends to 240 months, so treat the 20-year endpoint as a chart-data boundary rather than a clinical calculator recommendation.

## Files

- `app.R` — Shiny application.
- `bmi-age-2022.csv` — reference data used by the app.
