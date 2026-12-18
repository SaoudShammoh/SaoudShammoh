# PV inverter control and DC–DC conversion

## PV inverter lab · Summer 2025

My team used MATLAB/Simulink and Embedded Coder with a TI C2000 F28379D LaunchPad. We examined switching signals and AC output on an oscilloscope.

In the open-loop experiment, sinusoidal PWM set the switching pattern. In the closed-loop experiment, the controller compared the current reference with sampled current. The closed-loop model used proportional and integral gains of 0.9 and 0.005, respectively. The team report includes oscilloscope captures of inverter output.

### Current feedback and duty cycle

![Simulink current controller with a summing junction, PI block and enable switch](pi.png)

*Our closed-loop lab report, Figure 5. The model shows proportional gain 0.9 and integral gain 0.005.*

The controller subtracts the filtered current measurement from the sinusoidal reference. The proportional term responds to the present error. The integral term accumulates persistent error. The enable switch determines whether the controller output reaches the duty-cycle calculation.

![Oscilloscope display showing a repeating yellow output waveform](scope.jpg)

*Our lab capture, Figure 9. The procedure specified a 20 V DC supply and a 5 V peak sinusoidal target. The photograph records the output shape.*

The capture shows waveform shape. Quantifying current tracking would require comparing reference and measured current amplitude and phase under the same load.

## Buck and boost analysis · Fall 2026

I worked through duty cycle, inductor current ripple, capacitor voltage ripple and averaged state-space models for DC–DC converters.

A worked example from the converter coursework: for an ideal buck converter in continuous conduction, the inductor’s average voltage over a switching period is zero. For a 48 V input and 12 V output, the ideal duty cycle is **12 / 48 = 25%**. The inductor sees +36 V during the on interval and −12 V during the off interval. The weighted average is 0.25 × 36 − 0.75 × 12 = 0 V.

[All projects](README.md)
