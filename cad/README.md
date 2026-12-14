# Angosta One V4 · CAD solids

[Project overview](../README.md) · [Public CAD reference](https://github.com/Yruea/AngostaOne/tree/main/cad)

**42 valid solids per ear.** Autodesk Fusion and build123d detected no interference between parts in either earpiece. The minimum clearance between the carrier and shell is 0.15 mm.

![V4 rotating and separating into its components](https://raw.githubusercontent.com/Yruea/AngostaOne/main/media/turntable.gif)

## From separate tubes to a single carrier

![Cutaway comparison of the four CAD revisions](https://raw.githubusercontent.com/Yruea/AngostaOne/main/media/evolution.png)

| Revision | Mechanical design |
|---|---|
| V1 | Three tubes connected the drivers to separate bores in the nozzle insert. |
| V2 | Acoustic dampers were added, but the 0.12 mm nozzle wall was too thin to print. |
| V3 | The nozzle wall grew to 0.5 mm and resin tabs held the drivers in place. |
| V4 | A single carrier replaced the tabs and loose tubes, with a shelf for the crossover board. The faceplate gained a damped vent. |

## V4 exploded assembly

![Exploded view of Angosta One V4](https://raw.githubusercontent.com/Yruea/AngostaOne/main/media/exploded.png)

## Inside the shell

One printed carrier positions all three drivers, routes their sound channels to the nozzle and supports the crossover board. Moving those features onto a shared carrier replaces the loose tubes used in the first design.

| Component | Design detail |
|---|---|
| Resin shell | 21 × 24 mm body with a vented faceplate |
| Nozzle | Three independent bores and 0.5 mm walls |
| Acoustic damping | Two dampers in the sound paths and one behind the 0.8 mm vent |
| Connector | Recessed 0.78 mm two-pin socket on a dedicated block |

![V4 carrier and components](https://raw.githubusercontent.com/Yruea/AngostaOne/main/media/internals.png)

### Shell in Autodesk Fusion

<img src="https://raw.githubusercontent.com/Yruea/AngostaOne/main/media/shell_fusion.png" width="440" alt="Angosta One shell in Autodesk Fusion">

These checks describe the digital assembly. Physical fit and acoustic performance still require prototype testing.

Images and design checks from the [Echelis Audio public CAD gallery](https://github.com/Yruea/AngostaOne/tree/main/cad).
