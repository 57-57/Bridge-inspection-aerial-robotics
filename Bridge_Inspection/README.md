# Drone Bridge Inspection Simulation

A Motion Planning and Control project that simulates a drone inspecting
a bridge in CoppeliaSim. The dashboard lets users select inspection
points, set wind speed and direction, and compare the planned route
with the drone’s simulated flight path.

## Demo result

In the recorded run, the drone completed all six inspection points and
landed. The wind setting was 4 m/s toward 30°. The dashboard shows
mission progress and tracking error and provides a PDF report export.

![Dashboard showing the completed inspection](Dashboard_Validated.png)

![Planned route and simulated flight path](01_route_and_wind.png)

## Project files

| File | Purpose |
|---|---|
| [Bridge_Inspection.ttt](Bridge_Inspection.ttt) | CoppeliaSim scene |
| [flight.lua](flight.lua) | Lua flight script |
| [dashboard_simulation_connectivity.py](dashboard_simulation_connectivity.py) | Python dashboard entry point |

[View the sample mission report and flight data](example_results/)

To inspect the scene, download the `.ttt` file and open it in CoppeliaSim
using **File → Open Scene**. Running the full dashboard from source also
requires the `windbridge` package and web assets from the original build.
