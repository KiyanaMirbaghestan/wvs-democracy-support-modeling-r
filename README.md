# Determinants of Public Support for Democracy: World Values Survey Wave 7 (R)

An empirical statistical and machine learning study in **R** analyzing **97,220 respondents** across 60+ countries from the **World Values Survey (WVS Wave 7)** to identify macroeconomic, institutional, and demographic drivers of public desire for democracy (`Q250`, rated on a 1–10 scale).

## Methodology & Analytical Pipeline

1. **Data Preprocessing & Hybrid Missing-Value Imputation:**
   - Recoded survey non-response flags (`-1` to `-9999`) to `NA`, standardized ISO-3 country identifiers (`countrycode`), binary-encoded demographic indicators, and rescaled macroeconomic covariates (`GDPpercap1` in thousands, `popWB2019` in millions).
   - Implemented a tiered missing-data strategy: listwise filtering for low-missingness covariates (<8%), median/mode imputation for moderate missingness (8–20%), and **k-Nearest Neighbors (`VIM::kNN`, $k=5$)** imputation for high-missingness variables (`Q240`) and core predictors (`Q250`, `freestfh`, `GDPpercap1`, `urbanpop`).

2. **Econometric Modeling, Model Selection & Diagnostics:**
   - Performed **Forward, Backward, and Stepwise AIC** variable selection (`MASS::stepAIC`) comparing under-specified, interaction (`GDPpercap1 * urbanpop`), and polynomial (`I(GDPpercap1^2)`) specifications.
   - Conducted **Cook's Distance** influential-point filtering ($D_i > 4\bar{D}$), **Ramsey RESET** functional-form misspecification testing (`lmtest::resettest`), and formatted regression tables via `stargazer`.

3. **Ordinal Logistic Regression & Non-Linear Tree Modeling:**
   - Fitted a Proportional Odds **Ordinal Logistic Regression** (`MASS::polr`) accounting for the 10-point ordinal structure of `Q250`.
   - Trained **CART Decision Trees (`rpart`)** to capture non-linear thresholds, identifying political freedom (`freestfh`, 67% relative importance) and GDP per capita (`GDPpercap1`, 27% relative importance) as the primary drivers of democratic support.

## Tech Stack
- **Language:** R (R Markdown)
- **Libraries:** `dplyr`, `VIM`, `MASS`, `car`, `lmtest`, `stargazer`, `rpart`, `rpart.plot`, `ggplot2`, `countrycode`

## Files
- `wvs7_democracy_attitudes_modeling.Rmd`: End-to-end R analysis including hybrid kNN imputation, stepwise OLS regressions, Cook's distance diagnostics, ordinal logit modeling, and CART visualizations.
