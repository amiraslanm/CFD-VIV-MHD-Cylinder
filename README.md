# CFD-VIV-MHD-Cylinder

This repository summarizes my M.Sc. research on **vortex-induced vibration (VIV) suppression** and **convective heat transfer** around an elastically mounted circular cylinder under external magnetic-field effects.

The work involved transient CFD, two-degree-of-freedom fluid-structure interaction, dynamic mesh modelling, magnetohydrodynamic source-term implementation, mesh-independence studies, validation against published data, and post-processing of force, displacement, wake, and heat-transfer quantities.

## Research Background

The numerical study investigated how magnetic-field direction and intensity affect transverse and longitudinal VIV response, lift and drag coefficients, vortex-shedding patterns, Nusselt number distribution, wake structures, and thermal-field behaviour.

## Methods

- Solver: ANSYS Fluent
- Modelling: transient CFD, dynamic mesh, UDF-based source terms
- Physics: incompressible flow, thermal-fluid post-processing, low magnetic Reynolds number MHD approximation
- Validation: comparison against published VIV benchmark cases
- Post-processing: Tecplot, MATLAB, Python

## Publications

1. Mosaferi, A. A., Esmaeili, M., & Rabiee, A. H. (2022). *Effect of aligned magnetic field on the 2DOF VIV suppression and convective heat transfer characteristics of a circular cylinder.* International Communications in Heat and Mass Transfer, 130, 105807. https://doi.org/10.1016/j.icheatmasstransfer.2021.105807

2. Mosaferi, A. A., Esmaeili, M., & Rabiee, A. H. (2023). *VIV Control in the Flow over a Circular Cylinder Using an Axial Magnetic Field.* Journal of Applied and Computational Sciences in Mechanics, 35(1), 87–106. https://doi.org/10.22067/JACSM.2022.76843.1122

## Repository Structure

```text
CFD-VIV-MHD-Cylinder/
├── README.md
├── docs/
│   └── methodology_summary.md
├── figures/
│   └── placeholder.txt
├── data_sample/
│   └── sample_viv_coefficients.csv
└── src/
    └── placeholder.txt
```

## Note

The complete simulation files are not publicly shared because they include large case files and thesis-specific working data. This repository provides a structured research summary, representative data format, and planned post-processing examples.
