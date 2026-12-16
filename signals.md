# Signals & Sensors Explorer

**UNC Charlotte ECE Outreach · Senior Design · 2026**

A visitor speaks into a microphone and sees a live waveform on one display. A second display breaks the signal into samples, maps each sample to one of eight levels and shows its three-bit code. Turning a knob changes the signal on screen.

## My contributions

- Prototyped an Arduino ADC display with LED and binary output modes.
- Co-designed the Raspberry Pi 5 audio and control interfaces and drew GPIO wiring diagrams in Cirkit Designer.
- Compared component options, updated the bill of materials and measured clearance for the HDMI connection, SD card and power switch.
- Investigated microphone peaking and display lag and helped move the interface from Tkinter to Qt.

## A display problem worth solving

When a sample was close to its quantized level, the two markers could overlap. We separated the original and quantized points horizontally and connected them with a thin line. That kept the vertical positions accurate while making small differences visible.

The eight levels illustrate quantization for visitors. The microphone’s native resolution is a separate specification.

[All projects](README.md)
