FlightAssistant includes an alert system to help situational awareness. Some alerts may be confusing and procedures on how to resolve them may not come to mind immediately.

*If an alert is to be resolved at a later stage or cannot be resolved, it can be hidden to avoid distraction. The default keybind for hiding the top alert is `Numpad 0`. Pressing `Numpad .` will recall the alert that was hidden last.*

Here's a list of all alerts, their meanings and procedures on resolving them:

## Regular alerts

### `STALL`
The player is in an aerodynamic stall and losing altitude. Pitch must be decreased to horizon level until the alert disappears.

### `SINKRATE`
The player is approaching the ground at a rate of descent at or higher than 10 blocks per second, and the computed impact time is at or less than 7.5 seconds. At this speed, ground contact can cause lethal damage.

### `TERRAIN AHEAD`
The player is headed towards terrain (e.g. mountains) at a high ground speed, and the computed impact time is at or less than 7.5 seconds. At this speed, ground contact can cause lethal damage.

### `PULL UP`
The computed impact time is at or less than 5 seconds. Course of action is self-explanatory.

### `TOO LOW - TERRAIN`
The player does not have enough gliding distance for the landing to succeed. Ignoring this warning *will* lead to landing short of the target unless thrust (e.g. fireworks) is used to gain more altitude. The alert's on-screen text will switch to a red color below minimums, at which point a go-around must be executed.

### `AUTOPILOT OFF`
The autopilot is currently off. The alert will flash if the autopilot was disconnected due to a fault. A special sound is played regardless of what caused the disconnection.

### `AUTO-FIREWORK OFF`
Auto-firework is currently off. The alert will flash and a short warning sound will play if auto-firework was disconnected due to a fault.

### `REACHED MINIMUMS`
The player has reached their minimum descent altitude while on approach. At this point, a decision must be made: continue landing if the target is in clear sight and reachable, or go around.

### `F/CTL ALTN LAW (PROT LOST)`
A system failure has caused a degradation in flight protections. The exact protections lost depend on which system has failed. See `General computer fault procedure`. While in Alternate Law, autoflight systems will be unavailable.

### `ELYTRA HEALTH LOW`
The player's Elytra is at or below 5% durability. An emergency landing must be performed, and the Elytra should be replaced.

### `UNLOADED CHUNK`
The chunk the player is currently in has not loaded yet. This may be caused by an unstable Internet connection or server lag.  
Procedures:
```
If terrain clearance is uncertain:
- Pitch: No lower than 10 degrees UP
- Fireworks: Use sparingly

After 5 seconds, if alert is still present:
Turn around to the nearest known loaded chunk

After 10 seconds, if alert is still present:
- Reconnect: Consider
```

### `APPROACHING VOID DAMAGE LEVEL`
The player is at or less than 8 blocks above the Void. The player must immediately apply thrust (e.g. fireworks) to avoid death.

### `REACHED VOID DAMAGE LEVEL`
The player will now receive damage from the Void. Death is now almost imminent.

### `FRWK UNSAFE (EXPLOSIVE)`
The firework stack being held will cause an explosion upon use. Such fireworks cannot be used unless the protection is disabled in the configuration screen.

### `FRWK NO RESPONSE`
The last firework activation did not receive a response from the server. This may be caused by an unstable Internet connection or server lag.  
Procedures:
```
- Fireworks: Do not use
If terrain clearance is uncertain:
- Pitch: No lower than 10 degrees UP

After 10 seconds, if alert is still present:
- Fireworks: Usage allowed
- Reconnect: Consider
```

## Computer & Indicator Fault alerts

In FlightAssistant, a bug may cause a system to fail. In this case, the system will be shut down and an alert will be displayed. Such malfunctions may lead to protections and alerts being lost or other systems being in a degraded state.

General computer fault procedure:
```
- Execute command: /flightassistant reset computers

If unsuccessful:
LAND ASAP

After landing:
- Game log: preserve
Report issue on Discord or issue tracker, attach game log
```

General indicator fault procedure:
```
- Execute command: /flightassistant reset indicators
Use Debug screen to access lost information

After landing:
- Game log: preserve
Report issue on Discord or issue tracker, attach game log
```