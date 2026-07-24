# Ćuk Converter Simulation in LTspice

This repository contains the LTspice simulation of a Ćuk DC-DC converter in both conventional (inverting) and transformer-coupled (non-inverting) configurations. The project demonstrates voltage conversion, transient response, steady-state operation, and frequency-domain analysis using FFT. Both converters are designed for a 10 V input with a duty cycle of 0.8, producing approximately -40 V and +40 V outputs, respectively.

## Features

- Conventional Ćuk converter (Inverting Output)
- Transformer-coupled Ćuk converter (Non-Inverting Output)
- LTspice simulation files
- Startup transient analysis
- Steady-state output analysis
- FFT analysis of output voltage

## Circuit Specifications

| Parameter | Value |
|-----------|------:|
| Input Voltage | 10 V |
| Duty Cycle | 0.8 |
| Switching Frequency | 100 kHz |
| L1, L2 | 10 µH |
| Coupled Inductor Ratio | 1:1 |
| Energy Transfer Capacitor (C1) | 10 µF |
| Output Capacitor (C2) | 50 µF |
| Load Resistance | 10 Ω |

## Theoretical Output Voltage

 Equation :

 ```math
Vo = -\frac{D*Vin}{1-D}
```

Where:
- \(Vo\) = output voltage (Volt)
- \(Vin\) = input voltage (Volt)
- \(D\) = duty cycle

For this simulation:

- **Vin** = 10 V
- **D** = 0.8

Therefore,

 ```math
-\frac{0.8*10}{1-0.8} = -40
```
The expected output magnitude is approximately **40 V**.

## Results

### Conventional Ćuk Converter (Inverting)

- Output Voltage ≈ -40 V
- Stable steady-state operation after startup transient

---

### Transformer-Coupled Ćuk Converter (Non-Inverting)

- Output Voltage ≈ +40 V
- Achieves positive output using a 1:1 coupled inductor

---

### FFT Analysis

The FFT of the output voltage shows the dominant switching-frequency component and higher-order harmonics, providing insight into the converter's frequency-domain characteristics. Since both converters operate with the same switching conditions and component values, the FFT response is effectively identical.

## Software Used

- LTspice XVII
