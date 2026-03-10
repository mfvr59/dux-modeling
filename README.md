# Stanford iGEM 2024 - Modeling

Computational modeling of DUX4-DBD competitive inhibition as a therapeutic strategy for Facioscapulohumeral Muscular Dystrophy (FSHD).

---

## Overview

This repository contains the computational models developed by the Stanford iGEM 2024 team to characterize the competitive dynamics between DUX4-FL (full-length) and DUX4-DBD (DNA-binding domain) across single-cell, spatial, and population-level scales. Together, these models help determine the optimal DBD concentration needed to suppress DUX4-FL-driven transcription — a key step toward designing an effective FSHD therapeutic.

---

## Models

### 1. Transcription Factor Binding Model
Biophysical competition model for DUX4-FL vs. DUX4-DBD binding at one or more DNA binding sites. Uses the competitive binding equation from Zhang et al. (2021) with a shared dissociation constant (K_D = 1.4 μM). Sweeps DBD concentrations across three FL regimes (high/mid/low relative to K_D) to identify the concentration achieving 99.9% FL inhibition. Validated against HEK cell reporter assay data.

### 2. Myotube Diffusion Model
Numerical simulation of DBD protein diffusion along a muscle fiber using Biopython and Matplotlib. Estimates the DBD diffusion coefficient via linear interpolation against known fluorescent proteins (mCherry, tdTomato, DsRed) by molecular weight. Outputs time-resolved and steady-state concentration profiles across the fiber length.

### 3. ODE Model
Compartment model (S → E → I → R → D) describing single myocyte state transitions driven by DUX4 expression dynamics over 48 hours. Incorporates stochastic gene expression (transcriptional bursting, mRNA/protein degradation) and a Poisson-Beta distribution to estimate DUX4 isoform expression. DBD-to-FL ratio dynamically modulates the infection rate as a proxy for disease progression.

### 4. Markov Model
Discrete-state stochastic model of cell transitions (Susceptible → Exposed → Infected → Resigned → Dead) that captures the probabilistic nature of DUX4-FL expression and DBD-mediated suppression. Predicts the likelihood of successful FL inhibition under varying DBD concentrations and across heterogeneous cell populations, enabling patient-specific therapeutic targeting.

---

## Dependencies

- Python 3.x
- Biopython
- NumPy
- SciPy
- Matplotlib

---

## References

- Zhang et al. (2021). *Genome Research.* https://doi.org/10.1101/gr.275145.120
- Dong et al. (2018). *Leukemia.* https://doi.org/10.1038/s41375-018-0093-1
- Cowley et al. (2023). *eLife.* https://doi.org/10.7554/elife.88345
- Cowley et al. (2024). *bioRxiv.* https://doi.org/10.1101/2024.08.14.607973
- Zhang et al. (2016). *Skeletal Muscle.* https://doi.org/10.1186/s13395-016-0080-z

---

*Stanford iGEM 2024 · Licensed under Creative Commons Attribution 4.0*
