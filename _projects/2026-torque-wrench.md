---
layout: project
title: Torque Wrench Design and Finite Element Analysis
description: Mechanical Design and Materials Selection
technologies:
  - MATLAB
  - ANSYS Mechanical
  - ANSYS Discovery
  - ANSYS Granta
featured: false   # change to true to always show this project on your home page
image: /assets/images/torque_wrench_portfolio_cover.png
imagealt: Finite element deformation analysis of a titanium torque wrench.
---

## Project Overview

MAE 3270 – Fall 2026 | Cornell University

The objective of this project was to design a non-ratcheting,
3/8-inch drive horizontally indicating torque wrench rated
for 600 in-lbf. The design seeks to maximize sensitivity
while satisfying strength, fracture, and fatigue constraints.

## Design Requirements

| Design Criterion | Requirement |
|---|---|
| Rated torque | 600 in-lbf |
| Load point deflection | At least 1 in |
| Strength safety factor | 2.0 |
| Fracture safety factor | 2.0 |
| Fatigue stress safety factor | 1.5 |
| Fatigue life | 100,000 cycles |
| Assumed crack depth | 0.04 in |

## 1. Baseline Design

### 1.1 Analytical Results

The baseline design consists of an M42 steel torque wrench
with the following dimensions and material properties. 

| Parameter | Value |
|---|---|
| Length | 16 in |
| Width | 0.45 in |
| Thickness | 0.50 in |
| Young's modulus | 32,000 ksi |
| Poisson's ratio | 0.29 |
| Tensile strength | 370 ksi |
| Fracture toughness | 15 ksi√in |
| Fatigue strength | 150 ksi |

### 1.2 Finite Element Analysis

The baseline design was imported into ANSYS Mechanical
and analyzed under a lateral force of 37.5 lbf,
corresponding to the rated torque of 600 in-lbf. The normal stress in the z-direction and the total deformation were evaluated.

#### Global Normal Stress

![Baseline global normal stress]({{ "/assets/images/torque-wrench-baseline-global-stress.png" | relative_url }})

*Figure 1. Global normal stress distribution of the baseline design.*

#### Normal Stress Along Handle Path

To evaluate the nominal bending stress independently
of localized stress concentrations, a path was defined
along the tensile outer surface of the wrench handle.

![Baseline normal stress]({{ "/assets/images/torque-wrench-baseline-stress.png" | relative_url }})

*Figure 2. Normal stress distribution of the baseline design.*

The maximum normal stress along the path was 33.914 ksi.
The stress gradually decreases toward the load application
point, consistent with the bending moment distribution
predicted by analytical beam theory.

#### Total Deformation

![Baseline deformation]({{ "/assets/images/torque-wrench-baseline-deformation.png" | relative_url }})

*Figure 3. Total deformation of the baseline design.*

The maximum deformation was 0.46613 inches and occurred
at the free end of the wrench handle.

### 1.3 Results Comparison

| Parameter | Analytical | FEM | Relative Difference |
|---|---:|---:|---:|
| Global maximum normal stress (ksi) | 35.56 | 130.77 | 267.74% |
| Nominal normal stress (ksi) | 35.56 | 33.914 | 4.63% |
| Load-point deflection (in) | 0.421 | 0.46613 | 10.72% |

*The analytical stress represents nominal bending stress
and does not account for localized stress concentrations.*

### 1.4 Discussion

**How do the FEM and hand-calculated maximum normal
stresses compare? If they differ significantly, why?**

The maximum normal stress obtained from the FEM analysis
was 130.77 ksi, compared to the analytical prediction of
35.56 ksi, corresponding to a relative difference of
267.74%. This significant discrepancy can primarily be
attributed to localized stress concentrations near the
connection between the square drive and the wrench handle.
The analytical calculations assume simplified beam bending
and do not account for geometric discontinuities.
Mesh resolution and idealized boundary conditions may
also influence the maximum FEM stress.

To further investigate this discrepancy, the normal
stress was evaluated along a path on the tensile surface
of the wrench handle, away from the localized stress
concentration region. The maximum normal stress along
this path was 33.914 ksi, corresponding to a relative
difference of only 4.63% from the analytical prediction.

The close agreement between the analytical and FEM
nominal stresses supports the validity of simplified
beam theory for predicting the bending stress in the
wrench handle. However, FEM provides additional insight
into localized stresses that cannot be captured by
the simplified analytical model.

**How do the FEM and hand-calculated displacements
compare? If they differ, why?**

The maximum FEM deformation was 0.46613 inches,
compared to the analytical prediction of 0.421 inches,
corresponding to a relative difference of 10.72%.

The relatively close agreement suggests that simplified
beam theory provides a reasonable approximation of the
overall deformation. The difference may be attributed
to additional compliance of the square drive, shear
deformation, and the three-dimensional geometry
represented in the FEM model.

Both the analytical and FEM results indicate that the
baseline design does not satisfy the minimum load-point
deflection requirement of 1 inch, demonstrating the
need for further design optimization.

## 2. Improved Design

### 2.1 Design Methodology

The objective of the improved design was to maximize
the sensitivity of the torque wrench while satisfying
the specified strength, fracture, and fatigue constraints.

The baseline design provided a reference for evaluating
potential improvements in material selection and
cross-sectional geometry. The analytical results
demonstrated that the baseline design did not satisfy
the minimum deflection requirement and had insufficient
resistance to crack propagation.

ANSYS Granta was used to identify and evaluate candidate
materials based on their mechanical, economic, and
environmental properties. Particular emphasis was placed
on Young's modulus, yield strength, fracture toughness,
fatigue strength, density, and material cost.
Recyclability, machinability, and corrosion resistance
were also considered during the material selection process.

The material properties were then incorporated into
MATLAB to evaluate different combinations of materials
and cross-sectional dimensions. For each design
iteration, the following parameters were evaluated:

- Load-point deflection
- Maximum nominal bending stress
- Strength safety factor
- Fracture safety factor
- Fatigue stress safety factor
- Estimated material weight and cost

The design process focused on reducing bending stiffness
to increase sensitivity while maintaining sufficient
resistance to yielding, crack propagation, and fatigue
failure.

Based on these evaluations, Ti-12Mo-6Zr-2Fe was selected
as the material for the improved design, with a
rectangular handle cross section of 0.40 by 0.50 inches
and an effective load-arm length of 16 inches.

The baseline geometry was subsequently modified in
ANSYS Discovery to incorporate the selected dimensions.
The improved design was then evaluated using ANSYS
Mechanical to assess the analytical predictions and
investigate the effects of three-dimensional geometry
and localized stress concentrations.

### 2.2 CAD Model

<!-- Insert dimensioned CAD images. -->

### 2.3 Material Selection

<!-- Describe material and mechanical properties. -->

### 2.4 FEM Loads and Boundary Conditions

<!-- Insert boundary condition diagram. -->

### 2.5 FEM Results

<!-- Insert stress and deformation contour plots. -->

### 2.6 Design Verification

| Criterion | Required | Achieved |
|---|---:|---:|
| Deflection (in) | ≥ 1.0 | TBD |
| Strength safety factor | ≥ 2.0 | TBD |
| Fracture safety factor | ≥ 2.0 | TBD |
| Fatigue stress safety factor | ≥ 1.5 | TBD |

### 2.7 Economic and Environmental Considerations

<!-- Discuss weight, cost, recyclability,
machinability, and corrosion resistance. -->

## 3. Reflection

### 3.1 Additional Design Considerations

<!-- Answer reflection question 1. -->

### 3.2 Additional Knowledge and Skills

<!-- Answer reflection question 2. -->

### 3.3 Acquiring Engineering Knowledge

<!-- Answer reflection question 3. -->

### 3.4 Lifelong Learning

<!-- Answer reflection question 4. -->

