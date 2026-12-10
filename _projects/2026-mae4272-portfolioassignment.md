---
layout: project
title: "MAE 4272 Portfolio Assignment"
description: "Wind turbine blade design and wind-tunnel testing"
topics: Fluids and Heat Transfer Laboratory (MAE 4272)
image: /assets/images/mae4272-wind-turbine.jpg
thumb: /assets/images/mae4272-blade-cad.png
imagealt: Offshore three-blade wind turbines standing in the sea under a blue sky
imagecredit: 'Offshore wind turbines at Thornton Bank, North Sea. Photo: Hans Hillewaert, <a href="https://commons.wikimedia.org/wiki/File:Windmills_D1-D4_(Thornton_Bank).jpg">Wikimedia Commons</a>, <a href="https://creativecommons.org/licenses/by-sa/4.0/">CC BY-SA 4.0</a>.'
---

## Wind Turbine Blade Design

### Project Overview

In a three-person team, we designed, 3D printed, and wind-tunnel tested the blades for a small fixed-speed wind turbine. The goal was the highest average power over winds around 5 m/s, within limits on blade length, rotor speed, brake torque, and printed-resin strength.

### Design Process

We used a blade element momentum (BEM) model to sweep 140 candidate rotors. The best design within the brake's torque limit ran at 1600 rpm with a tip speed ratio of 6, for a predicted 2.3 W. The final NACA 4412 blade tapers from 34.6 mm to 10 mm in chord and twists 27° from root to tip.

<figure class="is-narrow">
  <img src="{{ '/assets/images/mae4272-blade-cad.png' | relative_url }}" alt="CAD model of the NACA 4412 wind turbine blade">
  <figcaption>CAD model of the final blade, lofted in Fusion through 20 airfoil sections.</figcaption>
</figure>

<figure class="is-narrow">
  <img src="{{ '/assets/images/mae4272-design-sweep.png' | relative_url }}" alt="Grid of predicted mean power for 35 candidate rotors, with the selected 1600 rpm, tip speed ratio 6 design outlined">
  <figcaption>Predicted mean power across rotor speed and design tip speed ratio. Hatched designs exceed the brake's torque limit; the outlined cell is the design we built.</figcaption>
</figure>

### Testing Summary

We measured power curves in a closed-loop wind tunnel by loading the rotor with a magnetic particle brake until it stalled. The blade met every constraint but made 0.225 W against 1.52 W predicted. The data point to early flow separation at the very low Reynolds numbers these small blades see, which our estimated airfoil data missed. Next time, I would check the model against the course's reference rotor before designing a new blade.

<figure>
  <img src="{{ '/assets/images/mae4272-power-curves.png' | relative_url }}" alt="Measured brake power versus rotor speed, and power coefficient versus tip speed ratio compared with the model">
  <figcaption>(a) Measured power curves at three wind speeds. (b) Measured power coefficient against tip speed ratio, compared with the model prediction (dashed) and the design tip speed ratio of 6.</figcaption>
</figure>

### My Contribution

I built the BEM model that predicted rotor power and torque, which we used to run the design sweep and set the final blade's chord, twist, and operating point. I also made the model's assumptions, including steady, uniform flow across the rotor and the airfoil lift and drag data, which I had to estimate because published measurements don't go down to Reynolds numbers this low.

