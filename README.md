# Niti Vahan · Stage 1 simulation

**Team 2984 · e-Yantra Robotics Competition 2026–27 · IIT Bombay**

A public case study of lane perception, traffic-sign handling and controlled navigation for an Ackermann-steered delivery vehicle in simulation.

![Original flow from a simulated camera through lane, sign and marker perception to task state and steering or speed commands](docs/figures/stage-1-workflow.svg)

| Project detail | Record |
| --- | --- |
| Entrant | Team 2984 |
| Project contributor | Deven Gaikwad, DES Pune University |
| Environment | Stage 1 simulation using Python, OpenCV and CoppeliaSim |
| Outcome | The team’s participation concluded at Stage 1. |
| Repository scope | Original technical documentation and illustrations |

## Perception and control

The simulated vehicle used different visual cues for different decisions. The control overview shows how an observation can inform a stage-specific action.

| Observation | Engineering role |
| --- | --- |
| Lane position | Establish a steering reference while following a simulated road. |
| Traffic instruction | Inform a change in behavior or speed. |
| Marker position | Provide a relative cue for alignment during a maneuver. |

## Approach, heading adjustment and alignment

[![Schematic top-down car poses illustrating approach, heading adjustment and final alignment with a reference bay](docs/figures/marker-alignment.svg)](docs/figures/marker-alignment.svg)

The blue path is a conceptual illustration. It explains the relationship between the approach, a heading adjustment and a final pose. The drawing uses schematic positions and dimensions. [Technical case study](docs/case-study.md)

## Project and organizer references

- [Portfolio case study](https://deven-gaikwad.vercel.app/work/nitivahan)
- [Official e-Yantra themes](https://portal.e-yantra.org/themes)
- [Official competition rules](https://portal.e-yantra.org/rules)

This repository contains Team 2984’s public documentation. Challenge and simulator materials belong to their respective rights holders.
