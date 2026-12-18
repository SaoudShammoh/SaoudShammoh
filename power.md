# Three-phase power and transformer testing

**Electrical Energy Conversion Lab · Fall 2025 · Eight experiments**

In the energy conversion lab, we configured balanced and unbalanced wye and delta loads and measured line and phase quantities. I documented and compared the results with circuit calculations, including individual phase wattmeter readings and the two-wattmeter method.

## Transformer-bank connections

The primary line voltage ranged from 119 to 120 V across the five tests. The measured secondary line voltage changed by a factor of **3.04** between wye–delta and delta–wye.

![Measured line voltages for five bank connections](banks.png)

*Plot reconstructed from the original measurements in Table 8-1 of the lab report.*

| Connection | Primary (V) | Secondary (V) | Line ratio | Expected relationship |
| --- | ---: | ---: | ---: | ---: |
| Wye–wye | 119.0 | 54.57 | 2.181 | a |
| Wye–delta | 119.9 | 31.30 | 3.831 | √3 × a |
| Delta–wye | 120.0 | 95.07 | 1.262 | a / √3 |
| Delta–delta | 120.0 | 54.90 | 2.186 | a |
| Open delta | 120.0 | 54.85 | 2.188 | a |

*Source: my ECGR 3142L lab report, Experiment 8, Table 8-1. Line ratios were calculated for this portfolio by dividing primary by secondary line voltage. The symbol a represents the primary-to-secondary turns ratio of one transformer.*

A wye winding sees line voltage divided by √3. A delta winding sees the full line voltage. Swapping the two changes the secondary line voltage by a theoretical factor of three at equal input. The measured factor (95.07/31.30 = 3.037) was about 1.24% above that prediction.

The open-delta bank produced almost the same voltage as delta–delta with one fewer transformer. These readings establish the voltage relationship. Comparing load capacity would require current and thermal limits as well.

## Autotransformer test

In the step-up test, the recorded voltages were 70.25 V output and 26.05 V input, a ratio of **2.70** against an ideal **3.14**. The measured ratio was about 14% below the ideal calculation. A follow-up test could compare no-load and loaded readings for the same winding connection at constant source voltage.

## Polarity and loss tests

The experiments included polarity checks and loaded and unloaded operation. In the open-circuit test, the small no-load current makes winding losses relatively small, so input power approximates core loss. In the short-circuit test, the reduced applied voltage keeps core loss small, so input power mainly reflects winding loss at the test current.

[All projects](README.md)
