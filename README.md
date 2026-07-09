# CMOS Differential Amplifier Design and Analysis

## Project Overview

This project presents the design, simulation, and performance analysis of a **CMOS Differential Amplifier** using **Cadence Virtuoso**. The differential amplifier is one of the most fundamental building blocks in analog integrated circuit design and is widely used in Operational Amplifiers (Op-Amps), comparators, instrumentation amplifiers, and analog front-end circuits.

The objective of this project is to design a two-stage CMOS differential amplifier and evaluate its performance through AC and transient simulations.

---

# Objectives

- Design a CMOS Differential Amplifier.
- Perform AC analysis to determine gain and phase characteristics.
- Measure the output gain in dB.
- Observe the transient response of the circuit.
- Study the effect of transistor sizing (especially channel length) on transconductance (gm).

---

# Software Used

- Cadence Virtuoso
- Spectre Simulator
- ADE Explorer

---

# Theory

A Differential Amplifier amplifies the voltage difference between two input signals while rejecting any signal that is common to both inputs (Common Mode Signal).



The amplifier provides

- High Differential Gain
- High Input Impedance
- Good Common Mode Rejection
- Low Noise
- Stable Operation

---

# Circuit Description

The designed circuit consists of

- NMOS Differential Pair
- PMOS Active Load
- Current Mirror Biasing
- Tail Current Source
- Output Stage

The PMOS transistors act as active loads, improving the gain, while the current source maintains a constant bias current through the differential pair.

---

# Simulation Results

---

## Figure 1 – Differential Amplifier Schematic

**Image Name**



### Explanation

This figure shows the complete CMOS Differential Amplifier designed in Cadence Virtuoso.

The schematic includes

- Differential NMOS input transistors
- PMOS active load
- Bias current source
- Output node
- Input terminals
- Power supply connections

### Observation

- The differential pair converts the input voltage difference into current.
- The PMOS current mirror converts this current into voltage.
- Proper transistor matching is essential for high gain and good Common Mode Rejection Ratio (CMRR).

---

## Figure 2 – Gain and Phase Response

**Image Name**



### Explanation

This graph shows the AC analysis of the amplifier.

The plot contains

- Magnitude (Gain)
- Phase Response

between

```
Output
↓

in_n
```

### Observation

At low frequencies,

- Gain remains almost constant.
- Phase remains close to its initial value.

As frequency increases,

- Gain begins to decrease.
- Phase shifts gradually.

This behavior occurs because parasitic capacitances inside MOSFETs introduce poles into the amplifier.

The graph therefore demonstrates the amplifier bandwidth.

---

## Figure 3 – Output Gain (20log)



### Explanation


```
20log10(Vout)
```

which is the voltage gain expressed in decibels (dB).

The graph indicates

- High gain at lower frequencies.
- Gain remains almost flat in the passband.
- Gain decreases rapidly after the cutoff frequency.

### Observation

The flat portion of the graph represents the usable operating region of the amplifier.

The downward slope indicates

- Bandwidth limitation
- Frequency roll-off
- Reduced amplification at high frequencies

This is the expected behavior of practical CMOS amplifiers.

---






# Overall Analysis

The designed CMOS Differential Amplifier demonstrates

✔ Proper differential operation

✔ Stable transient response

✔ High gain at low frequencies

✔ Expected frequency roll-off

✔ Correct phase variation

✔ Successful AC analysis

✔ Proper transistor biasing

The simulation verifies that the amplifier behaves as expected for analog signal amplification.

---

# Advantages

- High Differential Gain
- Good Linearity
- High Input Impedance
- Low Power Consumption
- Suitable for Analog IC Design
- Excellent Noise Performance

---

# Applications

- Operational Amplifiers
- Instrumentation Amplifiers
- Analog Front-End Circuits
- Comparators
- ADC Input Stages
- Communication Systems
- Sensor Interfaces
- Biomedical Electronics

---

# Future Improvements

The design can be further improved by

- Increasing DC Gain
- Improving Phase Margin
- Enhancing CMRR
- Increasing Gain Bandwidth Product
- Reducing Power Consumption
- Performing Noise Analysis
- Performing Monte Carlo Analysis
- Completing Layout Design
- Running Post-Layout Simulation

---



---

# Conclusion

The CMOS Differential Amplifier was successfully designed and simulated using Cadence Virtuoso. The AC and transient analyses confirm that the amplifier provides stable operation, satisfactory voltage gain, and the expected frequency response. The study also highlights the impact of MOSFET sizing on transconductance and overall amplifier performance. This project demonstrates the fundamental principles of analog CMOS amplifier design and serves as a strong foundation for more advanced analog integrated circuits such as operational amplifiers and mixed-signal systems.

---

## Author

**Manish D**

Electronics and Communication Engineering

GitHub: *(Add your GitHub Profile Link)*

---

## License

This project is intended for educational and research purposes only.
