# Niti Vahan · Stage 1 simulation

**Team 2984 · e-Yantra Robotics Competition 2026–27 · IIT Bombay**

A project record for our Stage 1 simulation work on an Ackermann-steered delivery vehicle. The competition setup brought together lane perception, traffic-sign interpretation and controlled navigation in a virtual city.

| Project detail | Record |
| --- | --- |
| Entrant | Team 2984 |
| Project contributor | Deven Gaikwad, DES Pune University |
| Scope | Stage 1 simulation, with Python/OpenCV and CoppeliaSim |
| Outcome | Stage 1 participation. Team 2984 was not shortlisted for Stage 2. |
| Repository | Original case documentation and references |

## What the team worked on

- **Lane following.** Turn image inputs into a steering reference for an Ackermann vehicle in simulation.
- **Traffic and speed handling.** Read visible traffic instructions and handle transitions in motion or speed behavior.
- **Marker-guided maneuvers.** Use a visual reference and a staged approach for alignment and parking in simulation.

```mermaid
flowchart LR
  A["Camera view"] --> B["Lane, sign and marker observations"]
  B --> C["Stage-specific navigation state"]
  C --> D["Steering and speed"]
  D --> E["CoppeliaSim vehicle"]
```

The diagram summarizes the engineering workflow. [Read the technical case study](docs/case-study.md) for the task boundaries, verification status and organizer references.

## Organizer references

- [Official e-Yantra themes](https://portal.e-yantra.org/themes)
- [Official competition rules](https://portal.e-yantra.org/rules)
- [Portfolio case study](https://deven-gaikwad.vercel.app/work/nitivahan)

Challenge and simulator materials belong to their respective rights holders. This project record contains original explanatory documentation and points to the organizer for official task materials.
