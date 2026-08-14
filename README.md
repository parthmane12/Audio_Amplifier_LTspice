
# LTspice Audio Amplifier — Design, Simulation & Analysis

A four-stage analog audio amplifier implemented and simulated in **LTspice**. The project studies the signal through the complete amplifier chain and evaluates voltage gain, linearity and clipping, frequency response, load-driving capability, and Class-AB versus Class-B output-stage behavior.

## Objective

The objective of this project is to implement a multi-stage audio amplifier in LTspice and experimentally investigate its behavior using simulation data.

The project focuses on:

- measuring voltage gain and identifying the linear operating region;
- determining the frequency response and approximate bandwidth;
- evaluating output power for different load resistances; and
- comparing Class-AB and Class-B output-stage behavior around the zero crossing.

## Tools & Technologies

- **LTspice 26.0.2**
- SPICE transient analysis
- AC sweep / frequency-response analysis
- Fourier analysis
- BJT amplifier stages
- UA741 op-amp model
- TIP31A / TIP32A complementary output transistors

## Circuit Architecture

The amplifier was analyzed as four functional stages:

```text
Audio Input
    │
    ▼
┌───────────────────────┐
│ 1. Differential       │
│    Pre-Amplifier      │
└──────────┬────────────┘
           │
           ▼
┌───────────────────────┐
│ 2. Common-Emitter     │
│    Voltage Amplifier  │
└──────────┬────────────┘
           │
           ▼
┌───────────────────────┐
│ 3. Active Band-Pass   │
│    Filter             │
└──────────┬────────────┘
           │
           ▼
┌───────────────────────┐
│ 4. Class-AB Power     │
│    Amplifier          │
└──────────┬────────────┘
           │
           ▼
        Load (10 Ω)
```

The important internal nodes used during transient analysis were `V_preamp`, `V_gain`, `V_filter`, and `V_out`.

![Complete LTspice circuit](images/circuit.png)

### Nominal simulation conditions

| Parameter | Value |
|---|---:|
| Supply voltage | ±12 V |
| Nominal input frequency | 1 kHz |
| Nominal input amplitude | 10 mV peak |
| Nominal load | 10 Ω |

The simulation used the external model files `UA741.301`, `tip31a.lib`, and `tip32a.lib`.

---

# Experiments & Results

## Experiment 1 — Input Amplitude vs Output Response

### Objective

To determine the voltage gain in the small-signal region and identify the point at which the amplifier output begins to clip.

The input frequency was fixed at **1 kHz**, and only the input amplitude was changed.

### Calculation

The voltage gain was calculated from:

\[
A_v = rac{V_{out,peak}}{V_{in,peak}}
\]

For reference, the corresponding gain in decibels is:

\[
A_v(dB)=20\log_{10}(A_v)
\]

### Observation table

| No. | \(V_{in,peak}\) | \(V_{out,peak}\) | Voltage gain | Gain (dB) | Observation |
|---:|---:|---:|---:|---:|---|
| 1 | 2 mV | 0.884 V | 442.0 | 52.91 dB | Linear |
| 2 | 5 mV | 2.270 V | 454.0 | 53.14 dB | Linear |
| 3 | 10 mV | 4.513 V | 451.3 | 53.09 dB | Linear |
| 4 | 20 mV | 4.590 V | 229.5 | 47.22 dB | Clipping begins |
| 5 | 30 mV | 4.590 V | 153.0 | 43.69 dB | Clipped |
| 6 | 50 mV | 4.590 V | 91.8 | 39.26 dB | Heavily clipped |

The average gain over the first three small-signal readings is approximately **449.1 V/V**, or **53.05 dB**.

![Experiment 1: Input amplitude vs output amplitude](images/exp1_input_amplitude.png)

The LTspice waveform at higher input amplitude shows the output becoming limited at approximately **4.59 V peak**. This indicates that the amplifier has entered a nonlinear/clipping region.

---

## Experiment 2 — Frequency Response

### Objective

To investigate the variation of amplifier gain with frequency and determine the approximate lower and upper cutoff frequencies.

The input amplitude was kept at **10 mV peak** while the input frequency was varied.

### Calculation

The voltage gain in decibels is:

\[
A_v(dB)=20\log_{10}\left|rac{V_{out}}{V_{in}}ight|
\]

### Observation table

| No. | Input frequency | \(V_{out,peak}\) | Gain | Gain (dB) |
|---:|---:|---:|---:|---:|
| 1 | 20 Hz | 3.159 V | 315.9 V/V | 49.99 dB |
| 2 | 50 Hz | 3.887 V | 388.7 V/V | 51.79 dB |
| 3 | 100 Hz | 4.200 V | 420.0 V/V | 52.46 dB |
| 4 | 500 Hz | 4.470 V | 447.0 V/V | 53.01 dB |
| 5 | 1 kHz | 4.510 V | 451.0 V/V | 53.08 dB |
| 6 | 5 kHz | 4.513 V | 451.3 V/V | 53.09 dB |
| 7 | 10 kHz | 4.459 V | 445.9 V/V | 52.98 dB |
| 8 | 15 kHz | 4.320 V | 432.0 V/V | 52.71 dB |
| 9 | 20 kHz | 4.020 V | 402.0 V/V | 52.08 dB |
| 10 | 50 kHz | 1.919 V | 191.9 V/V | 45.66 dB |

Using the measured 5 kHz output as the midband maximum:

- Midband gain ≈ **53.09 dB**
- Approximate -3 dB output level ≈ **3.19 V peak**
- Approximate lower cutoff \(f_L\) ≈ **20.8 Hz**
- Approximate upper cutoff \(f_H\) ≈ **28.71 kHz**
- Approximate bandwidth ≈ **28.69 kHz**

The cutoff frequencies are estimates obtained by logarithmic interpolation between the measured points around the -3 dB level.

![Experiment 2: Frequency response](images/exp2_frequency_response.png)

The amplifier maintains nearly constant gain through the midband region, with attenuation appearing at low and high frequencies.

---

## Experiment 3 — Load Resistance vs Output Power

### Objective

To study how the output stage behaves with different load resistances and quantify the output power delivered to the load.

The input was kept at **10 mV peak, 1 kHz**, and the load resistance was varied.

### Calculations

For a sinusoidal output:

\[
V_{out,rms}=rac{V_{out,peak}}{\sqrt{2}}
\]

\[
I_{load,rms}=rac{V_{out,rms}}{R_L}
\]

\[
P_{out}=rac{V_{out,rms}^2}{R_L}
\]

### Observation table

| \(R_L\) | \(V_{out,peak}\) | \(V_{out,rms}\) | \(I_{load,rms}\) | \(P_{out}\) |
|---:|---:|---:|---:|---:|
| 4 Ω | 4.020 V | 2.843 V | 0.711 A | 2.020 W |
| 8 Ω | 4.484 V | 3.171 V | 0.396 A | 1.257 W |
| 10 Ω | 4.498 V | 3.181 V | 0.318 A | 1.012 W |
| 16 Ω | 4.520 V | 3.196 V | 0.200 A | 0.638 W |
| 32 Ω | 4.553 V | 3.219 V | 0.101 A | 0.324 W |

![Experiment 3: Load resistance vs output power](images/exp3_load_power.png)

The simulation shows that the amplifier can deliver more power to a lower-resistance load, but this requires substantially higher output current. The 4 Ω case delivered approximately **2.02 W** under the simulated condition.

---

## Experiment 4 — Class-AB vs Class-B Output Stage

### Objective

To compare the output behavior of the Class-AB output stage with a Class-B version under the same nominal input conditions and observe the effect of output transistor biasing on the zero-crossing waveform and output swing.

The Class-AB version uses diode biasing in the complementary output stage. A Class-B version was simulated by removing the intentional forward bias between the output transistor bases.

### Observation table

| Parameter | Class-AB | Class-B |
|---|---:|---:|
| \(V_{out,pp}\) | 8.0442 V | 6.7776 V |
| \(V_{out,peak}\) | 4.0221 V | 3.3888 V |
| \(V_{out,rms}\) | 2.844 V | 2.396 V |
| Output power into 10 Ω | 0.809 W | 0.574 W |
| Zero crossing | Smoother | Visible dead region |
| Crossover distortion | Lower / less visible | Clearly visible |

![Class-AB vs Class-B waveform](images/exp4_class_ab_vs_class_b.png)

The Class-B waveform shows a noticeable dead region around the zero crossing, characteristic of crossover distortion. The Class-AB configuration produces a smoother transition and a larger output swing under the recorded test condition.

### Fourier-analysis observations

The LTspice output log reported the following values for the measured internal nodes:

| Node / metric | Class-AB | Class-B |
|---|---:|---:|
| `V_gain` THD | 2.4103% | 2.4093% |
| `V_filter` THD | 6.7901% | 6.7914% |
| `V_out,pp` | 8.0442 V | 6.7776 V |

The captured Fourier output did not show a `V_out` total-THD value, so no separate output-stage THD figure is claimed here.

---

# Overall Results

| Parameter | Observed result |
|---|---:|
| Small-signal voltage gain | ~449.1 V/V |
| Small-signal voltage gain | ~53.05 dB |
| Clipping onset | ~20 mV input |
| Maximum observed output before clipping region | ~4.5 V peak |
| Midband gain | ~53.09 dB |
| Approx. lower cutoff | ~20.8 Hz |
| Approx. upper cutoff | ~28.71 kHz |
| Approx. bandwidth | ~28.69 kHz |
| Maximum measured load power | ~2.02 W at 4 Ω |
| Class-AB output \(V_{pp}\) | 8.0442 V |
| Class-B output \(V_{pp}\) | 6.7776 V |

## Conclusion

The four-stage audio amplifier was successfully implemented and simulated in LTspice. The input-amplitude experiment showed an approximately constant small-signal gain of **about 449.1 V/V (53.05 dB)** for input levels up to 10 mV peak, followed by clear output clipping as the input was increased to about 20 mV and beyond. The frequency study showed a midband gain of approximately **53.09 dB**, with an estimated useful bandwidth of roughly **20.8 Hz to 28.71 kHz** from the measured -3 dB crossings. The load study showed that the amplifier could deliver about **2.02 W to a 4 Ω load** in the simulated condition, with lower power delivered as the load resistance increased. Finally, comparison of the Class-AB and Class-B output stages showed that the Class-AB configuration produced a smoother zero-crossing waveform and larger output swing, while the Class-B configuration exhibited visible crossover distortion.

---

# Repository Structure

```text
Audio-Amplifier-LTspice/
│
├── README.md
├── Audio_Amplifier_Design.asc
├── Audio_Amplifier_Design_Class_B.asc
├── UA741.301
├── tip31a.lib
├── tip32a.lib
│
└── images/
    ├── circuit.png
    ├── exp1_input_amplitude.png
    ├── exp1_ltspice_screenshot.png
    ├── exp2_frequency_response.png
    ├── exp3_load_power.png
    └── exp4_class_ab_vs_class_b.png
```

## Future Improvements

- Optimize the bias network to extend the linear output range.
- Investigate ways to reduce distortion further through output-stage and feedback optimization.
- Measure supply power to calculate amplifier efficiency.
- Design and optimize the circuit for a specific speaker impedance and target output power.
