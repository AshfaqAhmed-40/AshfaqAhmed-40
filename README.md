# Ashfaq Ahmed, Ph.D.

I’m a **computational scientist** studying how oceans change, from coastal estuaries to polar seas. I combine satellite imagery, shipboard measurements and numerical simulations to reconstruct missing observations and test where ocean models go wrong.

I’m a postdoctoral researcher in the **Nakayama Lab at Dartmouth College’s Thayer School of Engineering**. I earned my Ph.D. in Fluid and Thermal Science at Brown University, with a minor in Machine Learning.

[Website](https://www.ahmedashfaq.com) · [Google Scholar](https://scholar.google.com/citations?user=iiSUYgsAAAAJ&hl=en) · [LinkedIn](https://www.linkedin.com/in/ashfaqahmed40/) · [ORCID](https://orcid.org/0009-0003-0561-0916)

## Featured projects

| Project | Research question and approach |
|---|---|
| [Antarctic ocean carbon · PyTorch](https://github.com/AshfaqAhmed-40/antarctic-ocean-carbon-pytorch) | **Can a small neural network improve dissolved inorganic carbon estimates at unseen stations?** In this preliminary side project, I compared a 241-parameter network with simpler corrections. On 19 held-out stations, the network reduced RMSE by 32% relative to ABS-Darwin. Linear regression did slightly better. |
| [ABS-Darwin · Model validation](https://github.com/AshfaqAhmed-40/abs-darwin-regional-model) | **How well does a 3-km ocean–ice–biogeochemistry model reproduce shipboard observations?** I assembled an observational catalogue and built a pipeline to match measurements to simulated water columns and depths in the Amundsen and Bellingshausen Seas. |
| [Arctic sea ice and ocean dynamics · ECCO](https://github.com/AshfaqAhmed-40/arctic-ecco-surface-kinematics) | **How does changing sea ice affect the energy that winds transfer to the ocean?** I analyzed 26 years of ECCO estimates and checked the results against satellites, reanalyses and moorings. [Preprint under review at JGR: Oceans](https://doi.org/10.22541/essoar.15006670/v1) |
| [Narragansett Bay warming · Landsat](https://github.com/AshfaqAhmed-40/narragansett-bay-landsat-sst) | **Where has the bay warmed fastest?** I combined 764 Landsat scenes with records from 13 buoys to map 39 years of sea surface temperature change. [Remote Sensing of Environment, 2025](https://doi.org/10.1016/j.rse.2025.114643) |

**Model credit** — The Nakayama Lab at Dartmouth College, led by Prof. Yoshihiro Nakayama, developed the ABS-Darwin regional model and simulations used in both Antarctic projects.

## What I work on

- **Scientific machine learning** — I use Gaussian process regression to combine simulations with more than a century of sparse ocean observations. I also explore neural networks for correcting model errors.
- **Polar ocean biogeochemistry** — I study how circulation, glacial melt and iron supply shape phytoplankton blooms and carbon cycling around Antarctica.
- **Satellite and geospatial analysis** — I calibrate satellite measurements against field records, fill gaps caused by clouds and separate seasonal variability from long-term trends.
- **High-performance computing** — I run coupled MITgcm simulations and tune domain decomposition and MPI workloads on supercomputers.

## Tools

| Area | Tools |
|---|---|
| Scientific computing and ML | Python, NumPy, SciPy, pandas, scikit-learn, PyTorch |
| Multidimensional Earth science data | Xarray, Dask, NetCDF, Zarr |
| Modeling and simulation | MITgcm-Darwin, Fortran, MATLAB, Julia |
| Parallel computing and development | MPI, Slurm, Linux, Git |
