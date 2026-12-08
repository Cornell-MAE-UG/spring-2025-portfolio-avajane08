---
layout: project
title: MAE 3270 (Mechanics of Engineering Materials) Final Project
description: This assignment involves designing an instrumented 3/8-inch drive torque wrench capable of measuring 600 in-lbf of torque using bonded strain gauges. The work begins with analysis of a provided baseline design through both hand calculations and a finite element model in ANSYS, followed by iterative improvements through material selection, dimensional adjustments, and verification of all safety and performance requirements. A CAD model of the optimized wrench is then created and imported into ANSYS for full stress and strain analysis. The project integrates materials selection, stress and deflection analysis, fracture and fatigue safety factors, and FEM validation to demonstrate a complete first-cut mechanical design workflow.
technologies: [Fusion 360, Ansys]
image: /assets/images/ctw-ansys-normal-strain.png
---

### Design and Material Selection

<div class="photo-row full fit">
  <figure style="--ar: 2.477;">
    <img src="{{ '/assets/images/CTWCAD.png' | relative_url }}" alt="CAD model of the custom torque wrench">
    <figcaption>CAD model of my custom torque wrench.</figcaption>
  </figure>
  <figure style="--ar: 1.562;">
    <img src="{{ '/assets/images/engdrawingCTW.png' | relative_url }}" alt="Dimensioned engineering drawing of the custom torque wrench">
    <figcaption>Engineering drawing with dimensions of my custom torque wrench from Fusion 360. (Q1)</figcaption>
  </figure>
</div>

The material used for this torque wrench design is a quenched and tempered low alloy steel, AISI 4340. The value of poisson’s ratio is between 0.29-0.33; I selected 0.33. The Young’s Modulus is 30.5x10<sup>6</sup> psi and the fracture toughness is 82.5x10<sup>3</sup> psi*√(in). The ultimate tensile strength is 240 ksi and the fatigue strength is 100 ksi. This material was chosen for its high ductility, strength, and toughness. (Q1 and Q2)

### FEM Setup

<div class="photo-row full">
  <figure>
    <img src="{{ '/assets/images/Q3part2.png' | relative_url }}" alt="Diagram of the loads and boundary conditions applied to the torque wrench FEM model">
    <figcaption>Diagram communicating how loads and boundary conditions were applied to my FEM model. (Q3)</figcaption>
  </figure>
</div>

### Load Point Deflection

<div class="photo-row full">
  <figure>
    <img src="{{ '/assets/images/CTW-load-point-deflection-4.4x-scale.png' | relative_url }}" alt="ANSYS load point deflection of the torque wrench at 4.4x scale">
    <figcaption>4.4x scale image of the load point deflection.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/images/CTW-load-point-deflection-true-scale.png' | relative_url }}" alt="ANSYS load point deflection of the torque wrench at true scale">
    <figcaption>True scale image of the load point deflection.</figcaption>
  </figure>
</div>

### Stress

<div class="photo-row full">
  <figure>
    <img src="{{ '/assets/images/CTW-max-principal-stress-1.png' | relative_url }}" alt="ANSYS maximum principal stress over the whole torque wrench">
    <figcaption>Maximum principal stress overall. (Q5)</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/images/CTW-max-principal-stress-2.png' | relative_url }}" alt="Close-up of the ANSYS maximum principal stress on the torque wrench">
    <figcaption>Maximum principal stress, close-up view. (Q5)</figcaption>
  </figure>
</div>

<div class="photo-row full">
  <figure>
    <img src="{{ '/assets/images/CTW-max-normal-stress-w-probe.png' | relative_url }}" alt="ANSYS maximum normal stress on the torque wrench with a probe showing its value">
    <figcaption>Maximum normal stress with probe to show the numerical value at the location. (Q6)</figcaption>
  </figure>
</div>

### Strain

<div class="photo-row full">
  <figure>
    <img src="{{ '/assets/images/CTW-normal-strain-contours-1.png' | relative_url }}" alt="ANSYS normal strain contours on the torque wrench">
    <figcaption>Normal strain contours. (Q4)</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/images/CTW-strain-at-gauge.png' | relative_url }}" alt="ANSYS strain at the strain gauge location on the torque wrench">
    <figcaption>Strain at the gauge. The gauge is located 1 inch from the center line of the drive. The torque wrench sensitivity is 1.078 mV/V. (Q6 and Q7)</figcaption>
  </figure>
</div>

### Strain Gauge Selection

The strain gauge selected for my custom wrench is the single linear general purpose strain gauge from DigiKey electronics. The dimensions are 0.095 in by 0.063 in, and will thus have no problem being secured on the side of my custom wrench whose side face has dimensions 0.4 in by 17 in. (Q8)

Check out the specifics of the strain gauge [here]({{ "/assets/straingaugedata.pdf" | relative_url }})
