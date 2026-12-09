
---
layout: project
title: Torque Wrench Design and Finite Element Analysis
description: Mechanical Design and Materials Selection
technologies:
  - MATLAB
  - Autodesk Fusion
  - ANSYS Mechanical
featured: true
image: /assets/images/torque-wrench-baseline-stress.png
imagealt: Finite element normal stress analysis of a torque wrench
---

## Project Overview

**MAE 3270 – Fall 2026 | Cornell University**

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
corresponding to the rated torque of 600 in-lbf.

#### Normal Stress

![Baseline normal stress]({{ "/assets/images/torque-wrench-baseline-stress.png" | relative_url }})

*Figure 1. Normal stress distribution of the baseline design.*

#### Total Deformation

![Baseline deformation]({{ "/assets/images/torque-wrench-baseline-deformation.png" | relative_url }})

*Figure 2. Total deformation of the baseline design.*

### 1.3 Results Comparison

| Parameter | Analytical | FEM | Relative Difference |
|---|---:|---:|---:|
| Maximum normal stress (ksi) | 35.56 | 130.77 | 267.74% |
| Deflection (in) | 0.421 | 0.46613 | 10.72% |

### 1.4 Discussion

**How do the FEM and hand-calculated maximum normal
stresses compare? If they differ significantly, why?**

The maximum normal stress obtained from the FEM analysis
was 130.77 ksi, compared to the analytical prediction of
35.56 ksi. This significant difference can likely be
attributed to localized stress concentrations near the
connection between the square drive and the wrench handle.
The analytical calculations assume simplified beam bending
and do not account for geometric discontinuities.
Mesh resolution and idealized boundary conditions may
also influence the maximum FEM stress.

**How do the FEM and hand-calculated displacements
compare? If they differ, why?**

The maximum FEM deformation was 0.46613 inches,
compared to the analytical prediction of 0.421 inches.
The relatively close agreement suggests that simplified
beam theory provides a reasonable approximation of the
overall deformation. The difference may be attributed
to additional compliance of the square drive, shear
deformation, and the three-dimensional geometry
represented in the FEM model.

## 2. Improved Design

### 2.1 Design Methodology

<!-- Explain MATLAB design iterations. -->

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
