---
layout: project
title: Wind Turbine Blade Design
description: Design, 3D printing, and wind tunnel testing of a fixed-speed wind turbine rotor
technologies: [CAD, 3D Printing, Wind Tunnel Testing, Aerodynamic Modeling]
image: /assets/images/wind-turbine-rotor-cad.png
imagealt: Rendered CAD model of the three-blade wind turbine rotor
---

## Project Overview

In MAE 4272, my team was asked to design, print, and test a fixed-speed, three-bladed wind turbine rotor for the course wind tunnel. The goal was to maximize average shaft power over a Weibull wind distribution (shape k = 5, scale c = 5 m/s) while staying within strict limits: a blade no longer than 6 in, less than 2 in of axial extent, a fixed speed of at most 2,000 rpm, Accura 25 material, and the brake's torque, speed, and power ratings. Because a rotor with no pitch or speed control turns at a single speed whatever the wind does, the central question was which fixed speed and blade shape capture the most energy from the winds the site actually sees.

## Design Process

Our approach was to tune the rotor to the most probable wind speed. The Weibull mode is 4.8 m/s, and we chose a design tip-speed ratio of 4.36, which sets a fixed speed of about 1,300 rpm. Using ideal (Betz) momentum theory, we sized each blade element so it meets the air at the same angle of attack (about 7°) on a cambered NACA 4412 airfoil. This gives a blade that is wide and highly twisted at the root (53 mm chord, 34° pitch) and thin and nearly flat at the tip (14 mm chord, about 1° pitch). We chose three blades so every chord stays thick enough to print, and a 5 in blade instead of the 6 in allowed to leave margin on length and lower root loads. The final rotor has 1.66 in of axial extent, and a cantilever-beam check showed a structural safety factor of about 100.

## Testing Summary

We mounted the printed rotor in the Big Blue wind tunnel and measured torque, rotational speed, and shaft power at four wind speeds (4.9, 5.5, 6.3, and 7.1 m/s). At each wind speed, we increased the brake current until the rotor stalled, which produced 32 operating points. We fit the power coefficient as a function of tip-speed ratio, used the fit to build fixed-speed power curves, and weighted those curves by the Weibull distribution. The fit put the optimum fixed speed near 1,125 rpm (48.6 mW average power). Our 1,306 rpm design speed gave 45.3 mW, within 7% of that optimum, while running at the 2,000 rpm limit gave only 5.9 mW. However, our idealized model overpredicted absolute power: the measured peak was 55 mW at 4.9 m/s, only about 4-5% of the 1.2-1.3 W estimate. Neglected losses such as drag, tip losses, and drivetrain friction likely explain the gap, so a second iteration would add them to the model and verify the brake calibration.

## My Contribution

I contributed to three parts of the project: the CAD, the testing, and the data analysis. On the CAD side, I helped turn our chord and twist calculations into the printable blade geometry and check it against the length, axial extent, and attachment constraints. During testing, I helped run the wind tunnel brake sweeps at each wind speed. In the data analysis, I helped process the measurements into shaft power and torque curves, fit the power coefficient against tip-speed ratio, and weight the results by the Weibull distribution to find the best fixed operating speed.

## Figures

<figure>
  <img src="{{ '/assets/images/wind-turbine-rotor-cad.png' | relative_url }}" alt="Rendered CAD model of the three-blade rotor on its hub" style="max-width: 70%;" />
  <figcaption><strong>Figure 1.</strong> Rendered CAD model of the three-blade rotor, with a twisted, tapered NACA 4412 blade.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/images/wind-turbine-power-optimization.png' | relative_url }}" alt="Fixed-speed power curves and Weibull-weighted mean power versus rotor speed" />
  <figcaption><strong>Figure 2.</strong> Fixed-speed power curves (left) and Weibull-weighted mean power versus rotor speed (right). The estimated optimum is 1,125 rpm; our design speed was 1,306 rpm.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/images/wind-turbine-predicted-vs-measured.png' | relative_url }}" alt="Preliminary design estimates, Betz limit, and measured peak shaft power versus wind speed" />
  <figcaption><strong>Figure 3.</strong> Preliminary design estimates, the Betz limit, and measured peak shaft power versus wind speed.</figcaption>
</figure>
