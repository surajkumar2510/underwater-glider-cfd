# Underwater Glider: Design, CFD and Dynamics

MS research project at IIT Madras on a buoyancy-driven winged underwater glider.

## Mechanical design

<img src="Glider_full.png" alt="Glider image" width="100%">

A propeller-free glider: a bellows buoyancy engine makes it sink and rise, and the wings turn that into a low-energy sawtooth glide.

Slender hull with a rounded nose and tapered tail; swept wings near mid-body for stable dive and climb. This shape is used for all the CFD below.

<img src="Glider_full.png" alt="Glider internal layout" width="100%">

Pressure hull with a bellows-type buoyancy engine driven by a linear actuator, O-ring sealed end plates, an internal tray for battery and electronics, and an external sea-water battery.

## CFD (ANSYS Fluent)

<table>
<tr>
<td width="100%"><img src="glider-cfd-mesh.png" alt="Polyhedral mesh, 20 m × 6 m domain, refined around the body"></td>
</tr>
<tr>
<td>Polyhedral mesh, 20 m × 6 m domain, refined around the body</td>
<td>Velocity pathlines around the body</td>
</tr>
</table>

- Drag and lift sweeps over angle of attack and speed
- Full 6-DOF damping matrix, including rotational terms from overset-mesh runs
- Added mass from forced-oscillation simulations
- Mesh independence checked with a three-mesh GCI study
- Method first validated on the DARPA SUBOFF and ALEX benchmark hulls

<img src="hull-velocity-contour.jpg" alt="Velocity magnitude contour around a hull" width="100%">

Velocity contour around a hull with its internal components modelled.

## Dynamics and control

6-DOF Fossen-model simulator in MATLAB/Simulink with buoyancy, restoring, Coriolis, damping, wing and rudder modules. It reproduces a stable sawtooth glide and rudder-driven spiral turns.

<img src="turning_trajectory.png" alt="Turning trajectory of glider" width="100%">
## Tools

SolidWorks · ANSYS Fluent · MATLAB · Simulink
