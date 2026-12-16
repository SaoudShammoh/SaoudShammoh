# Three-phase power and transformer testing

**Electrical Energy Conversion Lab · Fall 2025 · Eight experiments**

I configured balanced wye and delta loads, measured line and phase quantities and compared the results with circuit calculations. I also used single- and two-wattmeter methods and examined how load imbalance affected the power measurements.

## Why the terminal voltage ratio changes

I tested five transformer-bank connections. For the four closed banks, I can predict the line-to-line voltage ratio by following one winding at a time. Let **a** be primary turns divided by secondary turns.

| Primary → secondary | Ideal primary / secondary line voltage |
| --- | --- |
| Wye → wye | a |
| Wye → delta | √3 × a |
| Delta → wye | a / √3 |
| Delta → delta | a |

The √3 factor appears because a wye winding sees line voltage divided by √3, while a delta winding sees the full line voltage. With a hypothetical 2:1 winding ratio, a wye–delta bank would give about 3.46:1 across the lines. That example is a calculation. The fifth setup I tested was open delta.

## Separating losses

I checked polarity and compared loaded and unloaded operation. In the open-circuit test, the small no-load current makes winding losses relatively small, so input power approximates core loss. In the short-circuit test, the reduced applied voltage keeps core loss small, so input power mainly reflects winding loss at the test current.

[All projects](README.md)
