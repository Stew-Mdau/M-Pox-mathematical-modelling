# Mpox Mathematical Modeling

[![Python](https://img.shields.io/badge/Python-3.13-blue)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-App-FF4B4B)](https://streamlit.io/)

An interactive mathematical modeling project for exploring the transmission dynamics of mpox in Equateur Province, Democratic Republic of the Congo.

The project compares a **SEIR** model with no vaccination against an expanded **SEIRV** model that includes vaccine protection. It provides both a Jupyter Notebook for mathematical analysis and a Streamlit application for interactive simulations.

## Features

- SEIR compartmental model without vaccination
- SEIRV compartmental model with vaccination
- Adjustable epidemiological parameters
- One-year simulations with 366 daily time points
- Comparison of susceptible, exposed, infectious, recovered, and vaccinated populations
- Peak exposed and infectious values for each scenario
- Educational pages covering mpox, model assumptions, prevention, treatment, and limitations

## The models

### SEIR model

The population is divided into:

- **S**: Susceptible
- **E**: Exposed, infected but not yet infectious
- **I**: Infectious
- **R**: Recovered

```text
dS/dt = π - βSI - μS
dE/dt = βSI - (α + μ)E
dI/dt = αE - (γ + δ + μ)I
dR/dt = γI - μR
```

### SEIRV model

The vaccinated compartment **V** is added. Vaccination moves individuals from S to V, while a vaccine efficacy parameter reduces transmission among vaccinated people.

```text
dS/dt = π - (βI + μ + v)S
dE/dt = βSI + (1 - e)βVI - (α + μ)E
dI/dt = αE - (γ + δ + μ)I
dR/dt = γI - μR
dV/dt = vS - (1 - e)βVI - μV
```

Where:

- `π` — daily recruitment/birth rate
- `μ` — natural daily death rate
- `β` — transmission rate, derived from the basic reproduction number
- `α` — rate of progression from exposed to infectious
- `γ` — recovery rate
- `δ` — disease-induced death rate
- `v` — vaccination rate
- `e` — vaccine efficacy

## Streamlit application

The main application is [`pox_final.py`](pox_final.py). It includes:

1. **Introduction** — Background, epidemiological context, and outbreak figures
2. **Mpox Model Description** — Compartment diagrams and model equations
3. **Simulation** — Interactive parameter controls and plots
4. **Conclusion** — Model limitations, prevention, treatment, and vaccination context

In the simulation page, the application uses this initial population distribution:

- 95% susceptible
- 3% exposed
- 2% infectious
- 0% recovered
- 0% vaccinated in the vaccination scenario initially

## Requirements

- Python 3.9 or later
- Streamlit
- NumPy
- SciPy
- Matplotlib
- Pillow

## Installation

Clone the repository:

```bash
git clone https://github.com/Stew-Mdau/M-Pox-mathematical-modelling.git
cd M-Pox-mathematical-modelling
```

Create and activate a virtual environment:

```bash
python -m venv .venv
```

**Linux/macOS:**

```bash
source .venv/bin/activate
```

**Windows:**

```bash
.venv\Scripts\activate
```

Install the required packages:

```bash
pip install streamlit numpy scipy matplotlib pillow
```

## Running the app

Run the Streamlit application from the repository root:

```bash
streamlit run pox_final.py
```

Streamlit will print a local URL, normally `http://localhost:8501`, that you can open in a browser.

## Jupyter Notebook

The [`PRoject_final_notebook.ipynb`](PRoject_final_notebook.ipynb) notebook contains an alternative Python implementation and plotting examples for the same compartmental framework.

Install Jupyter if it is not already available:

```bash
pip install notebook
jupyter notebook PRoject_final_notebook.ipynb
```

## Repository structure

```text
.
├── pox_final.py                     Streamlit application and ODE models
├── PRoject_final_notebook.ipynb     Modeling notebook and analysis
├── Images/                          Figures, maps, outbreak charts, and diagrams
└── .gitignore                       Python and Jupyter exclusions
```

## Adjustable parameters

The Streamlit sidebar allows the following values to be changed:

| Parameter | Default | Range |
|---|---:|---:|
| Basic reproduction number, R0 | 2.4 | 1.0–5.0 |
| Infectious period | 14 days | 1–30 days |
| Incubation period | 8 days | 1–20 days |
| Disease-induced death rate | 0.064 | 0.0–0.2 |
| Birth rate | 42 per 1000/year | 0–100 |
| Natural death rate | 9 per 1000/year | 0–50 |
| Vaccination rate | 0.005 | 0.0–0.9 |
| Vaccine efficacy | 0.85 | 0.0–1.0 |

## Model limitations

This project is a simplified educational model. Its main limitations include:

- The population is assumed to be homogeneous.
- Transmission and recovery rates are assumed to remain constant.
- It does not model quarantine, behavior change, or real-time public-health interventions.
- It does not represent spatial differences or movement between regions.
- Parameters are not fitted to a separate, fully validated epidemiological dataset in the application.
- The model focuses on Equateur Province and should not be interpreted as a complete national forecast.

A stochastic or agent-based model could incorporate individual variation, geographic structure, and changing interventions more realistically.

## License

No license is currently specified for this repository. Add a license before the project is reused in commercial or research work.

## Author

**Aloysius Mwalongo**
