---
layout: project
title: Wind Turbine Blade Design and Testing
description: Designed and tested a small wind turbine blade to maximize power at a target wind speed and RPM
technologies: [MATLAB, Fusion]
image: /assets/images/blade-testing-setup.png
---

Our four-person team designed and tested a small wind turbine blade to maximize power at a target wind speed of 4 m/s and 1600 RPM. The project connected aerodynamic design, structural assessment, fabrication, and wind tunnel testing within constraints on blade size, hub compatibility, and test equipment.

<div style="text-align:center;">
  <img src="{{ "/assets/images/blade-data.png" | relative_url }}" style="max-width:550px;">
  <br>
  <em>Figure 1. Blade data from previous experiments, used to inform our design.</em>
</div>
<br>

We used experimental data from existing blade designs to guide our geometry, shown above. Compared with the cambered baseline, Blade 7, we retained the NACA 4412 airfoil while reducing taper and twist. Our blade’s chord decreased by 40% from root to tip, and its pitch varied along the span to account for changes in relative airflow. I helped interpret the reference data and select these features. I also developed a MATLAB blade element model that used local blade geometry and airfoil coefficients to estimate rotor torque and blade bending stress across a range of operating conditions. The blade CAD and a photo of the fabricated blade are shown below. 

<div style="text-align:center;">
  <div style="display:flex; justify-content:center; gap:16px;">
    <img src="{{ "/assets/images/blade-cad.png" | relative_url }}"
         alt="Blade CAD model"
         style="width:48%; height:300px; object-fit:contain;">
    <img src="{{ "/assets/images/blade-resin.png" | relative_url }}"
         alt="Fabricated blade"
         style="width:48%; height:300px; object-fit:contain;">
  </div>
  <br>
  <em>Figure 2. Blade CAD model (left) and fabricated resin blade (right).</em>
</div>
<br>

I wrote the testing protocol and helped the team carry out wind-tunnel tests at nominal wind speeds of 3, 4, and 5 m/s. We measured wind speed with a Pitot-static system and recorded rotational speed and calibrated brake torque through LabVIEW. By progressively increasing brake load, we measured power across different rotor speeds and constructed power curves. During testing, I documented observations and photographed the setup; afterward, I helped analyze and communicate the results in our final presentation.

The turbine produced approximately 0.46 W near our intended operating condition, with higher measured power at lower RPM during the nominal 4 m/s test. Our highest recorded output was 1.91 W at approximately 1752 RPM during the nominal 5 m/s test. Testing stopped near the brake’s 2 W heat-dissipation limit before peak power could be established. The results, shown below, identified opportunities to better match operating speed to the blade geometry and highlighted the importance of selecting test equipment capable of measuring the full performance range. 

<div style="text-align:center;">
  <img src="{{ "/assets/images/blade-experimental-data.png" | relative_url }}" style="max-width:550px;">
  <br>
  <em>Figure 3. Max power was 1.91 W at 1751 RPM with 5 m/s wind. This is higher than our intended operating rotational speed and wind speed. However, we did not reach the maximum power due to torque brake limits.
</em>
</div>
<br>