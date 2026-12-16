# Three-phase power and transformer testing

**Electrical Energy Conversion Lab · Fall 2025 · Eight experiments**

I configured balanced wye and delta loads, measured line and phase quantities and compared the results with circuit calculations. I also used single- and two-wattmeter methods and examined how load imbalance affected the power measurements.

## Five connections, one set of transformers

Changing the winding connections shifted the secondary line voltage by a factor of **3.04** between wye–delta and delta–wye. I held the primary line voltage within 1 V across all five tests.

![Measured line voltages for five bank connections](banks.png)

| Connection | Primary (V) | Secondary (V) | Line ratio | Expected relationship |
| --- | ---: | ---: | ---: | ---: |
| Wye–wye | 119.0 | 54.57 | 2.181 | a |
| Wye–delta | 119.9 | 31.30 | 3.831 | √3 × a |
| Delta–wye | 120.0 | 95.07 | 1.262 | a / √3 |
| Delta–delta | 120.0 | 54.90 | 2.186 | a |
| Open delta | 120.0 | 54.85 | 2.188 | a |

*Source: my ECGR 3142L lab report, Experiment 8, Table 8-1. I recalculated each ratio as primary divided by secondary line voltage. The symbol a represents the primary-to-secondary turns ratio of one transformer.*

A wye winding sees line voltage divided by √3. A delta winding sees the full line voltage. Swapping the two changes the secondary line voltage by a theoretical factor of three at equal input. The measured factor came within about 1.3% of that prediction.

The open-delta bank produced almost the same voltage as delta–delta with one fewer transformer. These readings establish the voltage relationship. Comparing load capacity would require current and thermal limits as well.

## Autotransformer check

In the step-up test I measured 70.25 V out for 26.05 V in, a ratio of **2.70** against an ideal **3.14**. That roughly 14% shortfall was much larger than the bank comparison above. To investigate, I would measure the same winding combination at no load and under load while holding the source voltage constant.

## Separating losses

I checked polarity and compared loaded and unloaded operation. In the open-circuit test, the small no-load current makes winding losses relatively small, so input power approximates core loss. In the short-circuit test, the reduced applied voltage keeps core loss small, so input power mainly reflects winding loss at the test current.

[All projects](README.md)
