## Introduction

FlightAssistant offers a suite of flight protections that are aimed to prevent significant damage while still maintaining high maneuverability.

As with all other features, flight protections are configurable. All flight protections can be disabled in case they are too intrusive.

Flight protections are disabled by default if the player is invulnerable (e.g. in Creative mode).

It is possible to temporarily override flight protections with a keybind (`Left Alt` by default)

## List of flight protections

### Elytra-related

#### Automatic elytra deployment
Config screen option name: `Automatically open Elytra`

If the player is not in Creative mode, is wearing an elytra and is significantly above the ground, the elytra will be opened automatically.

### Stall protections

#### Pitch limiting
Config screen option name: `Limit pitch to prevent stalls`

Pitch is limited automatically based on the player's air speed and angle of attack to prevent stalling. The limit is represented by downwards-facing colored arrows.

#### Automatic thrust increase
Config screen option name: `Automatically increase thrust to recover from stalls`

When the player is in a deep stall, maximum thrust is applied and locked automatically.

### Void damage protections

#### Pitch limiting
Config screen option name: `Limit pitch above the void`

Pitch is limited automatically based on the player's vertical speed and their distance from void damage altitude. The limit is represented by upwards-facing colored arrows.

#### Automatic thrust increase
Config screen option name: `Automatically increase thrust to escape the void`

When the player is at or below the void damage altitude, maximum thrust is applied and locked automatically.

#### Automatic pitch increase
Config screen option name: `Automatically raise pitch to escape the void`

Depends on: `Automatically increase thrust to escape the void`

When the player is at or below the void damage altitude and maximum thrust is available, pitch is raised to begin recovery.

### Ground proximity protections

#### Sink rate

##### Pitch limiting
Config screen option name: `Limit pitch when sink rate is excessive`

When excessive sink rate is detected (alert `SINK RATE`), pitch is limited at the current position.

##### Thrust reduction
Config screen option name: `Automatically reduce thrust when sink rate is excessive`

When excessive sink rate is detected and the player starts approaching the ground (alert `PULL UP`), idle thrust is automatically set and locked.

##### Pitch increase
Config screen option name: `Automatically raise pitch to recover from excessive sink rate`

When excessive sink rate is detected and the player is dangerously close to the ground, pitch is raised rapidly to begin recovery.

#### Obstacles

##### Pitch limiting
Config screen option name: `Limit pitch when terrain is detected`

When terrain is detected nearby (alert `TERRAIN AHEAD`), pitch is limited at the current position.

##### Thrust reduction
Config screen option name: `Automatically reduce thrust when terrain is detected`

When the player starts approaching terrain (alert `PULL UP`), idle thrust is automatically set and locked.

##### Pitch increase
Config screen option name: `Automatically raise pitch to recover to escape from terrain`

When the player is dangerously close to terrain, pitch is raised rapidly to begin recovery.

### Firework protections

#### Lock explosive fireworks
Config screen option name: `Lock explosive fireworks`

When the player is holding explosive fireworks, firework activation is blocked for the hand they are held in.

#### Lock fireworks near terrain
Config screen option name: `Lock explosive fireworks`

When the player is near terrain such that they would collide with it within 3 seconds of flight, firework activation is blocked
