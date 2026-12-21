# Op-amp PCB design in Altium Designer

**Junior Design · Summer 2025 · ECGR 3157**

I completed a guided PCB design exercise for an inverting and a non-inverting amplifier using the LM358DT dual operational amplifier. The project covered schematic capture, component libraries, board layout and fabrication-file preparation.

## Circuit schematic

![Original Altium schematic showing two amplifier stages, signal connectors and supply decoupling capacitors](pcb-schematic.png)

*Original schematic exported from Altium Designer on August 1, 2025.*

The circuit has two amplifier channels, each with a five-pin interface header. The schematic uses six 10 kΩ resistors and 1 µF and 0.1 µF supply decoupling capacitors.

| Channel | Configuration | Ideal voltage gain |
| --- | --- | ---: |
| U1A | Non-inverting: 1 + R3/R2 | +2 V/V |
| U1B | Inverting: −R6/R4 | −1 V/V |

These gains are calculated from the schematic with ideal op-amp assumptions. Actual output swing depends on supply voltage and input operating point; the project does not provide measured amplifier performance.

## Board layout

![Original Altium PCB layout print showing routed copper, component designators and connector pads](pcb-board-layout.png)

*Original PCB layout print from the Altium project PDF, cropped to the board area.*

| Board detail | Recorded value |
| --- | --- |
| Dimensions | 1.400 × 0.670 in (35.56 × 17.02 mm) |
| Components | 11 |
| Copper layers | 2 (top and bottom) |
| Plated drill holes | 10 at nominal 0.8 mm |

*Source: Altium board information report and NC drill report, August 1, 2025. Dimensions in millimeters are converted from the original inch values.*

## Fabrication outputs and DFM check

The project archive includes top and bottom copper, solder mask, silkscreen and paste Gerber files, a board profile and an NC drill file. It also includes the native schematic, PCB and symbol/footprint libraries.

![Original FreeDFM summary reporting no DFM problems, no show stoppers and no automatically fixed problems](pcb-dfm-result.png)

*FreeDFM result saved August 4, 2025, cropped to remove browser and desktop details.*

The saved manufacturing-file check reported **zero DFM problems**, with no blocking issues and no automatic fixes. This result concerns the submitted fabrication data, not the electrical behavior of a physical circuit. The archive does not establish that the board was fabricated, assembled or bench-tested.

[All projects](README.md)
