# The HUD (heads-up display)

## Introduction

One of the first features you will see is the HUD:

<img src="img/hud/full_screenshot.png" alt="Screenshot of the HUD">

This screenshot showcases a player with an active flight plan using all of the automation features. Some indicators only appear in specific circumstances.

There are 3 HUD layouts: Not flying (without elytra), Not flying (with elytra equipped), Flying. For each layout you can customize HUD size, colors, and which indicators are displayed.

## Elements

### Airspeed display

<img src="img/hud/speed_display.png" alt="The airspeed display">

This display shows the *current airspeed*. Because Minecraft does not simulate "air", it is assumed that air direction is opposite of velocity direction, therefore the display indicates *forward speed*. The number above the scale is shown when the autothrust is enabled and is the *target airspeed*

### Automation modes display

<img src="img/hud/automation_modes_display.png" alt="The automation modes display">

This display shows the *currently active automation modes*. From left to right:

1. *Thrust mode*. In this example the current mode is `SPEED`, that means the autothrust is trying to maintain a specific airspeed
2. *Vertical mode*. In this example the current mode is `CLIMB`, that means the autopilot is climbing (gaining altitude) to reach a specific altitude
3. *Lateral (horizontal) mode*. In this example the current mode is `TRK NAV`, that means the autopilot is navigating along a specific track
4. *Automation status*. In this example the active automations are `FD` (flight directors), `A/THR` (autothrust) and `AP` (autopilot)

### Alert display

<img src="img/hud/alert_display.png" alt="The alert display">

This display shows *alerts* in the order of their importance. Alerts are grouped in *categories*. In this example, there are 4 alerts from categories `AUTO FLT` (autoflight), `THRUST` and `F/CTL` (flight controls)

Below the alert messages *advisory text* is shown. Text prefixed with a dash indicates an action the player should take to resolve the alert. For example, for the `THRUST LOCKED` alert the suggested action is `THR CTRL KEYS: USE`

Text not prefixed should be read as *additional information or guideline*. For example, for the `F/CTL PROTECT LOST` alert the guideline is to `MANEUVER WITH CARE`

[List of all alerts and their meanings](Alerts)

### Coordinates display

<img src="img/hud/coordinates_display.png" alt="The coordinates display">

This display shows the *current coordinates*. In parentheses there may be a `+` or `-` sign, indicating how the coordinate will change when travelling in the current direction. The numbers to the right of the current coordinates are the *target coordinates*.

### Elytra durability display

<img src="img/hud/elytra_durability_display.png" alt="The elytra durability display">

This display shows the *current elytra durability*. The units in which it is shown can be changed in the config screen to one of these options: Percentage, Time (approximate) and Minecraft (raw units as shown in the advanced tooltip)

If the equipped elytra is unbreakable, `INFN` is shown instead

### Attitude display

<img src="img/hud/attitude_display.png" alt="The attitude display">

This display shows the current *attitude* and provides an artificial horizon and degree lines. Lines representing negative attitudes are dashed.

In addition, there are certain reference marks, shown as two dashes on each side:
1. 47.5* - maximum safe pitch with no thrust
2. 2.2* - optimum glide pitch
3. 38.5* - maximum safe negative pitch