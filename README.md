# FPV-Sim

A game about flying an FPV drone through a vertical district: gothic halls at the bottom, a neon city at the top. In development since September 2026.

> **Showcase repository.** The source and the assets are private. This page shows what the game looks like and how it is built.

![Flooded subway station with a derailed train](docs/subway.jpg)

| | |
|---|---|
| ![Gothic hall with swinging blades](docs/pendulums.jpg) | ![Arcade hall](docs/arcade.jpg) |
| ![Looking up the neon well](docs/neon_well.jpg) | ![Slums over the city](docs/slums.jpg) |

## The map

The main map has 46 connected rooms. You start at the gates and the crypt, fly up through a forest of buttresses, a nave and a hall of swinging blades, and come out into the market, the arcade, the slums, the subway and the neon well. On the way there are 27 moving mechanisms, 9 hazards, 8 wind zones and 28 things to collect.

![Crypt](docs/crypt.jpg)

## How it is built

- **Physics outside the engine.** The flight model is a plain C# library with no Unity in it, stepped at a fixed 1 ms and covered by 64 automated tests. It models battery sag, motor spin-up and the loss of lift when a drone sinks into its own prop wash.
- **A real flight controller in the loop.** The game can run in lockstep with Betaflight SITL, or use its own PID controller.
- **The map comes from data.** Rooms and passages are described in data files. Python scripts and Blender turn them into geometry, colliders, mechanisms and wind.
- **Collision checks by flood fill.** A test walks every room on a 10 cm grid with a drone-sized probe and looks for holes, leaks and invisible walls. A second test rams drones into surfaces inside the game.
- **A black box.** Every flight is recorded 200 times a second: sticks, motors, position, contacts, wind. When something feels wrong, the answer is in the log.
- **Direct radio input.** A USB radio is read without the engine's smoothing, with calibration, profiles and switches. The sticks also drive the menus.
- **Wet floors that reflect.** Water and wet concrete use planar reflections: the scene is drawn a second time from a mirrored camera.

## Numbers

Measured on 27 December 2026.

| | |
|---|---|
| Frame time | about 4.3 ms median on an RTX 4060 Ti, 1600×900, PC preset, market to rooftop |
| Unity scripts | 93 files, 29,106 lines of C# |
| Physics and its tests | 27 files, 4,940 lines |
| Python tools | 140 files, 32,298 lines |
| Shaders | 20 files, 4,166 lines |
| Drones | 8, from tiny 1S whoops to a 7-inch 6S |

## Stack

`Unity 6 (URP)` `C#` `Python` `Blender` `Betaflight SITL` · runs on Linux

---

Built by [Pavlo Havras](https://github.com/pavlohavras73) · [Portfolio](https://pavlohavras73.github.io)
