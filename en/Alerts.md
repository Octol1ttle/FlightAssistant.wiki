## Introduction

During gameplay, FlightAssistant runs a variety of safety and consistency checks. If a check does not pass, an alert is triggered.

When an alert is triggered, it'll be presented either on the [Alert Display](HUD#Alert display) or below the crosshair, and a sound will play. The volume of alert sounds is adjustable, and it is possible to configure some alerts to only appear visually or only play sound.

Alerts can be hidden and made visible again using keybinds (check the Controls menu)

## List of alerts

The following is a list of alerts in alphabetic order, sorted by category. Explanations and resolution guides will be provided for each alert.

### ALERT

#### SYS FAULT (SOME ALERTS LOST)

Full text: `ALERT SYS FAULT (SOME ALERTS LOST)`

Appears when there's a fault within the alert system. Details about the fault can be found in the Log. This issue can sometimes be rectified by resetting the Alert Computer.

### `AUTO FLT` (Autoflight)

#### `AP OFF`

There are two variations of this alert:

1) `AUTO FLT AP OFF`

Appears when the autopilot has been intentionally disconnected by the player. This alert only serves informational purpose. It will disappear automatically after 3 seconds.

2) ```
   AUTO FLT AP OFF
    -AP DISC KEY: PUSH TO SILENCE
   ```

Appears when the autopilot has been disconnected because of one of the following:
* The player made significant control inputs while the autopilot was enabled
* Flight protections have been lost (see alert `F/CTL PROTECT LOST`)
* The player has entered an unloaded chunk
* The Auto Flight Computer has encountered a fault (see alert `AUTO FLT SYS FAULT`)

The alert will stay and sound continuously until one of the following occurs:
* The player presses the Autopilot Disconnect keybind
* The player holds down the Global Automation Override keybind
* The player re-enables the autopilot

#### `A/THR OFF`

Full text: `AUTO FLT A/THR OFF`

Appears when the autothrust has been disconnected because of one of the following:
* Flight protections have been lost (see alert `F/CTL PROTECT LOST`)
* The player has entered an unloaded chunk
* The Auto Flight Computer has encountered a fault (see alert `AUTO FLT SYS FAULT`)

The alert will stay until the player either re-enables the autothrust or makes a manual thrust input using the keybinds (check the Controls menu)

#### `HDG CTL FAULT`

Full text: `AUTO FLT HDG CTL FAULT`

Appears when the Heading Computer has encountered a fault and is no longer able to control the camera's heading. The horizontal flight director is stuck and shouldn't be followed.

The alert will disappear when the Heading Computer is reset, although it may reappear later.

#### `PITCH CTL FAULT`

Full text: `AUTO FLT PITCH CTL FAULT`

Appears when the Pitch Computer has encountered a fault and is no longer able to control the camera's pitch. The vertical flight director is stuck and shouldn't be followed. No automations are available while the fault is present.

The alert will disappear when the Pitch Computer is reset, although it may reappear later.

#### `ROLL CTL FAULT`

Full text: `AUTO FLT ROLL CTL FAULT`

Appears when the Roll Computer has encountered a fault and is no longer able to control the camera's roll. The autopilot may struggle to control the camera if the roll mod also affects flight physics.

The alert will disappear when the Roll Computer is reset, although it may reappear later.

#### `SYS FAULT`

Full text: `AUTO FLT SYS FAULT`

Appears when the Auto Flight Computer has encountered a fault. Autothrust and autopilot are disconnected, but flight protections are still available.

The alert will disappear when the Auto Flight Computer is reset, although it may reappear later.

### `ELYTRA`

#### `CRIT DURABILITY`

Full text: `ELYTRA CRIT DURABILITY`

Appears when the approximate flight time before the Elytra durability is fully depleted is less than 30 seconds.

The alert will disappear when the elytra is repaired.

#### `LOW DURABILITY`

Full text: `ELYTRA LOW DURABILITY`

Appears when the approximate flight time before the Elytra durability is fully depleted is less than 90 seconds (01:30).

The alert will disappear when the elytra is repaired.

#### `STATUS FAULT`

Full text: `ELYTRA STATUS FAULT`

Appears when the Elytra Status Computer has encountered a fault. Elytra durability will not be shown, and durability alerts will not be available. Automatic Elytra opening and closing is not available.

The alert will disappear when the Elytra Status Computer is reset, although it may reappear later.

### `FRWK` (Firework)

#### `MAIN HAND EXPLOSIVE`

Full text: `FRWK MAIN HAND EXPLOSIVE`

Appears when the firework(s) held in the main hand are explosive.

The alert will disappear once the fireworks are removed or replaced with non-explosive ones.

#### `OFF HAND EXPLOSIVE`

Full text: `FRWK OFF HAND EXPLOSIVE`

Appears when the firework(s) held in the offhand are explosive.

The alert will disappear once the fireworks are removed or replaced with non-explosive ones.

#### `NO RESPONSE`

Full text: `FRWK NO RESPONSE`

Appears when a firework has been used (either by automation or by the player), but it didn't produce a boost within 1.5 seconds

The alert will disappear once a firework starts boosting the player.

#### `SLOW RESPONSE`

Full text: `FRWK SLOW RESPONSE`

Appears when the average response time of fireworks is more than 0.5 seconds.

The alert will disappear once the average response time falls below 0.5 seconds.

#### `FRWK SYS FAULT`

Full text: `FRWK SYS FAULT`

Appears when the Firework Computer has encountered a fault. Firework protections are unavailable and fireworks cannot be used as a thrust source for automation.

The alert will disappear when the Firework Computer is reset, although it may reappear later.

### `F/CTL` (Flight controls)

#### `PITCH LIMIT FAULT`

Full text:
```
F/CTL PITCH LIMIT FAULT
 -AUTOMATION OVERRIDE: USE
```

Appears when the Pitch Computer has encountered a fault and is no longer able to provide and enforce pitch limits.

In some cases it is possible that pitch limits will stop updating, but will still be enforced, severely affecting the player's ability to maneuver. In this case, the Global Automation Override keybind should be held until the alert is resolved.

The alert will disappear when the Pitch Computer is reset, although it may reappear later.

#### `PROTECT LOST`

Full text:
```
F/CTL PROTECT LOST
 -AIR DATA: OFF THEN ON
 -PITCH SYS: OFF THEN ON
 -PROT SYS: OFF THEN ON
 MAX PITCH: 45* UP
 MIN PITCH: 35* DOWN
 MANEUVER WITH CARE
```

Appears when at least one of these computers has been disabled or encountered a fault:
- Air Data Computer
- Pitch Computer
- Flight Protections Computer

All pitch protections are unavailable. The maximum recommended *positive* pitch is 45* - this avoids stalls. The maximum recommended *negative* is 35* - this avoids unsafe descent rates. Maneuvers should be performed with care.

The alert will disappear once the Air Data Computer, Pitch Computer and Flight Protections Computer are all enabled and not faulted.

### `F/PLAN` (Flight plan)

#### `ARRIVAL ELEV DISAGREE`

Full text:
```
F/PLAN ARRIVAL ELEV DISAGREE
 G/S UNRELIABLE
 -AUTOPILOT: DO NOT USE
```

Appears when the entered arrival elevation doesn't match the factual elevation at the highest point at the entered arrival coordinates. The glide slope produced by the flight plan system will always use the entered elevation. Because of that, the glide slope is considered unreliable and should not be followed. The autopilot will follow the incorrect glide slope when in `G/S` vertical mode, so it should not be used either.

The only safe landing conditions are visual conditions where the arrival point can be seen clearly.

The alert will disappear once the correct arrival elevation has been entered, or it is impossible to determine the factual elevation.

#### `DEPART ELEV DISAGREE`

Full text: `F/PLAN DEPARTURE ELEV DISAGREE`

Appears when the entered arrival elevation doesn't match the factual elevation at the highest point at the entered arrival coordinates. The glide slope produced by the flight plan system will always use the entered elevation. Because of that, the glide slope is considered unreliable and should not be followed. The autopilot will follow the incorrect glide slope when in `G/S` vertical mode, so it should not be used either.

The only safe landing conditions are visual conditions where the arrival point can be seen clearly.

The alert will disappear once the correct arrival elevation has been entered, or it is impossible to determine the factual elevation.