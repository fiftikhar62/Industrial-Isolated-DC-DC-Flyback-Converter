# ISO24W | Industrial Isolated DC/DC Flyback Converter

![Original PCB render](media/pcb-render.png)

A compact 24 W isolated flyback converter design developed in Altium Designer, with LTspice power-stage characterization and functional isolated voltage regulation. Based on TI PMP11047, modified for the project requirements. Hardware design revision 1.0; simulation revision 2 (fully wired). Engineering portfolio project, not a production release.

[PCB animation (Full HD MP4)](media/pcb-animation.mp4) · [Electrical schematic](docs/schematic.pdf) · [Fabrication drawing](docs/fabrication.pdf) · [Assembly drawing](docs/assembly.pdf)

## Design specifications

| Parameter | Design target |
|---|---|
| Input | 24–48 V DC |
| Output | 24 V DC, 1 A, 24 W |
| Topology | Isolated flyback, CCM design target |
| Switching frequency | 130 kHz nominal |
| Controller | TI LM5022 |
| MOSFET | BSC520N15NS3G, 150 V |
| Transformer | Würth 750315252 |
| Feedback | TL431AIDBZT + VOS617A optocoupler |
| PCB | 60.96 × 27.94 mm, 4-layer FR4, 1.6 mm nominal |
| Copper | 35 µm nominal per layer |
| Assembly | 44 electronic components, 12 bare test points, SMT/THT |
| Fabrication | 56 through vias; 76 total drill holes; proposed ENIG |

## Architecture and engineering approach

The primary LC filter feeds a peak current mode switching stage with a MOSFET, TVS/diode clamp and flyback transformer. Secondary diode rectification, RC snubber and capacitor/ferrite output filtering supply the load. A TL431 and optocoupler close the isolated feedback path to COMP. The layout separates primary and secondary copper domains, targets a nominal 4 mm isolation corridor, uses Kelvin current sensing and localized thermal copper/vias. Fabrication and assembly outputs were generated, including Gerber X2, IPC-2581, NC drill, BOM and pick-and-place data; the raw manufacturing outputs are retained privately pending review.

## LTspice functional simulation

![Full wired simulation schematic](media/ltspice-wired-schematic.png)

The final fully wired circuit was run on 13 December 2026 using LTspice 24.0.12, Alternate solver and Gear integration at 27 °C. Input 24 V, load 24 Ω, 40 ms transient; steady-state measurements over 35–40 ms.

| Metric | Simulated result |
|---|---:|
| Average output voltage | 24.2054 V |
| Output current (calculated V/R) | 1.0086 A |
| Average output power | 24.4126 W |
| Average input power | 27.7135 W |
| Power-stage efficiency | 88.0892% |
| Output ripple, peak-to-peak | 18.7186 mV |
| Peak MOSFET drain-source voltage | 63.5904 V |
| Peak sensed current, including spikes | 4.98837 A |
| TL431 feedback reference | 2.49652 V |

**Simulation scope:** functional behavioral controller and feedback models, 0.02 Ω input-inductor bypass, and simulation-specific gate resistance and component models. Efficiency excludes separately modeled supply/drive overhead. These are simulation results at one nominal operating point, not measured hardware performance or proof of regulation across 24–48 V.

### Original waveform captures

The following original LTspice captures are from the successful circuit 07 reference run. Circuit 10 reproduced the average output voltage and power, with ripple differing by only 0.067 mV.

![Startup and regulation](results/waveforms/01-output-voltage-regulation.png)

![Output ripple](results/waveforms/06-output-voltage-ripple.png)

Further traces: [Gate voltage](results/waveforms/02-mosfet-gate-source-voltage.png), [Drain voltage](results/waveforms/03-mosfet-drain-source-voltage.png), [Primary sensed current](results/waveforms/04-primary-sensed-current.png), [Secondary diode current](results/waveforms/05-secondary-diode-current.png). The primary trace is V(ISENSE)/0.1; the axis displays V but the numerical values represent A.

### Independent PWM characterization

Six duty cycles from 19.51% to 45% were simulated. At 45%, the model produced 24.313 V and 24.6301 W at 88.5087% power-stage efficiency. The uncontrolled startup reached 14.9505 A sensed peak, motivating current-controlled soft start. The manufacturer LM5022 transient model failed operating-point convergence; the behavioral alternative enabled functional evaluation. The input filter interaction remains unresolved in the original configuration.

## Repository guide

| Directory | Contents |
|---|---|
| `docs/` | Schematic, fabrication, assembly, simulation presentation and review status |
| `media/` | Original PCB image, animation and LTspice schematic capture |
| `simulation/` | Final wired and reference ASC files, symbols, behavioral model and corrected PWM sweep |
| `results/` | Original waveforms, numerical results and sweep log |

[Simulation reproduction instructions](simulation/README.md) · [Final measurements CSV](results/final-measurements.csv) · [Duty sweep CSV](results/power-stage-sweep.csv) · [Verification status](docs/verification-status.md)

## Release limitations and licensing

The archived DRC has 297 violations; the design is not DRC clean or qualified. The final named PCB and current project configuration have been received and assembled with the other native documents in the private archive. Some library links and the feedback sheet revision still require verification in Altium. See [native source review](docs/native-source-status.md). Third-party simulation models are excluded where redistribution rights have not been established. No open-source license is assigned here; the author must decide publication and licensing terms before upload. Manufacturer part names and reference design attribution do not imply endorsement. See [verification status](docs/verification-status.md).
