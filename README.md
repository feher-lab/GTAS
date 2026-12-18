# GTAS — Guide–Tooth Assembly Simulation

GTAS is a research tool for virtual biomechanical assembly simulation of tooth-supported dental surgical guides. It aims to evaluate whether a designed guide can be seated on a patient-specific dentition before physical manufacturing.

GTAS is design-agnostic: it accepts existing 3D models without requiring a particular dental CAD system or guide design workflow.

## Features

- STL-based input of dentition and surgical guide models.
- Incremental, displacement-driven assembly simulation.
- Elastic deformation and contact analysis using finite element methods.
- Estimation of insertion resistance, contact regions, stress and deformation.
- Assessment of seating feasibility and potential mechanical interference.

## Workflow

```text
Dentition STL + Surgical guide STL
                 |
    Define insertion direction
       and material properties
                 |
       GTAS assembly simulation
                 |
 Force–displacement | Contact | Stress
      Deformation | Seating status
```

## Input and output

| Input | Output |
| --- | --- |
| Dentition and guide STL files | Force–displacement response |
| Insertion direction | Contact regions and potential interference |
| Material properties and simulation settings | Stress, deformation and seating assessment |

The input meshes should be in a common coordinate system, use millimetres, and represent the intended final seating position.

## Scope

GTAS is intended for research and engineering evaluation. It does not design surgical guides or assess implant placement safety. It is not a clinically validated device and does not replace professional fit verification. Experimental validation is ongoing.

## License

The software license will be specified before public release.
