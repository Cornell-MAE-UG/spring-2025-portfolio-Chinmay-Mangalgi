---
layout: project
title: Sailboat Dynamics and Control
description: Nonlinear sailboat simulation with a PD heading controller
topics: System Dynamics (MAE 3260)
image: /assets/images/boat3.png
---

<p>
    For the final group work for MAE 3260, I developed a nonlinear sailboat dynamics simulator in MATLAB, including a
    PD heading controller and a full animated 2-D visualization of the boat as it tracks a waypoint.
    I wrote the simulation and animation code, which numerically integrates the system with ODE45 and animates the boat's position using coordinate transforms derived from Jacobian matrices.
</p>

<figure>
  <img src="{{ '/assets/images/sailboat_animation.gif' | relative_url }}"
       alt="Animation of the sailboat moving to a predetermined waypoint">
  <figcaption>
    MATLAB animation of the sailboat tracking a 45° heading waypoint under PD control.
  </figcaption>
</figure>

<figure>
  <img src="{{ '/assets/images/mae3260final.png' | relative_url }}"
       alt="System properties of the boat over time">
  <figcaption>
    Time histories of heading, yaw rate, forward speed, and rudder input. Note rudder saturation at 30 degrees. 
  </figcaption>
</figure>
