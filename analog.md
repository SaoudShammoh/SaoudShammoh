# Analog amplifier testing

**Electronics · Spring 2025 · Team projects**

I co-designed and tested two amplifier stages. We selected components, calculated DC bias points and used Multisim to examine gain, impedance and frequency response before comparing results with bench measurements.

## Comparing each stage with its simulation

| Stage | Frequency | Simulated gain | Bench gain | Difference in magnitude |
| --- | ---: | ---: | ---: | ---: |
| BJT common-emitter | 1 kHz | −224 V/V | −222 V/V | −0.9% |
| MOSFET common-source | 7.5 kHz | 22.01 V/V | 27.95 V/V | +27.0% |

*Source: gain and impedance tables from our two ECGR 3131 project reports. I used simulated magnitude as the denominator for both comparisons. The MOSFET report lists magnitudes.*

![Multisim circuit with a 2N3904 transistor and probes at the source, base and output](bjt.png)

*Common-emitter simulation from our first design report. The 1 kHz source drives a 2N3904 through a coupling capacitor.*

The probes in this simulation show 20 mV peak-to-peak at the input and 4.44 V peak-to-peak at the output. That gives a magnitude of 222 V/V, slightly below the tabulated simulation value of 224 V/V. The minus sign in the table indicates inversion.

## Where I would investigate first

The MOSFET gate measured **1.65 V** against **4.95 V** in simulation. Drain current measured **2.16 mA** against **5.82 mA**. I would check the gate divider, supply and measurement reference first, then repeat the gain sweep at a matched DC operating point. The readings alone do not identify the cause.

[All projects](README.md)
