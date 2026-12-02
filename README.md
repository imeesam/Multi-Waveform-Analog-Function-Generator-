# Multi-Waveform Analog Function Generator

A Multisim analog-circuit project that generates square, triangular, sine, and sawtooth waveforms using operational amplifiers. The project is documented in the technical report and simulation screenshots organized under [`docs/`](docs/).

![Complete Multisim circuit](docs/images/complete-circuit.png)

## Project Structure

```text
SNS/
├── README.md
└── docs/
    ├── Multi-Waveform-Function-Generator-Report.docx
    └── images/
        ├── complete-circuit.png
        ├── combined-waveforms.png
        ├── square-wave.png
        ├── sine-wave.png
        └── sawtooth-wave.png
```

## Project Contents

- [Technical project report](docs/Multi-Waveform-Function-Generator-Report.docx) — circuit design, component values, analysis, simulated measurements, and hardware recommendations.
- [Complete circuit](docs/images/complete-circuit.png) — Multisim schematic for both generator subsystems.
- [Combined waveforms](docs/images/combined-waveforms.png) — simultaneous oscilloscope capture.
- Individual [square](docs/images/square-wave.png), [sine](docs/images/sine-wave.png), and [sawtooth](docs/images/sawtooth-wave.png) waveform captures.

The supplied project files are the report and image captures; a native Multisim schematic or simulation source file is not included.

## Design Overview

The circuit uses six 741-family operational-amplifier stages, arranged as two concurrently operating subsystems:

1. **Cascaded waveform generator:** a Schmitt-trigger relaxation oscillator generates a square wave. An active integrator derives the triangular wave, and a second active shaping/filter stage produces a sine-like output.
2. **Independent sawtooth generator:** a biased integrator and Schmitt trigger form an asymmetric relaxation oscillator with a slow ramp and fast flyback.

The report describes UA741CD devices on ±12 V rails for the cascaded generator, and 741 devices on ±9 V rails for the sawtooth subsystem.

## Reported Simulation Results

| Output | Reported frequency | Reported amplitude |
| --- | ---: | ---: |
| Square | 100 Hz | ±3.51 V (7.01 Vpp) |
| Triangle | 100 Hz | ±5.0 V (10.0 Vpp) |
| Sine | 100 Hz | ±4.46 V (8.93 Vpp) |
| Sawtooth | About 260 Hz | ±7.5 V (15.0 Vpp) |

These are simulation measurements from the report, not guaranteed physical hardware specifications.

## Waveform Captures

### Square wave

![Square wave oscilloscope capture](docs/images/square-wave.png)

### Sine wave

![Sine wave oscilloscope capture](docs/images/sine-wave.png)

### Sawtooth wave

![Sawtooth wave oscilloscope capture](docs/images/sawtooth-wave.png)

### Combined outputs

![Combined waveform oscilloscope capture](docs/images/combined-waveforms.png)

## Main Components and Controls

- UA741 / UA741CD operational amplifiers
- Resistors, capacitors, and potentiometers as itemized in the report
- ±12 V and ±9 V dual supplies in the simulated design
- `R1` adjusts the main oscillator frequency
- `R15` adjusts square-wave amplitude
- `R14` adjusts the sawtooth bias and symmetry

Refer to the report for the full bill of materials, stage descriptions, and circuit analysis.

## Physical Implementation Notes

The circuit has been documented as a Multisim simulation. Before building it physically, verify the chosen op-amp's supply limits, output swing, slew rate, and frequency response against the intended operating range. The report recommends supply decoupling, output buffering, and considering faster op-amps if higher-frequency operation is required.
