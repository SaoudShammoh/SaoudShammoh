# Analog amplifier testing

**Electronics · Spring 2025 · Team projects**

I co-designed and tested two amplifier stages. We selected components, calculated DC bias points and used Multisim to examine gain, impedance and frequency response before comparing results with bench measurements.

| Stage | Test frequency | Reported bench gain |
| --- | --- | --- |
| BJT common-emitter | 1 kHz | −222 V/V |
| MOSFET common-source | 7.5 kHz | 27.95 V/V in magnitude |

The common-emitter result includes the sign of the inversion. The MOSFET value gives the size of the gain. The two tests used different frequencies, so the numbers alone cannot establish which design performed better across its operating band.

## Interpreting a mismatch

The measured and simulated gains differed. My first check in a repeat test would be the DC operating point. I would then match the source and load impedances in Multisim to the bench setup and verify that the output remained below clipping across the sweep.

[All projects](README.md)
