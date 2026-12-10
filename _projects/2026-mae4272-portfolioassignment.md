---
layout: project
title: "MAE 4272 Portfolio Assignment"
description: "Blade Design Project"
topics: Fluids and Heat Transfer Laboratory (MAE 4272)
image: /assets/images/mae4272-blade-cad.png
imagealt: CAD model of the NACA 4412 wind turbine blade
imagecredit: CAD model of the final blade, lofted in Fusion through 20 airfoil sections.
---

## Wind Turbine Blade Design

### Project Overview

In a three-person team, I designed, 3D printed, and wind-tunnel tested the blades for a small three-bladed wind turbine. The turbine spins at one fixed speed while the wind varies around 5 m/s, so we aimed for the highest average power over the full spread of wind speeds rather than tuning for a single one. The blades also had to stay under 152.4 mm long and 2000 rpm, keep their torque within what the test brake could absorb, and survive bending loads as printed resin.

### Design Process

We wrote a blade element momentum (BEM) model that predicts power from the blade's shape and its NACA 4412 airfoil, then used it to sweep 140 candidate rotors across rotor speed, design tip speed ratio, and minimum chord. The widest, slowest blades predicted the most power but needed more torque than the brake could hold, so we picked the best design inside that limit: 1600 rpm and a design tip speed ratio of 6, with a predicted mean power of 2.3 W. The final blade tapers from a 34.6 mm chord at the root to 10 mm at the tip, twists 27° along its length, and has a bending-stress safety factor of 7.8.

<figure>
  <img src="{{ '/assets/images/mae4272-design-sweep.png' | relative_url }}" alt="Grid of predicted mean power for 35 candidate rotors, with the selected 1600 rpm, tip speed ratio 6 design outlined">
  <figcaption>Predicted mean power across rotor speed and design tip speed ratio. Hatched designs exceed the brake's torque limit; the outlined cell is the design we built.</figcaption>
</figure>

### Testing Summary

We tested the printed rotor in a closed-loop wind tunnel on a magnetic particle brake. At each wind speed (3.2 to 4.0 m/s) we raised the brake load in steps until the rotor stalled, logging wind speed, rotor speed, and torque along the way, and a repeat run matched the first within about 2%. We had to stop at 4 m/s because the rotor started vibrating above 2000 rpm. The blade met every constraint, but it made only 0.225 W against the 1.52 W we predicted, and it stalled before reaching its design operating point. That gap was humbling. Rerunning the model with different inputs ruled out uniformly higher drag as the cause, and the data fit early flow separation instead: these small blades run at Reynolds numbers of only 10,000 to 30,000, and the airfoil data we had estimated for that range was far too optimistic. The course's reference rotor scored a similarly low power coefficient on the same rig, which suggests part of the gap comes from the scale or the torque measurement. For a second blade, I would first validate the model and the brake calibration against that reference rotor before designing anything new.

<figure>
  <img src="{{ '/assets/images/mae4272-power-curves.png' | relative_url }}" alt="Measured brake power versus rotor speed, and power coefficient versus tip speed ratio compared with the model">
  <figcaption>(a) Measured power curves at three wind speeds. (b) Measured power coefficient against tip speed ratio, compared with the model prediction (dashed) and the design tip speed ratio of 6.</figcaption>
</figure>

### My Contribution

[ADD YOUR CONTRIBUTION: one or two sentences on what you worked on. The report splits the work into three roles: the CAD model, the blade-parameter table, and the test protocol.]
