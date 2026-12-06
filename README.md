# Hi, I'm Hsiang-Wen Cheng (鄭翔文)

**GNSS Algorithm & Scientific Software Engineer** at Taiwan Space Agency (TASA) | **Ph.D. Student** in Atmospheric Sciences at National Central University (NCU).

I focus on nonlinear state estimation (**EKF / EnKF / LETKF**), GNSS Radio Occultation (**GNSS-RO**) signal processing, deep learning for physical remote sensing, and high-performance computing (**C / C++ / Python / Fortran / MPI**).

### Featured Projects & Research
* **[satellite-od.com](https://satellite-od.com)** — Cloud-native satellite Precise Orbit Determination (POD) and TLE optimization platform built with Python, Orekit (Batch Least Squares & EKF), and Docker.
* **RO-DuctNet (Ph.D. Research)** — Multi-task 2D CNN predicting atmospheric ducting probability and height directly from raw 10,240 × 64 L1b GNSS-RO spectrograms (`F1 = 0.847`, `AUROC = 0.986`, global inference across 1.03M+ FORMOSAT-7/COSMIC-2 profiles). Presented at **OPAC-IROWG 2026 (Oral)** and **AOGS 2026**.
* **C-Based Nonlinear EKF for SGP4 Orbit Estimation** — Iterative finite-difference EKF in C assimilating FORMOSAT-7/COSMIC-2 positioning data for automated TLE generation under severe solar storms.
* **WRF Ensemble Parallel I/O** — Refactored 42-member WRF radar data assimilation NetCDF reads using Fortran/MPI Parallel I/O (~40x I/O latency reduction).

### Open-Source Numerical Debugging Contributions
* [`sasamil/Quartic#5`](https://github.com/sasamil/Quartic/issues/5) — Diagnosed and reported numerical divergence edge case in C++ 4th-order algebraic equation solver.
* [`whulizhen/PPM_atm_shadow_function#1`](https://github.com/whulizhen/PPM_atm_shadow_function/issues/1) — Identified and reported numerical instability in satellite eclipse shadow model.

### Selected Publications
* **First Author** — *SOLA* (2020): WRF-based radar data assimilation sensitivity for severe rainfall prediction.
* **Co-author** — *Weather and Forecasting* (2024), *Springer* (2022), *Monthly Weather Review* (2020).

---
📫 **Connect:** [LinkedIn](https://www.linkedin.com/in/hsiang-wen-cheng-54211919b/) · [satellite-od.com](https://satellite-od.com)
