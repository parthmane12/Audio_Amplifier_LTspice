# Four-Stage Audio Amplifier (LTspice)

Design and simulation of a four-stage analog audio amplifier, with measurements of gain, clipping, load power, distortion and frequency response, and a Class-AB versus Class-B comparison. All results are from simulation (LTspice 26.0.2); no hardware was built.

## Objective

To implement a multi-stage audio amplifier in LTspice and investigate its behaviour using simulation data:

- measure voltage gain and identify the linear operating region;
- determine the frequency response and bandwidth;
- evaluate output power for different load resistances; and
- compare Class-AB and Class-B output stages.

## Tools and technologies

- LTspice 26.0.2
- Transient, AC sweep and Fourier analysis
- BC547B BJT amplifier stages
- UA741 op-amp model
- TIP31A / TIP32A complementary output transistors

## Key results (Class-AB, 10 Ω unless stated)

| Parameter | Result |
|---|---:|
| Small-signal voltage gain (AC analysis) | 52.5 dB (about 423 V/V) |
| Bandwidth (-3 dB) | 6.9 Hz to 53.8 kHz |
| 1 dB gain compression | about 11 mV peak input |
| Load power at 10 mV input | 0.82 W into 10 Ω, 1.64 W into 4 Ω |
| THD at 10 mV, 1 kHz | 7.17% |

## Circuit architecture

```text
Audio input
    |
    v
1. Differential pre-amplifier
    |  V_preamp
    v
2. Common-emitter voltage amplifier
    |  V_gain
    v
3. Active band-pass filter
    |  V_filter
    v
4. Class-AB power amplifier
    |  V_out
    v
Load (10 ohm)
```

![Class-AB schematic](Images/class_ab.png)

1. **Input and differential pre-amplifier:** a UA741 inverter produces an antiphase copy of the input, driving a BC547B differential pair.
2. **Common-emitter voltage amplifier:** BC547B with partial emitter degeneration (870 Ω unbypassed).
3. **Active band-pass filter:** UA741, unity passband gain (531 kΩ / 531 kΩ, 50 nF, 5 pF).
4. **Power stage:** TIP31A / TIP32A complementary pair, biased with two 1N4148 diodes.

### Nominal simulation conditions

| Parameter | Value |
|---|---:|
| Transistor and output stage supply | ±5 V |
| Op-amp supply | ±12 V |
| Input frequency | 1 kHz |
| Input amplitude | 10 mV peak |
| Load | 10 Ω |

External model files: `UA741.301`, `tip31a.lib`, `tip32a.lib`.

## 1. Input amplitude and clipping (1 kHz, 10 Ω)

**Objective:** find the small-signal voltage gain and the point where the output begins to clip.

$$A_v = \frac{V_{out,pp}}{V_{in,pp}} \qquad A_v(dB) = 20\log_{10}(A_v)$$

| Input (peak) | Output (pk-pk) | Gain (V/V) | Gain (dB) | Output DC | State |
|---:|---:|---:|---:|---:|---|
| 2 mV | 1.70 V | 424 | 52.55 | 0.03 V | Linear |
| 5 mV | 4.21 V | 421 | 52.49 | 0.05 V | Linear |
| 10 mV | 7.94 V | 397 | 51.97 | 0.12 V | Slight compression |
| 11 mV | 8.42 V | 383 | 51.66 | 0.11 V | Compressing |
| 12 mV | 8.64 V | 360 | 51.12 | 0.07 V | Beyond 1 dB compression |
| 20 mV | 8.91 V | 223 | 46.95 | -0.36 V | Clipped |
| 30 mV | 8.86 V | 148 | 43.39 | -0.52 V | Clipped |
| 50 mV | 8.86 V | 89 | 38.94 | -0.49 V | Clipped |

![10 mV output](Images/exp1_linear_10mV.png)
![50 mV clipped output](Images/exp1_clipped_50mV.png)

## 2. Load resistance (10 mV, 1 kHz)

**Objective:** study output-stage behaviour and output power for different loads.

$$I_{rms} = \frac{V_{rms}}{R_L} \qquad P_{out} = \frac{V_{rms}^2}{R_L} \qquad \eta = \frac{P_{out}}{P_{supply}}$$

Efficiency uses the total power from all four supplies.

| Load | Output (pk-pk) | Vrms | Irms | Load power | Supply power | Efficiency |
|---:|---:|---:|---:|---:|---:|---:|
| 4 Ω | 7.12 V | 2.560 V | 0.640 A | 1.64 W | 2.91 W | 56% |
| 8 Ω | 7.90 V | 2.851 V | 0.356 A | 1.02 W | 1.72 W | 59% |
| 10 Ω | 7.94 V | 2.866 V | 0.287 A | 0.82 W | 1.42 W | 58% |
| 16 Ω | 7.99 V | 2.887 V | 0.180 A | 0.52 W | 0.97 W | 53% |
| 32 Ω | 8.04 V | 2.909 V | 0.091 A | 0.26 W | 0.62 W | 42% |

At 4 Ω the waveform shows visible distortion (flattened positive peak and a step at zero crossing), so 1.64 W is not an undistorted power rating.

![Output for different loads](Images/exp2_load.png)

## 3. Class-AB vs Class-B (10 mV, 1 kHz, 10 Ω)

**Objective:** observe the effect of output transistor biasing on the waveform, output swing and distortion.

The Class-B version removes the two bias diodes and joins the output transistor bases.

| Parameter | Class-AB | Class-B |
|---|---:|---:|
| Output (pk-pk) | 7.94 V | 6.68 V |
| Voltage gain | 397 V/V | 334 V/V |
| Load power | 0.82 W | 0.54 W |
| Supply power | 1.42 W | 1.12 W |
| Efficiency | 58% | 48% |
| Output THD | 7.17% | 11.18% |

![Class-AB output](Images/exp3_class_ab.png)
![Class-B schematic](Images/class_b.png)
![Class-B output](Images/exp3_class_b.png)

Class-B has stronger odd harmonics, consistent with crossover distortion.

**Where distortion arises (Class-AB):** THD is already 7.17% after the common-emitter stage and 7.17% after the filter and at the output, dominated by the 2nd harmonic. The early gain stages are therefore the main source.

## 4. Frequency response (AC analysis, 10 Ω)

**Objective:** find how gain varies with frequency and determine the cutoff frequencies (-3 dB from peak gain).

Peak gain 52.52 dB; lower cutoff 6.9 Hz; upper cutoff 53.8 kHz. AC analysis is a small-signal result and does not show clipping.

| Frequency | Gain (V/V) | Gain (dB) |
|---:|---:|---:|
| 20 Hz | 402 | 52.09 |
| 50 Hz | 419 | 52.45 |
| 100 Hz | 422 | 52.51 |
| 500 Hz | 423 | 52.52 |
| 1 kHz | 423 | 52.52 |
| 5 kHz | 421 | 52.49 |
| 10 kHz | 416 | 52.38 |
| 15 kHz | 407 | 52.20 |
| 20 kHz | 396 | 51.96 |
| 50 kHz | 310 | 49.82 |

![Frequency response](Images/exp4_frequency.png)

## Conclusion

The four-stage amplifier was implemented and simulated in LTspice. It has a small-signal gain of about 423 V/V (52.5 dB) and a bandwidth of 6.9 Hz to 53.8 kHz, with 1 dB compression at about 11 mV input. It delivered 1.64 W into 4 Ω at 10 mV input. Compared with Class-B, Class-AB biasing gave a larger output swing and lower THD (7.17% against 11.18%).

## Repository structure

```text
Audio_Amplifier_LTspice/
├── README.md
├── Images/
└── LTspice Files/
    ├── Audio_Amplifier_Design_Class_AB.asc
    ├── Audio_Amplifier_Design_Class_B.asc
    ├── UA741.301
    ├── tip31a.lib
    └── tip32a.lib
```

## Running the simulation

1. Keep the `.asc`, `UA741.301`, `tip31a.lib` and `tip32a.lib` files in one folder.
2. Open the schematic in LTspice. Enable one analysis at a time (`.tran` or `.ac`); comment out the other.
3. Transient runs use `.tran 0 1.5 1 2u`, recording after 1 s so the coupling capacitors can settle.
4. Press Ctrl+L to view measurements.

## Limitations and future work

- Reduce distortion in the early stages, for example with overall negative feedback.
- Reduce the DC voltage across the load (0.12 V at 10 mV input).
- Investigate the LTspice "floating node" warning.
- Add thermal stabilisation (emitter resistors) to the output stage.
- Validate the design in hardware.
