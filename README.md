# arenaOS Cable Rig CAD

Parametric CAD models for arenaOS cable-suspended robot arena.

## Overview

LLM-generated parametric CAD design using [Zoo CAD](https://zoo.dev)'s KittyCAD Language (KCL). Based on Stanford ToddlerBot platform specifications.

## Components

- **frame.kcl** - 6m x 6m x 4m modular t-slot frame
- **motor_mount.kcl** - NEMA23 motor mounting plates
- **motor_nema23.kcl** - Motor models
- **hub_top.kcl** - Central cable coupling plate
- **robot_plate.kcl** - ToddlerBot mounting interface
- **spool.kcl** - Cable winch spools
- **components.kcl** - Load cells, swivels, encoders
- **tslot.kcl** - T-slot extrusion profiles
- **main.kcl** - Complete assembly

## Specs

- Arena: 6m x 6m x 4m
- Motors: 4x NEMA23 steppers
- Platform: ToddlerBot (30 DoF, $6k)
- Control: Cable-suspended aerial manipulation

## Usage

1. Open in [Zoo CAD](https://zoo.dev)
2. Load `main.kcl`
3. Parameters in `project.toml`

## Related

- [arenaOS Landing](https://arenaos-landing.vercel.app)
- [Stanford ToddlerBot Paper](https://arxiv.org/abs/2601.03607)
- [Pitch Deck](../arenaos-landing/arenaos-pitch.pdf)

## License

MIT
