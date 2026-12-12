# N₂O / ethanol bipropellant rocket engine — 600 N class

![Engine CAD](media/01-cad-chamber.jpg)

A regeneratively cooled N₂O/ethanol liquid rocket engine and its static test stand. It is the subject of my B.Eng. thesis in Aeronautical Engineering at Facultad Politécnica, Universidad Nacional de Asunción (Paraguay): a joint thesis with Enzo Agüero, directed by Dr. Adolfo Jara Céspedes. I have been developing the engine since 2023; an early version was presented at CONACES 2023 (AEM, Mexico).

**Status:** engine manufactured · thesis book complete (20 chapters, FMEA, requirements traceability) · control electronics in integration · hot-fire campaign pending funding for the test stand.

## Design point

| | |
|---|---|
| Propellants | liquid N₂O / ethanol, O/F 3.5 |
| Mass flow | 0.250 kg/s (N₂O 0.194 / ethanol 0.056) |
| Chamber pressure | 5.0 MPa nominal · 4.7–4.9 MPa expected on the stand |
| Thrust | 585 N ideal at sea level (600 N class) · 547 ± 10 N expected |
| c\* / Isp | 1530 m/s · 238.6 s sea level, 262.8 s vacuum (ideal) |
| Chamber temperature | 2850 K (NASA CEA, cross-checked with RPA within 0.2 %) |
| Geometry | chamber Ø 90 mm · throat Ø 10 mm · exit Ø 27.7 mm · ε = 7.66 · L\* = 4.19 m · parabolic bell nozzle |
| Injector | unlike impinging, 6 + 6 orifices Ø 1.5 mm · axial N₂O from a Ø 12.8 mm central port · ethanol at 50° |
| Cooling | regenerative, 16 channels 1.0 mm high behind a 2.0 mm 304 stainless wall; ethanol enters at the nozzle exit |
| Material | 304 stainless steel |

| Manufactured chamber and injector plate | Gas-side contour |
|---|---|
| ![Hardware](media/02-chamber-and-injector-plate.jpg) | ![Contour](media/05-gas-side-contour.png) |

The O/F of 3.5 is deliberately fuel-rich: it delivers 97 % of the maximum c\* while keeping enough ethanol flow to cool the chamber.

![O/F sweep](media/07-of-sweep.png)

## Injector

![Injector geometry](media/06-injector-geometry.png)

The same orifices carry the LPG/O₂ pilot flame during start-up, so the engine needs no separate igniter port. A droplet-evaporation analysis (Spalding model with convective correction) shows that the Ø 1.5 mm ethanol orifices may leave part of the fuel unburned. The thesis fixes a decision rule before the first fire: cold-flow shadowgraphy measures the spray, and if the Sauter mean diameter comes out above 260 µm, the ethanol orifices are re-machined to Ø 0.65 mm.

## Ignition

1. **LPG / O₂ pilot** through the injector's own orifices, lit by a retractable tungsten spark rod inserted through the nozzle.
2. **Staged transition** LPG/O₂ → ethanol/O₂ → ethanol/N₂O, with overlap at every crossover, so liquid propellant never enters a chamber without a confirmed flame.
3. **Flame confirmation** by 2 out of 3 signals: exhaust thermocouple, external UV detector and chamber pressure.
4. **Transient reacting CFD** of the 0–330 ms sequence in ANSYS Fluent (finite-rate/eddy-dissipation, 1.4 M cells, 50 µs time step): a spark at 1 ms blows out, a spark at 20 ms anchors, and no crossover extinguishes.

![Ignition sequence](media/10-ignition-sequence.png)

**Hard start:** the unburned mass that could over-pressurize the chamber builds up in 6–22 ms at crossover flows, while the fastest abort takes about 159 ms. The protection therefore has to be architectural (sequencing and interlocks), not a redline.

## Steady-state CFD

ANSYS Fluent 2024 R1 · poly-hexcore mesh of 1.29 M cells · non-premixed equilibrium PDF · k-ω SST. Result: chamber pressure 4.75 MPa and c\* 1508 m/s, within 1.4 % of the ideal pressure at the simulated flow.

| Static temperature | Mean mixture fraction |
|---|---|
| ![Temperature](media/08-cfd-static-temperature.jpg) | ![Mixture fraction](media/09-cfd-mixture-fraction.jpg) |

## Thermal analysis

Bartz correlation on the real contour, with CEA transport properties: **38.4 MW/m² at the throat** for a 1140 K wall.

![Heat flux](media/11-heat-flux.png)

- **Flight configuration** (bare 304, ethanol cooling): the global energy balance closes, but no coolant flow can pull 38 MW/m² through 2 mm of stainless steel. At the throat the wall passes its 1140 K service limit after about 0.44 s. The limit is the material, not the coolant.
- **Bench configuration** (adopted for the campaign): water through the 16 channels at 0.296 kg/s and 3.0 MPa, plus a 0.30 mm zirconia thermal barrier (Aremco Pyro-Paint 634-ZO) from z ≈ 55 to 107 mm. Throat metal stays at 709–1034 K, below the limit in every case.

| Thermal life, bare throat | Flight vs bench wall temperature |
|---|---|
| ![Thermal life](media/12-thermal-life.png) | ![Flight vs bench](media/13-flight-vs-bench-thermal.png) |

## Test stand (rev. E)

![Test stand](media/15-test-stand-render.png)

- **Feed:** N₂O conditioned to 10 ± 2 °C and supercharged to 8.0 MPa with N₂, so it reaches the injector subcooled; ethanol at 7.5–8.0 MPa; four propellant lines (N₂O, ethanol, LPG, O₂) plus N₂ purge and cooling water.
- **Measurement:** thrust ± 3.1 N (± 0.55 %) on a flexure-mounted carriage (86.5 Hz natural frequency, outside the chugging band); Isp ± 0.97 % and c\* ± 1.64 % (k = 2); 15 pressure and 8 temperature channels, 3 load cells, 2 flow turbines and UV flame detection.
- **Control and safety:** Teensy 4.1 data acquisition and control, a 200 m fibre link to the bunker, an 8-state firing sequence with redlines, and a spring-return pneumatic shutdown layer. Exclusion zones were sized for a 1.0 kg TNT-equivalent design case.
- **Bill of materials:** 164 components, USD 10–14 k.

![P&ID](media/14-test-stand-pid.png)

![Control state machine](media/16-control-state-machine.png)

| Pressure transducers | Bench prototype of the electronics |
|---|---|
| ![Transducers](media/17-pressure-transducers.jpg) | ![Electronics](media/20-prototype-electronics.jpg) |

More photos and figures are in [`media/`](media/).

## Tools

NASA CEA · RPA · ANSYS Fluent · SolidWorks · Python (CoolProp, Cantera) · Arduino / Teensy

## Contact

[LinkedIn](https://www.linkedin.com/in/marcosgonzalezalarcon) · macogonza24@gmail.com
