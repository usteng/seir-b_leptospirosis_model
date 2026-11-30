# Climate-forced SEIRS–B model of leptospirosis in the Philippines

[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/notebook-Jupyter-orange.svg)](notebook/leptospirosis_SEIRS_B_PLOSONE.ipynb)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Manuscript](https://img.shields.io/badge/manuscript-PLOS%20ONE%20submission-lightgrey.svg)](#citation)

This repository contains the code, aggregated data and results for the manuscript

> **Climate-forced leptospirosis transmission in the Philippines: An SEIRS–B model calibrated to national surveillance data**
> Justin D. Macam (2026). Manuscript prepared for submission to *PLOS ONE*.

A single Jupyter notebook reproduces **every number, table and figure** in the paper, from the raw surveillance counts to the sensitivity analysis.

---

## Contents

- [Overview](#overview)
- [Key findings](#key-findings)
- [The model](#the-model)
- [Repository structure](#repository-structure)
- [Data](#data)
- [Quick start](#quick-start)
- [Reproducing the paper](#reproducing-the-paper)
- [Methods at a glance](#methods-at-a-glance)
- [Limitations](#limitations)
- [Citation](#citation)
- [License](#license)
- [Acknowledgments](#acknowledgments)

---

## Overview

Leptospirosis is endemic in the Philippines. Cases rise every wet season and surge after typhoon-driven floods, but the national response remains largely reactive (post-flood prophylaxis, Code White alerts, clinical care). This project asks a forward-looking question: **how much does climate-driven transmission need to be reduced for cases to decline, and which measures can get there?**

The model couples a human **SEIRS** structure (susceptible, exposed, infectious, recovered, susceptible again) to an environmental pool of pathogenic *Leptospira* (**B**). Rainfall drives a lagged **flood index** that amplifies both reservoir shedding into the environment and human exposure, while **temperature** modulates how long the bacteria survive. The model is calibrated to national Department of Health (DOH) surveillance data for 2022–2025 and validated on January–August 2026.

<p align="center">
  <img src="notebook/figures/Fig1_model_diagram.png" width="780" alt="Structure of the climate-forced SEIRS–B model">
</p>
<p align="center"><em>Model structure. Solid arrows are population flows; dashed arrows are forcing or influence terms.</em></p>

## Key findings

| Question | Result |
|---|---|
| Which climate pathway explains the national seasonal pattern? | **Flooding.** Flood forcing lowers the AIC by 56.5 against a model without climate forcing; temperature alone lowers it by only 6.5. |
| How well does the model fit? | Calibration (2022–2025): R² = 0.69, r = 0.83, 46 of 48 months inside the 95% prediction interval. Validation (Jan–Aug 2026): r = 0.86, R² = 0.48. |
| Can the environment sustain *Leptospira* on its own? | **No.** The basic reproduction number of the pathogen pool is R₀ = 0.35 (highest value across all refitted parameter sets: 0.70), so infection persists only through continuous reservoir shedding. |
| How fast do interventions act? | Exposure reduction: new level within 22–47 days. Shedding reduction: 62–129 days. Removing shedding entirely: below one reported case per day after 107 days, and the only route to the disease-free state. |
| What does it take to halve annual cases? | A 50% cut in exposure, a 64% cut in shedding, **or a 35% cut in both** (the effects multiply). |
| What do climate scenarios imply? | +20% wet-season rainfall raises annual cases by 12.4% (robust: +7.1% to +13.3% across refitted samples). The effect of +2 °C warming ranges from −17.7% to +33.6%; its direction depends on the unmeasured thermal optimum of *Leptospira*. |

<p align="center">
  <img src="notebook/figures/Fig3_fit_validation.png" width="640" alt="Model fit and validation">
</p>
<p align="center"><em>Monthly reported cases with the fitted mean and 95% prediction interval; the shaded area is the out-of-sample validation period.</em></p>

## The model

**Human compartments (SEIRS with vital dynamics)**

$$\frac{dS}{dt} = \Lambda - \lambda(t)S - \mu S + \omega R, \qquad \frac{dE}{dt} = \lambda(t)S - (\sigma+\mu)E$$

$$\frac{dI}{dt} = \sigma E - (\gamma+\mu+\delta)I, \qquad \frac{dR}{dt} = \gamma I - (\omega+\mu)R$$

**Environmental pathogen pool and flood index**

$$\frac{dB}{dt} = r_B\,\psi_T(t)\,B\left(1-\frac{B}{\kappa_B}\right) + \pi(t) - \mu_B(t)B, \qquad \frac{dF}{dt} = \alpha\left(\frac{P(t)}{P_{ref}} - F\right)$$

**Climate-dependent terms**

$$\lambda(t) = \beta\,(1+a_F F)\frac{B}{K+B}, \qquad \pi(t) = \pi_0(1+\eta F)$$

$$\psi_T(t) = \exp\left[-\left(\frac{T(t)-T_{opt}}{T_w}\right)^2\right], \qquad \mu_B(t) = \mu_{B0}\left[1+\vartheta\left(1-\psi_T(t)\right)\right]$$

**Observation model.** Reported monthly cases follow a negative binomial distribution around model incidence, with a smooth reporting trend:

$$y_m \sim \mathrm{NB}\big(\rho(t_m)\,c_m,\ k\big), \qquad \rho(t) = e^{\theta(t-2024)}, \qquad c_m = \int_{t_m}^{t_{m+1}} \sigma E(t)\,dt$$

Four parameters are estimated from the data:

| Parameter | Meaning | Estimate (95% CI) |
|---|---|---|
| β | Maximum environment-to-human transmission rate (at the 2024 reporting level) | 2.86 × 10⁻⁷ day⁻¹ (2.30–3.38 × 10⁻⁷) |
| a<sub>F</sub> | Flood amplification of exposure | 0.78 (0.45–1.30) |
| θ | Annual trend in reported incidence (+32.1% per year) | 0.278 (0.187–0.368) |
| k | Negative binomial dispersion | 8.38 (6.17–14.70) |

All other parameters, with sources and the ranges tested, are listed in Table 2 of the manuscript and in [`notebook/outputs/table_parameters.csv`](notebook/outputs/table_parameters.csv).

## Repository structure

```
.
├── README.md
├── LICENSE
├── CITATION.cff
├── requirements.txt
├── data/
│   └── lepto_monthly_by_region.csv     # monthly cases and deaths by region, 2020-01 to 2026-09
├── notebook/
│   ├── leptospirosis_SEIRS_B_PLOSONE.ipynb   # the complete, executed analysis
│   ├── figures/                        # all figures (PNG); TIFF copies are written when you run it
│   └── outputs/
│       ├── results.json                # every number quoted in the paper
│       ├── national_monthly_cases.csv  # national series used for calibration (S1 Dataset)
│       ├── annual_summary.csv          # cases, deaths, CFR and case mix by year (S1 Table)
│       ├── fitted_series.csv           # observed vs fitted cases with prediction intervals
│       ├── table_*.csv                 # Tables 2–7 of the paper and the PRCC values
│       ├── pagasa_science_garden_normals.csv
│       ├── bootstrap_500.npy           # cached bootstrap estimates
│       └── sensitivity_LHS500.json     # cached refitted one-at-a-time and LHS results
└── paper_codes/                        # earlier scripts used for draft v1.0 (superseded by the notebook)
```

## Data

| Data | Source | Included here? |
|---|---|---|
| Leptospirosis cases and deaths (suspect, probable, confirmed), Jan 2020 – Sep 2026 | DOH Epidemic-prone Disease Case Surveillance (EDCS), data request no. 200956481448 | **Aggregated only:** monthly counts by region in `data/lepto_monthly_by_region.csv`. The line list is not redistributed; request it from the DOH Epidemiology Bureau. |
| Human population (112,729,484) | 2024 Census of Population (Proclamation No. 973, s. 2025) | Hard-coded in the notebook |
| Rainfall and mean temperature, 1991–2020 normals | PAGASA Science Garden station, Quezon City | Hard-coded in the notebook; exported to `outputs/pagasa_science_garden_normals.csv` |

**`data/lepto_monthly_by_region.csv` columns:** `month` (YYYY-MM, month of symptom onset), `region_code`, `region`, `population_2020`, `cases_suspect`, `cases_probable`, `cases_confirmed`, `cases_total`, `deaths_total` (18 regions × 81 months).

Notes on the data:

- Suspect cases make up 84.8% of all records, so the series measures clinically notified disease, not laboratory-confirmed infection.
- 2020–2021 (COVID-19 period) are excluded from calibration, and September 2026 is excluded because the extract ends on September 12.
- If the DOH line list (`.xlsx`) is placed in `data/`, the notebook uses it and also computes the onset-to-consultation delay (median 8 days). With only the CSV, every result is identical except that this delay summary and panel B of S2 Fig are skipped.

## Quick start

```bash
git clone https://github.com/usteng/leptospirosis-model-source-codes.git
cd leptospirosis-model-source-codes
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebook/leptospirosis_SEIRS_B_PLOSONE.ipynb
```

Then choose **Kernel → Restart & Run All**. The notebook finds `data/` automatically.

| Setting (first code cell) | Default | What it does |
|---|---|---|
| `USE_CACHE` | `True` | Reloads the cached bootstrap and sensitivity results from `outputs/`, so a full run takes about 1 minute. |
| `N_BOOT` | `500` | Parametric bootstrap replicates. |
| `N_LHS` | `500` | Latin hypercube samples, each refitted to the data. |
| `N_JOBS` | `-1` | Parallel workers for the refits (needs `joblib`; `1` = serial). |

To recompute everything from scratch, set `USE_CACHE = False` (about 15–30 minutes on a 4-core laptop). For a quick check, use `N_BOOT = 100` and `N_LHS = 60`.

Tested with Python 3.13, NumPy 2.5, SciPy 1.18, pandas 3.0 and Matplotlib 3.11; any Python ≥ 3.10 with the versions in `requirements.txt` should work.

## Reproducing the paper

| Paper item | Notebook section | Output |
|---|---|---|
| Fig 1 (model diagram) | 4 | `figures/Fig1_model_diagram.png` |
| Fig 2, S1 Table (surveillance data and climate forcing) | 2–3 | `figures/Fig2_data_climate.png`, `outputs/annual_summary.csv` |
| Table 2 (parameters) | 4.1, 5.3 | `outputs/table_parameters.csv` |
| Table 3 (model selection) | 5.2 | `outputs/table_model_comparison.csv` |
| Fig 3, Table 4 (fit and validation) | 6 | `figures/Fig3_fit_validation.png`, `outputs/table_goodness_of_fit.csv` |
| S1 Fig, S2 Fig (identifiability, residuals, reporting delay) | 5.4, 6 | `figures/S1_Fig_identifiability.png`, `figures/S2_Fig_residuals_delay.png` |
| Fig 4 (seasonal dynamics), R₀ and convergence | 7–8 | `figures/Fig4_seasonal_dynamics.png`, `outputs/results.json` |
| Fig 5, Table 5 (scenarios and convergence) | 9, 9.1 | `figures/Fig5_scenarios.png`, `outputs/table_scenarios.csv` |
| Fig 6, Table 6 (required reductions) | 9.2 | `figures/Fig6_required_reduction.png`, `outputs/table_required_reductions.csv` |
| Fig 7, Table 7 (sensitivity) | 10 | `figures/Fig7_prcc.png`, `outputs/table_oat_refitted.csv`, `outputs/table_prcc.csv` |

## Methods at a glance

- **Numerical solution.** Because humans are dead-end hosts, the environment (B, F) is solved once with LSODA after a six-year spin-up, and then drives S, E, I, R with a daily fourth-order Runge–Kutta step.
- **Calibration.** Maximum likelihood with a negative binomial observation model (Nelder–Mead from four starting points). A Poisson model is rejected (Pearson dispersion 93.6 vs 1.19).
- **Uncertainty.** Parametric bootstrap (500 replicates) for confidence and prediction intervals, plus a profile likelihood to check that a<sub>F</sub> is identifiable.
- **Model selection.** AIC comparison of four climate-forcing structures, plus a T<sub>opt</sub> profile and a nonlinear rainfall–flood test.
- **Validation.** Out-of-sample prediction of January–August 2026 with the 2022–2025 estimates.
- **Threshold.** Periodic basic reproduction number of the pathogen pool (Wang–Zhao), checked against the Floquet multiplier.
- **Scenarios.** Exposure, shedding and flood-related reductions, climate scenarios based on PAGASA projections, convergence times, and the reductions needed to reach a target.
- **Sensitivity.** One-at-a-time variants and 500 Latin hypercube samples with partial rank correlation coefficients (PRCC). **Every variant is refitted to the data**, so each one stays consistent with the surveillance series.

## Limitations

- The climate forcing uses 30-year normals from a single Metro Manila station, so the model reproduces the average season but not specific typhoons. This is why the August 2026 surge is underpredicted.
- The model is national and assumes homogeneous mixing.
- β is confounded with the reporting fraction, so the model describes reported rather than true incidence.
- Reservoir shedding is an input, not a dynamic rodent population.
- Several environmental parameters are assumed; the data identify only their combined flood effect.

**Next steps:** daily PAGASA (or gridded satellite) rainfall forcing, a regional metapopulation version, and environmental and rodent sampling to constrain π₀, η and T<sub>opt</sub>.

## Citation

If you use this code or data, please cite the manuscript (citation details will be updated after publication):

```bibtex
@unpublished{macam2026leptospirosis,
  author = {Macam, Justin D.},
  title  = {Climate-forced leptospirosis transmission in the {Philippines}: An {SEIRS--B} model calibrated to national surveillance data},
  note   = {Manuscript prepared for submission to PLOS ONE},
  year   = {2026},
  url    = {https://github.com/usteng/leptospirosis-model-source-codes}
}
```

GitHub also shows a **"Cite this repository"** button generated from [`CITATION.cff`](CITATION.cff).

## License

The code in this repository is released under the [MIT License](LICENSE). The surveillance counts in `data/` were provided by the Department of Health (Philippines) through an official data request and are shared in aggregated form for reproducibility; please cite the DOH EDCS as the original source.

## Acknowledgments

Surveillance data were provided by the Epidemiology Bureau of the Department of Health, Philippines (data request no. 200956481448). Climate normals are from the Philippine Atmospheric, Geophysical and Astronomical Services Administration (PAGASA). This work was developed for AMAT 280 (Biomathematics), University of the Philippines.

**Contact:** Justin D. Macam · [email] · open an [issue](https://github.com/usteng/leptospirosis-model-source-codes/issues) for questions about the code.
