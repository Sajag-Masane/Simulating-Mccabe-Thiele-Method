# Simulating McCabe-Thiele Method

A MATLAB-based project implementing the **McCabe-Thiele graphical method** for binary distillation column design, culminating in a **dynamic simulation** of an ethanol-water distillation process with time-varying feed composition and reflux ratio, subject to purity and energy-optimization constraints.

## Author

**Sajag Masane** (230896)

## Repository Contents

| File | Description |
|---|---|
| `Mccabe_Presentation.pdf` | Presentation covering the theory, terminology, and step-by-step construction of the McCabe-Thiele method, its industrial applications, and a walkthrough of Assignments 1–4. |
| `assignment_4.pdf` | Problem statement for the final assignment: dynamic simulation and energy optimization of an ethanol-water distillation column. |
| `mccabe_dynamic_code.m` | MATLAB implementation of the dynamic McCabe-Thiele simulation, fulfilling the requirements of Assignment 4. |

## Project Overview

### Background — McCabe-Thiele Method
The McCabe-Thiele method is a graphical technique used in distillation column design to determine the number of theoretical trays required to separate a binary mixture. It relies on:
- The **equilibrium curve** (vapor-liquid equilibrium relationship).
- **Operating lines** — the rectifying line (above the feed tray) and stripping line (below the feed tray).
- The **q-line**, representing feed condition (saturated liquid, saturated vapor, or partially vaporized).
- The **45° reference line**, used to graphically step off theoretical stages from the distillate composition down to the bottoms composition.

Key assumptions include vapor-liquid equilibrium at each tray, constant molar overflow within each column section, and a binary mixture.

### Assignment Progression
The presentation documents four assignments building up to the final simulation:

1. **Assignment 1 — T-x-y & P-x-y Diagram Construction**: Using the Antoine equation and Raoult's Law to generate VLE data and construct temperature-composition and pressure-composition diagrams for an ethanol-water mixture.
2. **Assignment 2 — McCabe for Batch Distillation**: Fitting experimental VLE data to a function, generating the equilibrium curve, plotting operating lines for batch distillation (without separate rectifying/stripping sections), and stepping off theoretical trays in MATLAB.
3. **Assignment 3 — McCabe Construction**: Full McCabe-Thiele construction including VLE curve fitting via nonlinear regression, rectifying/stripping operating lines, minimum and actual reflux ratio calculations, and stage-stepping to determine the number of theoretical trays — extended to account for feed introduction and sidestream removal.
4. **Assignment 4 — Dynamic Simulation (Rectification, Final)**: The capstone assignment, requiring a fully dynamic MATLAB simulation of the distillation process.

### Assignment 4 — Final Requirements
This assignment is the **required and final component** of the project, focused on the rectification section of the column:

- **Dynamic feed composition**: `xf(t) = xf0 + A·sin(ωt)`, with `xf0 = 0.35`, `A = 0.07`, `ω = 2π/10 rad/s`, feed rate 100 mol/hr.
- **Variable reflux ratio**: `R(t)` varies linearly between `Rmin = 1.2` and `Rmax = 2.5`, dynamically adjusted to maintain ≥95% purity at both the top (distillate) and bottom (bottoms) products.
- **Energy optimization**: Reboiler and condenser duties are computed at each time step, with a strategy to minimize energy consumption while meeting the purity target.
- **Dynamic visualization**: The McCabe-Thiele diagram is redrawn at each time step (using `clf`, `pause`, etc.) to reflect the changing feed composition, reflux ratio, and operating lines, alongside plots of distillate/bottoms composition and energy consumption over time.
- **Data export**: Time-step-wise results (feed composition, distillate/bottoms composition, reflux ratio, reboiler/condenser duties, theoretical stages) are exported to Excel via `table`/`writetable`.
- **Simulation scope**: 10-hour dynamic operation, including determination of the minimum reflux ratio for 95% distillate purity and total reboiler/condenser energy consumption over the run.

### `mccabe_dynamic_code.m` — Implementation Summary
The MATLAB script implements the dynamic simulation loop:
- Defines the equilibrium curve as a rational function `y = a·x / (1 + b·x + c·x²)` fitted to VLE data.
- At each time step, computes the current feed composition `xf` and reflux ratio `R`.
- Solves for the intersection of the rectifying and feed (q-)lines using `fsolve`, then constructs the stripping line through this intersection and the bottoms composition.
- Steps off theoretical trays iteratively between the equilibrium curve and the operating lines, counting trays until the bottoms composition is reached.
- Computes distillate (`D`) and bottoms (`W`) flow rates via overall mass balance, and estimates reboiler and condenser duties as functions of flow rate and reflux ratio.
- Dynamically re-plots the McCabe-Thiele diagram (equilibrium curve, 45° line, rectifying/feed/stripping lines, and stepped trays) at each time step, with the tray count and time displayed in the title.

## Usage

```matlab
% Ensure required variables are defined before running:
% x = [a, b, c]           - equilibrium curve fit parameters
% time                    - vector of simulation time steps
% xf0, A, w, t_total       - feed composition parameters
% R_min, R_max             - reflux ratio bounds
% xd, xw                   - distillate and bottoms compositions
% q, F                     - feed quality and feed flow rate

mccabe_dynamic_code
```
The script generates a live-updating McCabe-Thiele diagram for each time step, along with arrays (`xf_values`, `R_values`, `n_trays`, `Q_reboiler`, `Q_condenser`) that can be exported to Excel for further analysis.

## Key Concepts Covered
- Vapor-liquid equilibrium (VLE) curve fitting
- Rectifying, stripping, and q-line equations
- Reflux ratio and its effect on tray count vs. energy consumption
- Graphical stage-stepping for theoretical tray determination
- Dynamic process simulation with time-varying operating conditions
- Reboiler/condenser energy duty estimation and optimization trade-offs

## References
Reference materials (introductory notes, VLE curve derivations, an NPTEL lecture playlist, summary notes, and an in-depth PDF) are provided as part of the original project materials referenced in the presentation.
