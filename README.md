# Angosta One · Echelis Audio

[Product page](https://www.echelisaudio.com/angosta-one) · [CAD views](https://github.com/Yruea/AngostaOne/tree/main/cad) · [Circuit boards](https://github.com/Yruea/AngostaOne/tree/main/pcb) · [Simulation code and data](https://github.com/Yruea/AngostaOne/tree/main/simulation)

Angosta One is a three-driver in-ear monitor that combines a dynamic bass driver, a balanced armature midrange driver and a piezoelectric MEMS tweeter. Our goal is to extend the upper treble while balancing all three drivers with a passive crossover.

**Version 4 is a CAD and simulation design awaiting physical testing.**

![Angosta One rotating and separating into its components](https://raw.githubusercontent.com/Yruea/AngostaOne/main/media/turntable.gif)

## Three drivers, three acoustic paths

As co-founder and design lead at [Echelis Audio](https://www.echelisaudio.com/), I designed the shell and proposed a separate sound channel for each driver after simulations showed destructive interference in a shared channel. With three bores, we could adjust the damping of one path independently of the other two. That architecture carried through four design revisions.

I also contributed to component selection for the crossover and MEMS boards. Each earpiece has to accommodate both boards, the drivers and their acoustic paths. Both V4 CAD assemblies passed interference checks with 42 parts per ear.

![Internal layout across four revisions](https://raw.githubusercontent.com/Yruea/AngostaOne/main/media/evolution.png)

| Internal assembly | Crossover and MEMS boards |
|---|---|
| ![Internal assembly](https://raw.githubusercontent.com/Yruea/AngostaOne/main/media/internals.png) | ![Printed circuit boards](https://raw.githubusercontent.com/Yruea/AngostaOne/main/media/pcb.png) |

## What the simulations predict

We compared V4 with measurements for the Sennheiser IE 200, Truthear Nova, Meze Alba, Letshuoer S12 and Moondrop Kato. The ranges reflect four V4 simulations and the spread across five commercial models.

| Metric | V4 simulation | Commercial measurements |
|---|---:|---:|
| Mean level at 15–20 kHz relative to 1 kHz | −5.7 to +1.9 dB | −10.5 to −3.3 dB |
| Error relative to Harman IE 2019 at 100 Hz–10 kHz | 2.4–3.0 dB | 1.0–2.8 dB |
| Bass error at 20–100 Hz | 2.6 dB | 0.8–2.0 dB |

![Predicted frequency response across four revisions](https://raw.githubusercontent.com/Yruea/AngostaOne/main/media/response.png)

The model predicts stronger upper treble on average, with a tradeoff in sensitivity. The passive crossover attenuates the bass and midrange drivers to match the tweeter. A damped 0.8 mm vent brought simulated bass error down from 5.4 to 2.6 dB, leaving room for further tuning. Measurements above 10 kHz are especially sensitive to the test fixture.

## Project credits

Angosta One is a joint Echelis Audio project. The renders, plots and technical resources shown here come from [my co-founder’s public project repository](https://github.com/Yruea/AngostaOne). This page presents my design contributions and our shared results.
