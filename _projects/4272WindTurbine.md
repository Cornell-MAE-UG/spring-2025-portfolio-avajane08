---
layout: project
title: MAE 4272 (Fluids and Heat Transfer Lab) Custom Wind Turbine Blades
description: For this project, my team of four designed, wind tunnel tested, and presented findings on a custom set of 6 inch wind turbine blades based on the NACA 8412 airfoil.
technologies: [Fusion 360]
image: /assets/images/wind-turbine-side-view.jpg
---

<div class="wide-text" markdown="1">

For our MAE 4272 design project, my team of four was asked to design, 3D print, and wind tunnel test our own blades for a small-scale wind turbine, then assess how well the design performed. The blades had to be under 6 in long, clear the nacelle while spinning, and stay within both the flexural strength of the Accura 25 print material and the operating range of the torque brake. We used the project to test one question: does adding airfoil camber increase shaft power, especially at high rotational speeds? Our baseline was Blade 7 from Lab 4, which used a NACA 4412 cross-section. We switched to a NACA 8412, doubling maximum camber from 4% to 8% of chord, and held the twist, taper, chord distribution, overall size, camber location, and thickness fixed so camber was the only thing that changed. Thin-airfoil theory predicted the extra camber would shift the zero-lift angle by about 4°, adding lift at the low angles of attack the blade sees at high RPM. Before printing, we checked the CAD against the geometry limits (5.96 in span, 0.84 in axial depth), estimated a peak torque of 0.007 N·m against the brake's 0.035 N·m limit, and used a MATLAB blade-element model to predict a maximum bending stress of 0.716 MPa, a factor of safety of about 77 against Accura 25's 55 MPa flexural strength.

We tested the rotor in the wind tunnel at mean wind speeds of 3.60, 5.13, and 6.71 m/s. At each speed we started with the rotor spinning freely, then stepped up the brake voltage in 0.5 V increments until it stalled, recording torque and RPM at each point and calculating shaft power as P = τω. We overlaid our ~5 m/s power curve on the Blade 7 data and compared power at matched RPM. The NACA 8412 blade made more power across the whole overlapping range: its peak was 0.406 W versus 0.398 W for Blade 7 (+2%), and at 2,000 RPM it produced 0.23 W versus 0.11 W, about twice as much. Across the three wind speeds, the highest measured power rose from 0.126 W to 1.589 W. The main limitation was that the Blade 7 data came from a different lab session at a single wind speed with no repeated trials, so the next step would be retesting both blades in the same session and comparing power coefficient against tip-speed ratio.

My part of the project was choosing our blade's design parameters, building the blade in Fusion 360, and taking the photos of our blades and testing. I also wrote part of the experimental procedure, ran the wind tunnel tests with my team, and wrote part of the final report.

</div>

<div class="split-row even" markdown="1">
<div class="split-text" markdown="1">

### Blade Design

<div class="photo-row fit">
  <figure style="--ar: 0.518;">
    <img src="{{ '/assets/images/wind-turbine-cad-length.png' | relative_url }}" alt="Fusion 360 model of one turbine blade with a 151.317 mm root-to-tip measurement">
    <figcaption>Fusion 360 model of one blade, measuring 151.3 mm (about 5.96 in) from root to tip.</figcaption>
  </figure>
  <figure style="--ar: 0.717;">
    <img src="{{ '/assets/images/wind-turbine-cad-twist.png' | relative_url }}" alt="Fusion 360 view looking down the blade span at its twist relative to the hub">
    <figcaption>The blade's twist orientation on the hub in Fusion 360.</figcaption>
  </figure>
</div>

</div>
<div class="split-media" markdown="1">

### Our Blades and Wind Tunnel Testing

<div class="photo-row">
  <figure class="v-center">
    <img src="{{ '/assets/images/wind-turbine-blades-hub.jpg' | relative_url }}" alt="Three white turbine blades mounted on an aluminum hub, lying on a lab table">
    <figcaption>Our three blades mounted on the hub.</figcaption>
  </figure>
  <div class="photo-stack">
    <figure>
      <img src="{{ '/assets/images/wind-turbine-side-view.jpg' | relative_url }}" alt="Side view of the turbine blades on the hub, held up in front of the blue wind tunnel">
      <figcaption>A side view of the blade twist, with the wind tunnel behind.</figcaption>
    </figure>
    <figure>
      <img src="{{ '/assets/images/wind-turbine-tunnel-test.jpg' | relative_url }}" alt="The turbine spinning on its mount inside the clear test section of the wind tunnel">
      <figcaption>Our turbine spinning during wind tunnel testing.</figcaption>
    </figure>
  </div>
</div>

</div>
</div>

### Final Report and Presentation

Check out our final report and presentation below!

<div class="pdf-row">
  <div class="pdf-col">
    <h3>Final Report</h3>
    <iframe
      src="{{ '/assets/MAE-4272-Final-Report.pdf' | relative_url }}"
      width="100%"
      height="800px">
    </iframe>
  </div>
  <div class="pdf-col">
    <h3>Final Presentation</h3>
    <iframe
      src="{{ '/assets/MAE-4272-Presentation.pdf' | relative_url }}"
      width="100%"
      height="800px">
    </iframe>
  </div>
</div>
