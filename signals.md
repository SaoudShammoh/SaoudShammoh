# Signals & Sensors Explorer

**UNC Charlotte ECE Outreach · Senior Design · 2026**

A visitor speaks into a microphone and sees a live waveform on one display. A second display breaks the signal into samples, maps each sample to one of eight levels and shows its three-bit code. Turning a knob changes the signal on screen.

## Sampling and quantization

![Diagram of four quantized levels and their three-bit codes](adc.png)

*Illustration reconstructed for this portfolio from four samples displayed in the prototype’s simulated-input mode while the USB microphone was disconnected.*

The first four codes shown are **011, 100, 011 and 011**. Reading them as unsigned binary gives levels **3, 4, 3 and 3**. The transition from level 3 to level 4 changes all three displayed bits.

## My contributions

- Simulated an Arduino ADC display concept with LED-bar and binary output modes.
- Co-designed the Raspberry Pi 5 audio and control interfaces and developed and labeled system and GPIO wiring diagrams in Cirkit Designer with a teammate.
- Compared component options, updated the bill of materials and measured clearance for the HDMI connection, SD card and power switch.
- Investigated audio clipping and display lag, helped move the interface from Tkinter to Qt and tested recording and playback on the prototype.

## Quantization display

When a sample was close to its quantized level, the two markers could overlap. We separated the original and quantized points horizontally and connected them with a thin line. That kept the vertical positions accurate while making small differences visible.

The eight levels illustrate quantization for visitors. The microphone’s native resolution is a separate specification.

[All projects](README.md)
