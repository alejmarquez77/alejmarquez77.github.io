# Alejandro Marquez | Engineering Portfolio

Welcome! I’m an engineering student interested in design, simulation,
and performance analysis. This portfolio showcases my projects,
engineering process, and technical results.

## Projects

### Single-Stage Oxidizer Turbine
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

---

### Natural-Fiber Composite Beam Research
**Fall 2026 · In Progress**

- **Role:** Led CAD development and finite element analysis,
  contributing to laminate modeling, structural simulations,
  and comparison of baseline and reinforced designs.
- **Software:** ANSYS, Siemens NX
- **Goal:** Develop a lightweight natural-fiber composite beam
  for three-point bending, investigating how fiber orientation
  and localized reinforcement affect stiffness and buckling
  resistance.
- **Design process:** Combined 0°/90° and ±45° reinforcement
  to support bending and shear loads. Used predicted buckling
  locations to guide the placement of additional support plies,
  then compared both designs under equivalent loading and
  support conditions.
- **Skills developed:** Composite laminate design, CAD surface
  modeling, finite element analysis, contact modeling, mesh
  refinement, failure-index interpretation, and eigenvalue
  buckling analysis.
- **Preliminary simulation results:** Localized reinforcement
  reduced maximum deformation by **8.96%**, from **0.47803 in**
  to **0.43522 in**, and increased the predicted eigenvalue
  buckling load multiplier by **20.64%**.
- **Current status and further verification:** Manufacturing is
  in progress. Investigate elevated failure indices near support
  contacts and resolve laminate mass calculations before assessing
  strength-to-weight performance. Physical three-point bending
  tests are planned to evaluate the simulation predictions.
  
#### Composite Layup and Reinforcement Design
<img width="279" height="263" alt="image" src="https://github.com/user-attachments/assets/6748e067-ec0e-4483-bbd4-26fc0bdf113a" />
<img width="230" height="258" alt="image" src="https://github.com/user-attachments/assets/392b8b62-7f48-4478-b3a5-7c7c03be9678" />

The laminate combines longitudinal reinforcement for bending
with ±45° plies for shear transfer. Added 0°/90° support plies
target predicted instability regions while improving handling
during layup.

#### Structural Analysis — Reinforced Design

ANSYS results show total deformation (top left), equivalent
stress (top right), and inverse reserve factor (bottom left).

Compared with the baseline under equivalent simulated loading,
localized reinforcement reduced maximum deformation by **8.96%**,
from **0.47803 in to 0.43522 in**. Peak equivalent stress decreased
by **0.52%**, while maximum inverse reserve factor decreased by
**1.55%**.

Elevated failure indices remain concentrated near the support
contacts and require further investigation. Manufacturing is
in progress, with physical testing planned to evaluate the
simulation predictions.

<img width="466" height="241" alt="image" src="https://github.com/user-attachments/assets/9ef0d32f-7b6e-4e0a-813f-09b8d89f4bba" />
<img width="464" height="244" alt="image" src="https://github.com/user-attachments/assets/c4edef39-48cd-4a06-9c0a-9b9e427287e8" />
<img width="464" height="239" alt="image" src="https://github.com/user-attachments/assets/c6e284a9-875f-4f35-9c11-64e7a4fbb85b" />

---

### Composite Pickleball Paddle Design
**SAMPE 2027 · Manufacturing in Progress**

- **Role:** Led CAD development and contributed to the design
  concept, translating preliminary sizing into paddle geometry
  for structural analysis and manufacturing.
- **Software:** CAD modeling; team analysis using MATLAB and ANSYS.
- **Goal:** Develop a lightweight composite sandwich paddle
  with controlled bending stiffness for the SAMPE competition.
- **Design process:** Developed paddle geometry incorporating
  composite face sheets and a **6.5 mm polypropylene honeycomb
  core**. Coordinated with teammates to evaluate dimensions,
  laminate construction, and structural response.
- **Skills developed:** CAD modeling, composite sandwich design,
  design iteration, and collaboration between analytical,
  simulation, and manufacturing workflows.
- **Preliminary simulation results:** Team ANSYS analysis predicted
  **0.0626 in maximum deformation** under approximately
  **43.84 lbf**, with a maximum **inverse reserve factor of 0.848**
  for the modeled load case.
- **Current status:** Manufacturing is in progress. Further
  verification includes material properties, mesh convergence,
  representative support conditions, and physical testing.

#### Paddle Geometry and Sandwich Construction

The design combines composite face sheets with a lightweight
honeycomb core to provide bending stiffness while limiting mass.
CAD development translated preliminary dimensions into geometry
for structural evaluation and manufacturing.

<img width="104" height="84" alt="image" src="https://github.com/user-attachments/assets/dae49340-1285-41b9-acc2-043de756fce6" />

#### Structural Analysis

Team ANSYS simulations evaluated deformation and laminate
failure response. These preliminary predictions will be
compared with physical testing of the manufactured paddle.

<img width="303" height="131" alt="image" src="https://github.com/user-attachments/assets/9566f105-2408-42c2-8a4f-8c1675d92453" />
<img width="344" height="164" alt="image" src="https://github.com/user-attachments/assets/6cf0c5f1-18c2-4f4e-b050-dd889607fc7b" />


---

### Experimental Nozzle Geometry and Airflow Efficiency
**Team Experimental Project**

- **Role:** Contributed to nozzle CAD design, experimental testing,
  and computational fluid dynamics (CFD) analysis to investigate
  how nozzle geometry affects airflow performance.
- **Goal:** Investigate how linear, sinusoidal, and quadratic
  nozzle geometries affect the electrical power needed to
  achieve comparable exit velocities.
- **Equipment:** Hairdryer airflow source, variable transformer
  (variac), electrical power meter, and Pitot tube.
- **Experimental method:** Measured power requirements at target
  exit velocities of approximately **9, 12, and 14 m/s**.
  Traversed the downstream flow at **1, 5, and 6 nozzle
  diameters** to characterize velocity profiles and jet decay.
- **Analysis:** Applied a control-volume momentum balance to
  estimate effective system-level losses. Compared electrical
  power per unit volumetric flow to evaluate airflow efficiency.
- **Skills developed:** Experimental fluid mechanics, Pitot-tube
  measurements, uncertainty analysis, control-volume analysis,
  and interpretation of turbulent jet behavior.
- **Results:** The quadratic nozzle required the least electrical
  power at all three target velocities. Near **9 m/s**, it used
  **65.3 ± 0.4 W**, compared with **87 ± 1 W** for the linear
  nozzle—approximately **25% less power**.
- **Airflow efficiency:** At the lowest-speed test condition,
  the quadratic nozzle achieved a specific power of
  **1,322 ± 8 J/m³**, compared with **1,640 ± 20 J/m³**
  for the linear nozzle. Lower specific power indicates less
  electrical energy required per unit volume of airflow.


#### Nozzle Geometries and Experimental Setup
<img width="664" height="392" alt="image" src="https://github.com/user-attachments/assets/01512ed7-43ce-4205-bc20-9cba135d6fda" />
<img width="664" height="392" alt="image" src="https://github.com/user-attachments/assets/3a84a44c-cddc-4e08-9a98-62d7150be3b5" />

Three nozzle profiles with a common **44 mm outlet diameter**
were compared. Electrical input was adjusted to obtain similar
centerline exit velocities for each geometry.

#### CFD Analysis — Nozzle Flow Comparison
<img width="350" height="200" alt="image" src="https://github.com/user-attachments/assets/9abcf79e-87cc-4cfa-a835-ef41d1a43918" />
<img width="350" height="200" alt="image" src="https://github.com/user-attachments/assets/82195288-197d-4187-a587-b693f73ccad5" />
<img width="350" height="200" alt="image" src="https://github.com/user-attachments/assets/8f9585bc-8c7b-42d8-a6ca-b9f8abfad28c" />

Velocity contours illustrate how each nozzle geometry
influences flow acceleration and the exit velocity distribution.
These simulations complement the experimental measurements
by providing a view of the flow inside the nozzles.

#### Power Requirements and Flow Characteristics
<img width="640" height="380" alt="image" src="https://github.com/user-attachments/assets/9bc75382-af58-4693-b94b-5e3f8d6f73c6" />
<img width="640" height="380" alt="image" src="https://github.com/user-attachments/assets/6a8f7ca0-ab1b-456d-bbe2-c1dc6d1ba3e4" />
<img width="640" height="380" alt="image" src="https://github.com/user-attachments/assets/21eff5ad-9527-455b-b2bf-3bf0df0590ae" />

The quadratic nozzle consistently required less electrical
power than the linear and sinusoidal designs at comparable
exit velocities. Downstream velocity measurements also showed
differences in jet spreading and centerline velocity decay.
