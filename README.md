# CARS trial: sample size and blinded interim assessment simulations

**Simulation version:** 1.2 (4 December 2026)

## Overview

This repository contains the R code and outputs from a Monte Carlo simulation study undertaken to evaluate the robustness of the proposed sample size for the CARS trial under alternative recruitment and event-rate assumptions. The study builds on the ARTSURV sample size calculation and evaluates unadjusted Cox proportional hazards regression alongside the original log-rank test.

A blinded assessment at month 36 evaluates outcome maturity and the accuracy of projected final event accrual. No adaptation to recruitment, sample size or follow-up is implemented in this version.

All simulated participant-level data are synthetic; no individual patient records are required to run the code.

For transparency - This README file was produced with assistance from ChatGPT

## Simulation design (matching original ARTSURV specification parameters where possible)

| Parameter | Specification |
|---|---|
| Total sample size | 356 (178 per randomised group) |
| Recruitment duration | 45 months |
| Study duration | 57 months |
| Minimum administrative follow-up | 12 months |
| Blinded assessment | Month 36 |
| Target event count | 258 |
| Target power | 90% |
| Significance level | Two-sided 5% |
| Treatment hazard ratio (HR) | 0.667 under the alternative; 1 under the null |
| Baseline survival | Piecewise exponential |
| Control cumulative event probabilities | 40%, 60%, 65%, 70%, 90% at 6, 12, 18, 24 and 36 months |
| Loss to follow-up | Independent exponential censoring, 5% by 57 months of individual follow-up |
| Recruitment profiles | Original ARTSURV; revised ramp peaking at month 27 and declining to 95% of peak by month 45 |
| Event-rate scenarios | Reference; 25% reduction in underlying hazards; null treatment effect at reference hazards |
| Replicates | 10,000 per scenario; 60,000 in total |
| Random seed | 20261127 |

Recruitment is conditional on achieving the fixed sample size within 45 months. Entry months are sampled from normalised recruitment weights, with uniform entry within each month. No site-level recruitment or activation model is included.

Cause-specific hazards for cardiovascular events, major renal events, aneurysm-related reinterventions and death are derived from the relative increments in reported component cumulative incidences, calibrated to the conservative composite event probabilities. A common treatment HR is applied to all components. The components are provisionally interpreted as mutually exclusive first qualifying events.

## Statistical analysis

The final analysis at month 57 uses unadjusted Cox proportional hazards regression, with the Wald test as the main Cox-based power measure. The log-rank, Cox score and likelihood ratio tests are retained for comparison. Empirical power, type I error, log-HR bias, standard errors, confidence interval coverage and model failures are summarised. No adjustment for age, sex or recruiting hospital is undertaken in this simulation.

At month 36, pooled Kaplan–Meier estimates describe composite event probabilities and Aalen–Johansen estimates describe first-event component incidences. A blinded survival mixture model, retaining the assumed treatment HR and baseline hazard shape, estimates a common hazard multiplier. Final event projections use observed events, remaining follow-up among event-free participants and anticipated future recruits, conditional on reaching the planned sample size. Prediction bias, root mean squared error (RMSE) and event-shortfall flags are evaluated. Null scenarios are used for final-analysis type I error assessment, not interim projection evaluation.

## Principal results

Results from the completed 10,000-replicate runs per scenario:

| Recruitment | Event scenario | Cox Wald power | Log-rank power | Mean events M36 | Mean events M57 |
|---|---|---:|---:|---:|---:|
| ARTSURV | Reference | 90.04% | 90.14% | 117.3 | 256.9 |
| Revised | Reference | 90.16% | 90.26% | 122.0 | 258.5 |
| ARTSURV | Reduced | 85.85% | 86.00% | 97.3 | 225.2 |
| Revised | Reduced | 85.56% | 85.69% | 100.3 | 225.9 |

Cox Wald type I error was 4.65% and 4.94% for the ARTSURV and revised profiles, respectively. No Cox fit failures or disagreements between log-rank and Cox score rejection decisions were observed. Confidence interval coverage ranged from 94.77% to 95.35% across the six scenarios.

The results support N = 356 under reference assumptions. Under reduced hazards, power was approximately 86%. Approximate Cox-based sample sizes to restore 90% power were 408 and 410 for the original and revised recruitment profiles, respectively; these estimates have not been verified by simulations at those sample sizes.

### Blinded interim assessment

Approximately 120 primary composite endpoint events are expected at month 36 under reference assumptions and approximately 100 under reduced hazards.

| Recruitment | Event scenario | Mean projection error (events) | RMSE (events) |
|---|---|---:|---:|
| ARTSURV | Reference | -0.06 | 10.72 |
| Revised | Reference | -0.23 | 10.58 |
| ARTSURV | Reduced | -0.40 | 11.96 |
| Revised | Reduced | -0.24 | 11.56 |

Projection error is defined as projected minus actual final event count. Mean bias was negligible under the simulated assumptions, although individual projections were uncertain (central 95% of errors approximately within ±20–25 events). These findings support further evaluation of blinded adaptation strategies, rather than establish a validated adaptation rule.

## Repository files

| File | Description |
|---|---|
| `CARS_enhanced_simulation_cox.R` | Complete annotated simulation script |
| `CARS_recruitment.csv` | Expected monthly recruitment by profile |
| `CARS_final_summary.csv` | Final event accrual and log-rank rejection rates |
| `CARS_cox_summary.csv` | Cox regression performance and comparison of tests |
| `CARS_interim_summary.csv` | Interim recruitment, follow-up, event accrual and projection performance |
| `CARS_interim_components.csv` | Pooled first-event component incidence estimates |
| `CARS_threshold_summary.csv` | Event-shortfall flag rates, sensitivity and specificity |
| `CARS_sample_size_summary.csv` | Approximate log-rank-based sample sizes |
| `CARS_cox_sample_size_summary.csv` | Approximate Cox Wald-based sample sizes |
| `CARS_simulation_plots.pdf` | Recruitment, event incidence, power and prediction plots |
| `CARS_session_info.txt` | R and package versions used for the completed runs |
| `CARS_enhanced_simulation.rds` | Generated full simulation results object (optional repository upload) |

## Reproducing the simulations

The completed simulations used R 4.5.2 and `survival` 3.8-3 on Windows 11. The script requires R and the `survival` package.

Install the package if required:

```r
install.packages("survival")
```

From R or RStudio, set the working directory to the repository folder and run a quick check:

```r
Sys.setenv(CARS_NSIM = "100")
source("CARS_enhanced_simulation_cox.R")
```

For the full simulation:

```r
Sys.setenv(CARS_NSIM = "10000")
source("CARS_enhanced_simulation_cox.R")
```

Alternatively, from a terminal in the repository folder (with the default simulation count):

```bash
Rscript CARS_enhanced_simulation_cox.R
```

The script writes CSV summaries, the PDF plots, an RDS results object and session information to the current working directory. **Running the script overwrites existing outputs with the same names**, including during a quick check. Use a separate working directory or a copy of the repository for test runs. The full simulation may take appreciable time depending on hardware.

## Assumptions and limitations

- The first-event interpretation of component incidence data requires confirmation. Death as a first composite event is not equivalent to overall mortality.
- A common proportional treatment effect is assumed across components; differential effects and non-proportional hazards have not been evaluated.
- The hazard in months 24–36 is extrapolated beyond 36 months of individual follow-up.
- The reduced-hazard scenario changes hazard magnitude, not shape. Blinded projection robustness to changes in hazard shape or treatment effect remains to be investigated.
- Recruitment shortfalls and site activation variability are not modelled. Loss to follow-up is assumed independent.
- Sample size extrapolations use approximate information scaling and require direct simulation verification.
- Event-shortfall thresholds are exploratory. Sensitivity and specificity use actual final accrual below 258 events as the reference outcome, regardless of the projection threshold. No adaptation rule or adaptive-design type I error has been validated.
- The unadjusted Cox model is a planning model, not the full covariate-adjusted analysis proposed for the trial.

## Status and future work

This version documents the completed fixed-design simulation for N = 356. Subsequent work may investigate site-level recruitment, alternative hazard shapes and component-specific treatment effects, and prespecified blinded adaptation rules, including their operating characteristics.

