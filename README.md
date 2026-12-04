# Alejandro Marquez | Engineering Portfolio

Welcome! I’m an engineering student interested in design, simulation,
and performance analysis. This portfolio showcases my projects,
engineering process, and technical results.

## Projects

### Single-Stage Oxidizer Pump Turbine
**AME 415 · Fall 2026 **

- **Role:** Contributed across all stages of the turbine design,
  with primary responsibility for MATLAB coding and CFD analysis
  of the stator and rotor sections.
- **Software:** MATLAB, Siemens STAR-CCM+
- **Goal:** Design a hydrogen-driven turbine to deliver at least
  3,100 HP at 10,000 rpm while satisfying hub discharge-angle,
  rotor-turning, and reaction constraints.
- **Design process:** Developed a meanline design and hub, mean,
  and tip velocity triangles. Defined airfoil geometry for an
  80-vane stator and an 85-blade rotor, then compared analytical
  predictions with six two-dimensional CFD section analyses.
- **Skills developed:** Turbomachinery design, velocity-triangle
  analysis, airfoil development, CFD simulation, pressure-loading
  interpretation, and analytical-to-CFD performance comparison.
- **Results:** Meanline analysis predicted 3,450 HP—11.30% above
  the requirement—with 90.83% total-to-total efficiency.
  CFD power estimates ranged from 3,697 to 3,827 HP using
  Euler-work and torque-based calculations.
- **Design verification:** All three meanline hub constraints
  were satisfied: nozzle discharge angle ≥ 18°, rotor turning
  ≤ 110°, and positive reaction.
- **Further verification:** Mesh independence, torque and mass-flow
  reconciliation, and three-dimensional CFD verification remain
  before manufacturing.

#### Stator CFD — Mean Radius

The stator accelerates and directs the flow into the rotor.
These results show Mach number, static pressure, entropy,
velocity vectors, and blade-surface pressure loading.

CFD predicted a discharge angle of **20.61°**, compared with
the **20.56°** MATLAB target, with velocity components
within **0.5%** of the analytical predictions.

<img width="578" height="255" alt="image" src="https://github.com/user-attachments/assets/b278f9b4-8d62-4b5e-93ea-6a7e44228a82" />
<img width="581" height="253" alt="image" src="https://github.com/user-attachments/assets/c16c76f7-cc8b-4332-b4de-d9d6a7f84e63" />
<img width="572" height="260" alt="image" src="https://github.com/user-attachments/assets/cee74b18-bf35-446f-a55e-c21098f292cd" />

#### Rotor CFD — Mean Radius

The rotor extracts energy from the flow to produce shaft
power. These results show the blade-passage flow fields
and the pressure difference between the blade surfaces
that contributes to torque.

At the mean radius, CFD relative velocities were within **0.5%**
at the inlet and **3.33%** at the outlet compared with MATLAB
predictions. Relative flow angles agreed within **0.2°**.
Scaled mass flow was **2.50% higher**, torque **6.03% higher**,
and Euler specific work approximately **3.45% higher** than
the meanline predictions.

<img width="580" height="259" alt="image" src="https://github.com/user-attachments/assets/c83ea1d8-e76a-472f-8d7e-b50ac6b412ea" />
<img width="578" height="256" alt="image" src="https://github.com/user-attachments/assets/6b30d89a-cd19-40a8-8144-500254a878ac" />
<img width="571" height="259" alt="image" src="https://github.com/user-attachments/assets/7fbe5f51-10de-4cc4-802a-3a47f132000e" />

