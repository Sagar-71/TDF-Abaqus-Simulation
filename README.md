# Conical Tractrix Die Forming — FE Simulation

Finite-element simulation of **conical tractrix die forming** of a 1 mm Aluminium killed steel sheet, performed in **Abaqus/Standard 2021** as part of the *Numerical Modelling of Manufacturing Processes* course at IIT Kharagpur. The objective is to estimate the **Limiting Draw Ratio (LDR)** for the geometry and size the hydraulic press capacity needed for the operation.

![PEEQ distribution at last converged increment](results/peeq_distribution.png)

*Figure: Equivalent plastic strain (PEEQ) on the deforming blank at step time 0.7142, showing strain localisation at the punch corner and the four-fold earing pattern characteristic of a planar-anisotropic sheet.*

---

## Problem statement

A circular blank is drawn into a conical tractrix die by an axisymmetric punch. The geometry and material follow the standard tractrix die-design problem:

| Parameter | Symbol | Value |
|---|---|---|
| Punch radius | R | 22.5 mm |
| Punch corner radius | R<sub>pc</sub> | 6 mm |
| Clearance (R<sub>1</sub> − R) | — | 2 mm |
| Die straight-section height | h | 20 mm |
| Conical-to-straight fillet radius | — | 5 mm |
| Die half-cone angle | α | 30° |
| Die corner radius | R<sub>dc</sub> | 10 mm |
| Sheet thickness | t | 1 mm |

The task is to sweep blank diameters above and below 90 mm in 5 mm steps and identify the largest diameter that draws successfully — the LDR — and report the hydraulic press tonnage required.

## Material model — Aluminium killed steel

| Property | Value |
|---|---|
| Young's modulus, E | 209 GPa |
| Poisson's ratio, ν | 0.3 |
| Hollomon strength coefficient, K | 572.4 MPa |
| Strain-hardening exponent, n | 0.237 |
| Lankford r<sub>0</sub> | 1.91 |
| Lankford r<sub>45</sub> | 1.48 |
| Lankford r<sub>90</sub> | 2.23 |

Plasticity is captured with **isotropic hardening** (Hollomon σ = K · ε<sup>n</sup> tabulated as 30 stress–plastic-strain pairs in the `*Plastic` block) and planar anisotropy is handled through Abaqus's `*Potential` keyword (Hill 1948), with potential ratios derived from the r-values above.

## Numerical setup

| Aspect | Choice |
|---|---|
| Solver | Abaqus/Standard, Static General |
| Geometry | Quarter-symmetry (XZ and YZ planes) |
| Element | C3D8R — 8-node linear brick, reduced integration |
| Geometric non-linearity | NLGEOM ON |
| Punch & die | Analytical rigid surfaces |
| Contact | Surface-to-surface, hard pressure-overclosure |
| Friction | Coulomb, μ = 0.2 |
| Punch stroke | 128 mm (prescribed displacement on punch ref point) |
| Increment control | Initial 0.001, max 1000 increments |

## Key result

**LDR ≈ 2.2** for the given geometry and material.

The LDR is read off as the largest blank diameter for which the analysis completes the full punch stroke without solver non-convergence (which here corresponds to localised necking and excessive thinning at the punch corner). Beyond this diameter, the simulation aborts mid-stroke — the signature visible in `results/22ME31051.sta` for the limiting case, which terminates at step time ≈ 0.714.

## Repository layout

```
TDF-Abaqus-Simulation/
├── README.md
├── .gitignore
├── model/
│   ├── Test.inp          # Abaqus input deck (text, fully reproducible)
│   └── Test.cae          # Abaqus/CAE model database
└── results/
    ├── Test.dat          # Solver data summary
    ├── Test.sta          # Increment-by-increment status log
    └── peeq_distribution.png  # PEEQ field at last converged increment
```


## How to reproduce

1. Install Abaqus 2021 or later (any compatible version with `*Potential` and Hollomon plasticity).
2. From the repository root:

   ```bash
   cd model
   abaqus job=Test input=Test.inp interactive
   ```

3. To sweep blank diameters, edit the `Blank` part radius in the `.cae` (or scale node coordinates in the `.inp`) and re-run for diameters of 80, 85, 90, 95, 100, 105 mm. The largest diameter that reaches step time = 1.0 defines the LDR.

## Author

**Sagar Chandan** — Mechanical Engineering, IIT Kharagpur
