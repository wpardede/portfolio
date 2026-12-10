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

MATLAB was used to evaluate material and
cross-sectional dimensions to maximize load-point
deflection while minimizing material cost and satisfying
the required strength, fracture, and fatigue constraints.

Based on the results of this optimization, the baseline
geometry was modified in ANSYS Discovery to incorporate
the optimized cross-sectional dimensions while
maintaining the required 3/8-inch square drive
and effective load-arm length.

| Geometric Parameter | Baseline | Improved Design |
|---|---:|---:|
| Effective load-arm length (in) | 16 | 16 |
| Overall length (in) | 18 | 18 |
| Width (in) | 0.45 | 0.40 |
| Thickness (in) | 0.50 | 0.50 |
| Cross-sectional area (in²) | 0.225 | 0.200 |
| Square drive (in) | 3/8 | 3/8 |

![Improved torque wrench CAD model]({{ "/assets/images/cad_dimensions.jpg" | relative_url }})

*Figure 4. CAD model of the improved torque wrench
with key geometric dimensions.*

### 2.3 Material Selection


### 2.3 Material Selection

Ti-12Mo-6Zr-2Fe, a beta titanium alloy, was selected
for the improved torque wrench design due to its
combination of relatively low Young's modulus,
high strength, fracture toughness, and corrosion
resistance.

| Material Property | M42 Steel | Ti-12Mo-6Zr-2Fe |
|---|---:|---:|
| Young's modulus (ksi) | 32,000 | 10,939 |
| Poisson's ratio | 0.29 | 0.3294 |
| Strength used in design (ksi) | 370 | 130 |
| Fracture toughness (ksi√in) | 15 | 80.1 |
| Fatigue strength (ksi) | 150 | 69.2 |

The titanium alloy offers a substantially lower
Young's modulus than the baseline steel, allowing
greater elastic deformation under the same applied
torque. Additionally, its higher fracture toughness
improves resistance to crack propagation.

Although the selected titanium alloy has a lower
strength and fatigue strength than M42 steel, the
optimized geometry was analytically evaluated to
satisfy the required nominal safety factors.

The combination of material selection and geometric
optimization enables increased sensitivity while
reducing the estimated weight of the wrench.

### 2.4 FEM Loads and Boundary Conditions

The loading and boundary conditions were maintained
from the baseline model to ensure a consistent
comparison between the two designs.

| Model Parameter | Specification |
|---|---|
| Analysis type | Static Structural |
| Meshing method | MultiZone |
| Boundary condition | Fixed support on upper 0.4 in of square drive |
| Applied force | 37.5 lbf |
| Effective moment arm | 16 in |
| Rated torque | 600 in-lbf |

The fixed support represents the engagement of the
square drive with a stationary fastener. A transverse
force of 37.5 lbf was applied at the designated load
point to generate the rated torque of 600 in-lbf.

![Improved torque wrench loading and boundary conditions]({{ "/assets/images/FEM_Loads_BCs.png" | relative_url }})

*Figure 5. Applied loading and boundary conditions
for the improved torque wrench finite element model.*

The model was used to evaluate the normal stress
distribution and load-point deflection under the
rated torque. The results were subsequently compared
with the analytical predictions obtained in MATLAB.

### 2.5 FEM Results

A static structural analysis was performed in ANSYS
Mechanical to evaluate the stress distribution and
deformation of the improved torque wrench under
the rated torque of 600 in-lbf.

#### Normal Stress Distribution

![Improved torque wrench normal stress]({{ "/assets/images/torque-wrench-improved-stress.webp" | relative_url }})

*Figure 6. Normal stress distribution in the
longitudinal direction of the improved torque wrench.*

The maximum normal stress in the finite element model
was 151.53 ksi. Localized stress concentrations were
observed near the transition between the square drive
and the handle.

To evaluate the nominal bending stress independently
of these localized stress concentrations, a path was
defined along the outer surface of the handle in the
longitudinal direction.

![Improved torque wrench stress path]({{ "/assets/images/torque-wrench-improved-path.webp" | relative_url }})

*Figure 7. Normal stress distribution along the
handle of the improved torque wrench.*

The maximum normal stress along the selected path
was 43.46 ksi. The approximately linear decrease
in stress toward the free end is consistent with
the bending moment distribution predicted by
analytical beam theory.

#### Total Deformation

![Improved torque wrench deformation]({{ "/assets/images/torque_wrench_portfolio_cover.png" | relative_url }})

*Figure 8. Total deformation of the improved
torque wrench under the rated torque.*

The maximum total deformation was 1.5893 in,
exceeding the minimum deflection requirement of
1.0 in by approximately 58.9%.

#### Summary of FEM Results

| Parameter | FEM Result |
|---|---:|
| Maximum normal stress anywhere (ksi) | 151.53 |
| Minimum normal stress (ksi) | -124.34 |
| Maximum nominal normal stress along path (ksi) | 43.46 |
| Maximum von Mises stress (ksi) | 193.94 |
| Maximum total deformation (in) | 1.5893 |
| Minimum required deflection (in) | 1.00 |

The improved design satisfies the minimum deflection
requirement. Consistent with the scope of this
assignment, localized stress concentrations were
excluded from the nominal stress-based design
verification. However, these regions would require
further investigation and geometric refinement
before manufacturing.

### 2.6 Design Verification

The finite element results were compared with the
analytical predictions obtained in MATLAB to evaluate
the accuracy of the analytical model and verify
that the improved design satisfies the specified
performance requirements.

#### Analytical and FEM Comparison

| Parameter | Analytical | FEM | Percent Difference* |
|---|---:|---:|---:|
| Nominal normal stress (ksi) | 45.00 | 43.46 | 3.43% |
| Load-point deflection (in) | 1.4656 | 1.5893 | 8.44% |

*Percent difference relative to the analytical prediction.

The analytical and finite element results demonstrate
good agreement in both nominal bending stress and
deflection. The differences can be attributed to
simplifications in the analytical beam model, which
assumes a uniform cross section and idealized boundary
conditions. The finite element model accounts for
the more complex three-dimensional geometry.

#### Verification of Design Requirements

| Design Criterion | Requirement | Analytical | FEM-Based | Status |
|---|---:|---:|---:|---|
| Deflection (in) | ≥ 1.00 | 1.4656 | 1.5893 | Pass |
| Strength factor of safety | ≥ 2.00 | 2.889 | 2.991 | Pass |
| Fracture factor of safety | ≥ 2.00 | 4.483 | 4.642 | Pass |
| Fatigue factor of safety | ≥ 1.50 | 1.538 | 1.592 | Pass |

The FEM-based factors of safety were calculated
using the maximum nominal normal stress obtained
along the handle path and the material properties
used in the analytical design.

Under the nominal stress assumptions adopted for
this assignment, the improved design satisfies all
specified mechanical performance requirements.

The fatigue factor of safety is the governing design
constraint, as it is closest to its minimum allowable
value.

Although the nominal stress-based requirements are
satisfied, localized stress concentrations near the
square drive remain a limitation of the current design.
Additional geometric refinement would be necessary
before the design could be considered suitable for
manufacturing.

#### Torque Wrench Sensitivity

The sensitivity of the torque wrench is defined as
the load-point deflection per unit of applied torque.

Using the finite element results, the sensitivity
was calculated to be 0.002649 in/(in-lbf).

The increased sensitivity allows for a greater
observable displacement for a given change in applied
torque, improving the readability of the torque wrench.

### 2.7 Economic and Environmental Considerations

In addition to mechanical performance, material
selection and geometric optimization considered
economic, environmental, and manufacturing factors.

| Design Criterion | Baseline Design | Improved Design |
|---|---:|---:|
| Material | M42 Steel | Ti-12Mo-6Zr-2Fe |
| Estimated weight (lb) | 1.04 | 0.579 |
| Estimated material cost ($) | 6.26 | 8.80 |
| Recyclability | Recyclable | Recyclable |

#### Weight and Material Cost

The improved design achieves an approximately 44.3%
reduction in estimated weight compared to the baseline
design due to the lower density of the titanium alloy
and reduced cross-sectional area.

However, the estimated material cost increases by
approximately 40.6%. This represents a trade-off
between material cost, weight reduction, and improved
mechanical performance.

#### Recyclability

Both steel and titanium alloys are recyclable.
Recycling titanium can reduce the demand for primary
material extraction and processing. However, the
environmental benefits depend on the availability
of appropriate material recovery and recycling
infrastructure.

#### Machinability

Titanium alloys generally present greater machining
challenges due to their low thermal conductivity
and tendency to accelerate cutting tool wear.
These challenges may increase manufacturing time,
tooling costs, and overall production costs.

#### Corrosion Resistance

Titanium alloys generally exhibit excellent corrosion
resistance due to the formation of a protective
surface oxide layer. This property is advantageous
for maintaining durability and extending the service
life of the torque wrench in environments where
moisture exposure may occur.

#### Overall Design Trade-Off

Although the improved design has a higher estimated
material cost, it offers reduced weight, increased
sensitivity, and favorable corrosion resistance.
These benefits must be balanced against the potential
increase in manufacturing complexity and production
cost when evaluating commercial feasibility.

## 3. Reflection

### 3.1 Additional Design Considerations

If this torque wrench were to be manufactured and
commercially sold, additional considerations would
include manufacturing costs, material availability,
production waste, ergonomics, and product appearance.
User safety would be particularly important, requiring
further investigation of localized stress concentrations,
potential failure modes, and performance under
unexpected loading conditions. The design would also
need to incorporate a comfortable grip and a clear,
accurate torque indication system.

### 3.2 Additional Knowledge and Skills

To develop this preliminary design into a commercially
viable product, I would need a greater understanding
of manufacturing processes, machining tolerances,
material processing, and production cost estimation.
Additionally, knowledge of industry standards, torque
calibration, quality control, and experimental testing
would be necessary to ensure product reliability.
Physical prototype testing would also be required to
validate the analytical and finite element predictions.

### 3.3 Acquiring Engineering Knowledge

Beyond online searches and AI tools, I would consult
engineering textbooks, peer-reviewed literature,
industry standards, technical documentation, and
material supplier specifications. I would also seek
guidance from experienced engineers, machinists, and
manufacturing specialists. Collaborating with individuals
who have practical experience would help bridge the
gap between theoretical engineering knowledge and
real-world manufacturing constraints.

### 3.4 Importance of Lifelong Learning

Lifelong learning is essential for engineers because
technologies, materials, industry standards, and
engineering tools are continuously evolving. This
project demonstrated that engineering design requires
more than analytical calculations; it also requires
an understanding of computational tools, manufacturing
limitations, economic considerations, and the ability
to recognize the limitations of a model.

Throughout my career, I intend to approach continuous
learning by seeking mentorship, pursuing professional
development opportunities, staying informed about
industry advancements, and taking on projects that
challenge my existing knowledge. As an engineer
interested in the energy industry, I recognize that
continuous learning will be particularly important
in developing reliable, efficient, and sustainable
engineering solutions.

