# Drone Bridge Inspection Simulation

A Motion Planning and Control project that simulates a drone inspecting
a coastal bridge in CoppeliaSim. The dashboard lets users select up to
six inspection points, adjust wind speed and direction, and compare the
planned route with the drone’s simulated flight path.

![Dashboard showing a completed six-point bridge inspection](Bridge_Inspection/Dashboard_Validated.png)

## How it works

1. The user selects inspection points and sets the wind conditions in
   the dashboard.
2. The planner generates a route around the bridge, taking travel
   distance and modeled wind exposure into account.
3. The controller adjusts the drone’s thrust and attitude to follow the
   reference trajectory. An inspection point is completed when the drone
   holds a stable, unobstructed view of it.
4. The dashboard shows mission progress and tracking error. The saved
   outputs include a PDF mission report, flight telemetry, and an event log.

## Example mission results

The drone completed all six inspection points and landed normally.
The wind speed setting was 4 m/s, and the direction changed from 0° to
30° early in the run.

| Metric | Recorded result |
|---|---:|
| Inspection points completed | 6 of 6 |
| Simulated flight duration | 129.68 s |
| Distance flown | 79.34 m |
| RMS position tracking error | 0.073 m |
| Telemetry samples | 3,242 |

![Planned route and simulated flight path around the bridge](Bridge_Inspection/01_route_and_wind.png)

- [Read the sample mission report (PDF)](Bridge_Inspection/example_results/Bridge_Inspection_Report_20261024_190845.pdf)
- [View the recorded flight telemetry (CSV)](Bridge_Inspection/example_results/telemetry.csv)
- [Browse the mission summary, event timeline, and planned routes](Bridge_Inspection/example_results/)

## Project files

| File | Purpose |
|---|---|
| [CoppeliaSim scene](Bridge_Inspection/Bridge_Inspection.ttt) | Bridge and drone simulation scene |
| [Lua flight script](Bridge_Inspection/flight.lua) | Flight script included with the project |
| [Python dashboard entry point](Bridge_Inspection/dashboard_simulation_connectivity.py) | Dashboard source reference |

To inspect the scene, download `Bridge_Inspection.ttt` and open it in
CoppeliaSim using **File → Open Scene**. Running the full dashboard from
source requires the `windbridge` package and web assets from the original build.
