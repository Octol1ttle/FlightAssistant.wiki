# Alerts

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

### AUTO FLT (Autoflight)

#### AP OFF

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

#### A/THR OFF

Full text: `AUTO FLT A/THR OFF`

Appears when the autothrust has been disconnected because of one of the following:
* Flight protections have been lost (see alert `F/CTL PROTECT LOST`)
* The player has entered an unloaded chunk
* The Auto Flight Computer has encountered a fault (see alert `AUTO FLT SYS FAULT`)

The alert will stay until the player either re-enables the autothrust or makes a manual thrust input using the keybinds (check the Controls menu)

#### HDG CTL FAULT

Full text: `AUTO FLT HDG CTL FAULT`

Appears when the Heading Computer has encountered a fault and is no longer able to control the camera's heading. The horizontal flight director is stuck and shouldn't be followed.

The alert will disappear when the Heading Computer is reset, although it may reappear later.

#### PITCH CTL FAULT

Full text: `AUTO FLT PITCH CTL FAULT`

Appears when the Pitch Computer has encountered a fault and is no longer able to control the camera's pitch. The vertical flight director is stuck and shouldn't be followed. No automations are available while the fault is present.

The alert will disappear when the Pitch Computer is reset, although it may reappear later.

#### ROLL CTL FAULT

Full text: `AUTO FLT ROLL CTL FAULT`

Appears when the Roll Computer has encountered a fault and is no longer able to control the camera's roll. The autopilot may struggle to control the camera if the roll mod also affects flight physics.

The alert will disappear when the Roll Computer is reset, although it may reappear later.

#### SYS FAULT

Full text: `AUTO FLT SYS FAULT`

Appears when the Auto Flight Computer has encountered a fault. Autothrust and autopilot are disconnected, but flight protections are still available.

The alert will disappear when the Auto Flight Computer is reset, although it may reappear later.