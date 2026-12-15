# Perceived Vaccine Effectiveness, Institutional Trust, and COVID-19 Vaccine Intention

This project examines the relationship between respondents’ demographic, socioeconomic, health-related, and political characteristics and their intention to receive a COVID-19 vaccine among U.S. adults who had not yet received a vaccine.

The analysis uses Wave 13 of the Longitudinal COVID-19 Survey, collected on February 9, 2021. Two multiple linear regression models are compared. The first model includes background characteristics. The second model additionally includes perceived vaccine effectiveness, perceived side-effect risk, and trust in the CDC and FDA.

## Research Question

Among U.S. adults who had not yet received a COVID-19 vaccine, which demographic, socioeconomic, health-related, political, and vaccine-related characteristics were associated with their intention to receive the vaccine?

The project examines whether background characteristics and vaccine-related beliefs are associated with vaccine intention after controlling for the other variables in the model.

## Data Source

The analysis uses Wave 13 of the Longitudinal COVID-19 Survey from the Harvard Dataverse:

- **Longitudinal COVID-19 Survey:** [Harvard Dataverse](https://doi.org/10.7910/DVN/MBBGNG)

The observational units are individual U.S. adult survey respondents.

The response variable is `vacc_plan_you`, which measures whether respondents plan to receive the COVID-19 vaccine when it is available. Responses range from 1, representing “Definitely no,” to 5, representing “Definitely yes.”

The background predictors include:

- age
- gender
- race
- Hispanic identity
- household income
- employment status
- health status
- political party
- political ideology

The second model additionally includes:

- perceived vaccine effectiveness (`vac_eff`)
- perceived vaccine side-effect risk (`vac_harm`)
- trust in the CDC (`trust_cdc`)
- trust in the FDA (`trust_fda`)

## Data Preparation

The data preparation process consists of the following steps:

1. Read the Wave 13 survey data.
2. Restrict the data to respondents who had not already received a COVID-19 vaccine.
3. Convert categorical predictors to factors in R.
4. Remove observations with missing values in the response variable or any predictor used in the regression models.
5. Use the resulting complete-case dataset for both regression models.

The original dataset contains 1,000 respondents. Among them, 757 respondents had not yet received a COVID-19 vaccine. After complete-case analysis, the final regression dataset contains 728 respondents.

No observations were manually deleted or imputed. The response variable is treated as an approximately quantitative five-point score, although it is ordinal and bounded.

## Statistical Analysis

The project compares two multiple linear regression models.

### Model 1

Model 1 includes respondents' demographic, socioeconomic, health-related, and political characteristics:

```text
vacc_plan_you ~ age + gend + race + hisp + inc +
  employment + hlth_status + party + ideol
```

### Model 2

Model 2 adds vaccine beliefs and institutional trust:

```text
vacc_plan_you ~ age + gend + race + hisp + inc +
  employment + hlth_status + party + ideol +
  vac_eff + vac_harm + trust_cdc + trust_fda
```

The two models are compared using:

- adjusted R^2
- RMSE
- AIC
- a nested-model F test

The nested-model F test evaluates whether the four additional variables in Model 2 provide significant additional information after accounting for the background characteristics.

Partial F tests are also used to examine whether the background variables are associated with vaccine intention as a whole. For categorical predictors, the partial F test evaluates the entire predictor rather than only one category compared with the reference category.

Diagnostic plots are used to assess:

- linearity
- constant variance
- residual normality
- leverage
- influential observations
- multicollinearity

## Main Findings

Model 2 provides a better fit than Model 1. Model 1 has an adjusted $R^2$ of 0.212, while Model 2 has an adjusted $R^2$ of 0.541. Model 2 also has a smaller RMSE and AIC. The nested-model F test gives:

```text
F(4, 693) = 125.943
p-value < 0.001
```

Therefore, Model 2 is used as the final model.

In Model 2:

- Perceived vaccine effectiveness has a positive association with vaccine intention.
- Perceived side-effect risk has a negative association with vaccine intention.
- Trust in the CDC has a positive association with vaccine intention.
- Trust in the FDA is not statistically significant after adjustment.

The partial F tests show that race, household income, employment status, and political party are associated with vaccine intention. Age, gender, Hispanic identity, health status, and political ideology do not provide sufficient evidence of an adjusted association in the final model.

Because this is an observational, cross-sectional analysis, the results demonstrate associations rather than causal relationships. The results should not be interpreted as evidence that changing vaccine beliefs or increasing institutional trust would directly cause a change in vaccine intention.

## Reproducing the Analysis

### Requirements

Install the following software and R packages:

- [R](https://cran.r-project.org/)
- [Quarto](https://quarto.org/)
- `tidyverse`
- `broom`
- `lmtest`
- `car`
- `knitr`

The packages can be installed in R with:

```r
install.packages(c(
  "tidyverse",
  "broom",
  "lmtest",
  "car",
  "knitr"
))
```

### Steps

1. Clone or download this repository.

2. Place the following file in the same directory as the Quarto report:

   - `US_Cov_Wv13_Surv_Data_Unwtd.csv`

3. Open a terminal in the repository directory and render the Quarto report:

```bash
quarto render paper-2.qmd
```

4. Quarto will generate the PDF report and execute the R code contained in the document.

## Software

The statistical analysis was conducted in R. The report was written and rendered using Quarto.

## Author

Elaine Li

## External Resources

The data were obtained from the Harvard Dataverse Longitudinal COVID-19 Survey.

ChatGPT was used to translate some parts of the report into English. ChatGPT was also used to improve the formatting of the R code and tables and to review the report and analysis for possible errors or areas that needed additional explanation.
## Acknowledgments

This project was completed as part of the Paper 2 regression project.
