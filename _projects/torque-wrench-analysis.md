---
layout: project
title: Torque Wrench Design and Analysis
description: Beam calculations, material selection, and finite element analysis for a 600 in-lbf torque wrench
technologies: [Autodesk Fusion, ANSYS Mechanical, Granta EduPack, MATLAB]
# Cover image filename goes after the final slash. Uncomment both image fields when it is ready.
image: /assets/images/wrench.jpg
# imagealt: Beam-type torque wrench design
---

*Cornell University · MAE 3270 · Fall 2026*

Gurjot Gill · Worked independently

I designed a non-ratcheting, horizontally indicating torque wrench with a 3/8-inch square drive and a rated torque of 600 in-lbf. The design goal was to maximize sideways handle deflection while meeting a minimum load-point deflection of 1.00 inch. The required safety factors were 2.0 for static failure, 2.0 for crack growth from a 0.040-inch crack, and 1.5 for fatigue at 100,000 fully reversed cycles.

## The Baseline Design

### Results

#### Hand Calculation

The baseline used M42 steel with a Young’s modulus of 32.0 million psi. I modeled the handle as a rectangular cantilever with a 16.0-inch lever arm, a width of 0.450 inches in the direction of bending, and a vertical thickness of 0.500 inches.

- Applied force — **F = T / L = 600 / 16 = 37.50 lbf**
- Area moment of inertia — **I = bh³ / 12 = 0.500(0.450)³ / 12 = 0.003797 in⁴**
- Maximum normal stress — **σₘₐₓ = Tc / I = 600(0.450 / 2) / I = 35.56 ksi**
- Load-point deflection — **δ = FL³ / (3EI) = 0.4214 in**

The maximum tensile normal stress in the hand model occurred at the outer edge of the handle root. The design fell short of the 1.00-inch deflection requirement.

#### FEM Calculation

The baseline model used a 37.50 lbf sideways force at the end of the handle and a clamp on the upper 0.40 inches of the square drive. In the course CAD coordinate system, the lateral displacement is along X and the handle axis is along Z.

| FEM result | Value |
| --- | --- |
| Maximum tensile Z-direction normal stress anywhere in the model | 67.173 ksi at the drive shoulder |
| X-direction displacement magnitude at the load point | 0.4667 in |

### Questions

#### How do the FEM and hand-calculated maximum normal stresses compare?

The maximum Z-direction normal stress from FEM was 67.173 ksi, which was 88.9% higher than the hand-calculated value of 35.56 ksi. The large difference is consistent with a local stress concentration near the drive-to-handle transition. The hand calculation models the handle as a uniform beam and gives the nominal bending stress at its root.

#### How do the FEM and hand-calculated displacements compare?

The FEM load-point displacement was 0.4667 inches, which was 10.7% higher than the hand-calculated value of 0.4214 inches. The displacements agreed more closely because the deflection depends mainly on bending along the full length of the handle. The remaining difference can come from the drive geometry and clamp location in the FEM model, which the hand model simplifies to an ideal fixed support.

## My Design

### Results

#### Dimensioned CAD Model

I increased the lever arm to 20 inches and used a rectangular handle 0.400 inches wide and 0.450 inches thick. This geometry gave a predicted load-point deflection of 1.161 inches at the rated torque.

| CAD feature | Dimension |
| --- | --- |
| Drive centerline to load point | 20.000 in |
| Handle width × vertical thickness | 0.400 × 0.450 in |
| Square drive | 0.375 × 0.375 in |
| Drive protrusion | 0.500 in |
| Fillet radius at the drive base | 0.010 in |
| Clamped portion of the drive | Upper 0.400 in |

<!-- Figure 1a — Top view of the dimensioned CAD model. -->
![Top view of the wrench showing the lever arm, handle width, and square drive dimensions]({{ "/assets/images/top.png" | relative_url }}){: style="display: block; margin: 0 auto; width: 100%; max-width: 850px;"}

<!-- Figure 1b — Side detail of the dimensioned CAD model.-->
![Side view of the square drive showing the drive height, clamp band, and handle thickness]({{ "/assets/images/side.png" | relative_url }}){: style="display: block; margin: 0 auto; width: 100%; max-width: 850px;"}

#### Material and Mechanical Properties

I selected AerMet 100 high-alloy steel, solution treated and aged at 468–482°C. The material is listed in Ansys Granta EduPack as UNS K92580 and AMS 6532. I selected it for its combination of yield strength and fracture toughness because the square drive transmits the full rated torque.

| Property | Granta data | Value used |
| --- | --- | --- |
| Young’s modulus | 28.0–29.4 million psi | 28.7 million psi |
| Poisson’s ratio | 0.300–0.312 | 0.306 |
| Yield strength | 235–260 ksi | 235 ksi |
| Fracture toughness | 91–137 ksi√in | 91 ksi√in |
| Fatigue strength at 100,000 cycles and R = −1 | Estimated stress-amplitude curve | Approximately 140 ksi |
| Density | 0.284–0.286 lb/in³ | 0.285 lb/in³ |

I used the midpoints for the elastic properties and density, the lower bounds for yield strength and fracture toughness, and approximately 140 ksi from the lower edge of the modeled fatigue curve at 100,000 cycles. The Granta record identifies the fatigue curve as an estimate. The material properties and fatigue curve are from the Granta EduPack record, pages 1–4.

The rectangular handle had a nominal bending stress of 50.00 ksi and a calculated stress intensity of 19.85 ksi√in at the assumed crack.

| Hand design check | Result | Requirement |
| --- | --- | --- |
| Load-point deflection | 1.161 in | ≥ 1.00 in |
| Static safety factor | 235/50.00 = 4.70 | ≥ 2.00 |
| Crack-growth safety factor | 91/19.85 = 4.58 | ≥ 2.00 |
| Fatigue safety factor | 140/50.00 = 2.80 | ≥ 1.50 |

#### FEM Load and Boundary Conditions

The upper 0.40 inches of the square drive were constrained. A sideways force of 30.00 lbf acted 20.000 inches from the drive centerline, producing the rated torque of 600 in-lbf.

<!-- Figure 2 — FEM load and boundary-condition diagram.-->
![ANSYS model with the clamped drive band at A and lateral load at B]({{ "/assets/images/clamp.png" | relative_url }}){: style="display: block; margin: 0 auto; width: 100%; max-width: 850px;"}

**Figure 2.** FEM load and boundary conditions. At A, the upper 0.400 in of the square drive was constrained in all three directions. At B, a 30.00 lbf sideways force was applied at the end of the handle, 20.000 in from the drive centerline, producing a torque of 600 in-lbf.

#### FEM Normal Stress Contour

<!-- Figure 3 — FEM normal stress contour.-->
![ANSYS X-direction normal stress contour with legend and peak marker at the drive base]({{ "/assets/images/plot.png" | relative_url }}){: style="display: block; margin: 0 auto; width: 100%; max-width: 850px;"}

**Figure 3.** FEM contour of X-direction normal stress in the redesigned wrench at the rated torque of 600 in-lbf. The maximum tensile normal stress was 115.33 ksi near the drive-to-handle transition.

#### FEM Results Summary

| Quantity | FEM result |
| --- | --- |
| Maximum tensile normal stress along the handle axis, anywhere in the model | Approximately 115.3 ksi in the X direction, near the drive-to-handle transition |
| Sideways displacement at the load point | 1.2056 in along Y |
| Sensitivity at rated torque | 1.2056/600 = 0.002009 in/(in-lbf) |
| Maximum von Mises stress | 164.37 ksi near the base of the square drive |
| Yield safety factor at the FEM peak | 235/164.37 = 1.43 |

The FEM load-point displacement of 1.2056 in met the 1.00-inch requirement. Both stress peaks occurred near the drive-to-handle transition, where the change in geometry concentrates stress as torque is transferred through the drive. The peak von Mises stress was below the material’s 235 ksi yield strength and gave a local FEM safety factor of 1.43, below the hand-design target of 2.00. The nominal handle calculation gave a yield safety factor of 4.70.

#### Weight, Cost, and Material Tradeoffs

| Quantity | Final design result |
| --- | --- |
| Full Fusion CAD volume | 3.738 in³ |
| Weight | 1.065 lb |
| Estimated raw material price | $16.00/lb, midpoint of Granta’s $14.80–$17.20/lb range |
| Estimated raw material cost | $17.05 |
| Recyclability | Recyclable, with a 39% recycled fraction in current supply |
| Machinability | Granta lists a machining speed of 10 surface ft/min, so it is machinable |
| Freshwater corrosion resistance | Acceptable |

AerMet 100 provides enough strength and toughness to meet the nominal handle requirements. The listed machining speed would affect production time, and the estimated stock price is $16.00 per pound before machining and finishing. Granta rates freshwater durability as acceptable and identifies susceptibility to stress corrosion cracking in chloride environments. The price, processing, durability, and recycling data are from the Granta EduPack.

### Reflection

#### What other environmental, economic, safety, or aesthetic factors would I consider before manufacturing and selling the wrench?

I would consider grip comfort, scale readability, corrosion protection, and how long the wrench holds its calibration. I would design the grip to encourage a consistent hand position because moving the point of application changes the applied torque. I would also compare finishes by cost, durability, and appearance.

#### What additional information, knowledge, and skills would I need?

I would need to learn how to hold the square-drive tolerances through machining and heat treatment. I would also need to design the pointer and scale, develop a calibration fixture, and estimate production costs for stock, machining, finishing, and inspection.

#### How would I acquire that knowledge beyond Google and AI?

I would read the applicable torque-tool standards and talk with a machinist, a heat-treatment specialist, and a calibration technician. I would ask how they control distortion and verify torque accuracy, then test a prototype against a calibrated reference at several torque settings.

#### Why is lifelong learning essential, and how would I approach it?

Beam theory helped me size the handle, FEA helped me examine the drive and shoulder, and physical testing would help me evaluate calibration and repeatability. I want to build on what I learn from each method and use feedback from machinists and test engineers to improve future designs.

## Appendix — MATLAB Hand Calculations

```matlab
clear
clc

torque = 600;               % in-lbf
crackDepth = 0.040;          % in
crackGeometryFactor = 1.12;

% Rows represent the assigned baseline and the improved Granta design.
design = ["M42 baseline"; "AerMet 100 improved"];
leverArm = [16.0; 20.0];     % in
width = [0.45; 0.40];        % in, bending direction
thickness = [0.50; 0.45];    % in, vertical

youngsModulus = [32.0e6; 28.7e6];   % psi
staticStrength = [370e3; 235e3];    % psi, M42 tensile and AerMet yield
fractureToughness = [15e3; 91e3];   % psi*sqrt(in)
fatigueStrength = [150e3; 140e3];   % psi, 100,000 cycles at R = -1
density = [0.29; 0.285];            % lb/in^3
price = [6.00; 16.00];              % USD/lb

% Rectangular cantilever model
force = torque ./ leverArm;
inertia = thickness .* width.^3 ./ 12;
stress = torque .* (width ./ 2) ./ inertia;
deflection = force .* leverArm.^3 ./ (3 .* youngsModulus .* inertia);

% Static, crack-growth, and fully reversed fatigue safety factors
stressIntensity = crackGeometryFactor .* stress .* sqrt(pi * crackDepth);
staticSF = staticStrength ./ stress;
fractureSF = fractureToughness ./ stressIntensity;
fatigueSF = fatigueStrength ./ stress;

% Rectangular handle estimates
handleVolume = leverArm .* thickness .* width;
handleWeight = handleVolume .* density;
handleCost = handleWeight .* price;

results = table(design, force, stress ./ 1000, deflection, ...
    staticSF, fractureSF, fatigueSF, handleWeight, handleCost, ...
    'VariableNames', {'Design', 'Force_lbf', 'Stress_ksi', ...
    'Deflection_in', 'StaticSF', 'FractureSF', 'FatigueSF', ...
    'HandleWeight_lb', 'HandleCost_USD'});

disp(results)
```