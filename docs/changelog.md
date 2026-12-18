## v1.7

- Game: Updated for Cyberpunk 2077 patch 2.51. This version only runs on patch 2.51 and needs the 2.51 versions of RED4ext (1.32), Input Loader (0.2.7) and Mod Settings (0.2.39). Driving, cruise control, the speed limiter and all settings work as in v1.6, and saved settings carry over. Stay on v1.6 for patch 2.5.

## v1.6

- Drive Modes: New *Cycle* setting for the Sport and Gentle Mode keys, so one key covers both modes. On the Sport key, each press steps to Sport, then Gentle, then back to Default (the Gentle key starts with Gentle).
- Steering: Steer-in time is now set per mode (Default, Sport and Gentle) in Advanced Steering, so a mode can build up steering faster or slower while keeping its full steering level. A changed steer-in time is back to the new default.
- Drive Modes: New defaults from in-game tuning. Default brake 70% and steering 80%, Gentle throttle 35%, brake 50% and steering 70%, and steer-in times of 0.5 s (Default), 0.3 s (Sport) and 0.7 s (Gentle). Values you already changed in Mod Settings are kept.

## v1.5

- Game: Updated for Cyberpunk 2077 patch 2.5. This version only runs on patch 2.5 and needs the 2.5 versions of RED4ext (1.31), redscript (0.5.32), Input Loader and Mod Settings. Driving, cruise control, the speed limiter and all settings work as in v1.4, and saved settings carry over. Stay on v1.4 for patch 2.31.

## v1.4

- Drive Modes: New Keep mode after leaving the car (off by default) keeps a mode left on by a toggle key when you get out, so it applies to the next car you drive, with a short reminder when you get in, like the speed limiter. Loading a save still starts with no mode on.
- Indicators: New Indicator placement in General puts the indicators first, after the game's driving hints (default, above exit vehicle), or last, below exit vehicle and other mods' hints. Other mods add driving hints of their own, and a long list runs off the edge of the screen.
- Indicators: New Hide the exit vehicle hint (off by default) drops the game's own exit vehicle hint while you drive, for one more line in a crowded hint list. The key still works, and passengers, remote control and AutoDrive keep the hint.

## v1.3

- Indicators: Cruise control, the speed limiter, and a mode left on by a toggle key now stay listed with the game's driving hints (change camera, draw weapon) for as long as they are on, each with the key that switches it off. Turn them off with Show indicators in General.
- Keys: What each of the two keys does is now a setting. A key can switch cruise control or the speed limiter on a short press, the other one on a long press of about half a second, or nothing at all, so both fit on one key and the other key is free.
- Keys: With a long press in use, that key acts when it is released, cruise control starts from the speed you had when you pressed it, and a short press switches off what the long press put on.
- Config: Cruise control on / off and Speed limiter on / off are now First key and Second key in Key Bindings, with First key does and Second key does next to them. The keys themselves and their defaults are unchanged.

## v1.2

- Speed Limiter: A new speed limiter keeps the car from going faster than a set limit. Mouse 4 switches it on at the current speed rounded up to a step of 5, or off, and set speed up and down change the limit. The throttle eases off before the limit, and the car brakes lightly downhill. Braking, the handbrake and crashes leave it on.
- Speed Limiter: Holding the Sport Mode key passes the limit, for example to overtake, and the car returns to the limit when you let go (Sport key passes the limit).
- Speed Limiter: Stays on after leaving the car by default (Stay on after leaving the car), and uses a Default limit (60) when switched on while parked.
- Speed Limiter: Only one of cruise control and the speed limiter is on at a time.
- Keys: Cruise speed up and down are now Set speed up and down, and change whichever of cruise control and the speed limiter is on. Set speed keys chooses what they start while both are off: cruise control (default), the speed limiter, or nothing.
- Config: Minimum speed moved from Cruise Control to General, because it is also the lowest speed limit.
- Fix: AutoDrive was not detected, so cruise control could switch on during AutoDrive and the Sport and Gentle keys announced modes that did nothing. The mod now stays out of AutoDrive, and the speed limiter waits until you drive again.

## v1.1

- Drive Modes: The Sport and Gentle keys can each work as Hold, Toggle (press to switch the mode on, press again to switch it off), or Tap or hold (a short tap toggles, holding flips the mode only while held without toggling), set in Key Bindings. Tap or hold is the new default. Toggling one mode on switches the other toggled mode off, and holding a key overrides a toggled mode while held.
- Fix: Switching back to the driver seat with Auto Drive Enhanced left the mod inactive until you got out of the car.

## v1.0

- Initial release.
- Drive Modes: Throttle, brake and steering each have a Default level, a Sport level while holding the Sport key (Left Shift), and a Gentle level while holding the Gentle key (Left Alt), all adjustable from 0 to 100%.
- Steering: Smooth steering eases in while you hold a direction and lets go instantly. Speed-sensitive steering reduces Default and Gentle steering at high speed.
- Cruise Control: Holds a set speed on flat roads, uphill and downhill, with speed up and down in steps of 5, resume, and a smooth speed change rate.
- Cruise Control: Accelerating overtakes and returns to the cruise speed, or adopts the new speed. Braking, the handbrake, crashes, getting stuck in traffic, scenes, AutoDrive, quickhacks and leaving the driver seat switch it off.
- Cruise Control: Speeds match the car's dashboard, the HUD speedometer, or true km/h or mph.
- Lean keys: The Sport and Gentle keys no longer lean the vehicle or reduce steering when they share the vanilla lean keys.
- Config: Every value and key binding is configurable in-game through Mod Settings and applies immediately, with optional on-screen messages, sounds and debug logging.
- Controllers: Levels apply to keyboard driving only by default, cruise control works with any input device.
