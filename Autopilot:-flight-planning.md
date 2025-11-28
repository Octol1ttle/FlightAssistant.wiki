## Introduction

This page will cover the flight planning features in FlightAssistant.

Using a flight plan, the autopilot can perform a completely automated flight. However, it is very important to enter data correctly to ensure optimum performance.

The flight plan consists of three sections: departure, enroute, arrival.

To access the flight plan, open the FlightAssistant Setup Screen (default: `Numpad Enter`) and click on the section you want to view.

### Departure

This section is responsible for the takeoff and initial climb. Enter the departure coordinates, elevation and desired takeoff thrust.

When within 20 blocks of the departure coordinates, the flight phase will switch to `TAKEOFF` (look on the Status Display).

### Enroute

This section is responsible for the climb to cruise, cruise and descend to approach. It is displayed as an indexed table of waypoints. It is recommended to hover over the legend text and get familiar with the symbols. For each waypoint you must enter the coordinates, target altitude and target speed (if you're using the `F/PLAN` thrust mode). The mod will calculate the distance and approximate time based on the average ground speed.

To skip waypoints or go back in the flight plan, hover over the new target and press the DIRECT-TO button.

### Arrival

This section is responsible for the approach and landing. Similar to Departure, the coordinates, elevation and landing thrust fields are present.

#### Minimums
The Minimums field is responsible for the automated callout `MINIMUM` and increasing the sensitivity of the `BELOW G/S` alert. `ABS` means "absolute", meaning that with minimums set to 103, the `MINIMUM` callout will sound at exactly at Y=103. `REL` means "relative" or above ground. With minimums set to 13, the `MINIMUM` callout will sound at 13 blocks *above the current ground level*

#### Go around altitude

This field is responsible for autopilot behavior when performing a go around by setting the thrust to TOGA (100%). The autopilot will climb until reaching the go around altitude, then the active waypoint will be set to the Approach Re-Entry Waypoint

#### Approach Re-Entry Waypoint Index
This field is responsible for the waypoint that will be set as active after reaching the go around altitude. If this is not