# Signals & Sensors Explorer

**UNC Charlotte ECE Outreach · Senior Design · 2026**

A visitor speaks into a microphone and sees a live waveform on one display. A second display breaks the signal into samples, maps each sample to one of eight levels and shows its three-bit code. Turning a knob changes the signal on screen.

## From a sample to three bits

![Diagram of four quantized levels and their three-bit codes](adc.png)

*I redrew these four codes from our prototype’s simulation screen. The demo used a simulated input while the USB microphone was disconnected.*

The first four codes shown are **011, 100, 011 and 011**. Reading them as unsigned binary gives levels **3, 4, 3 and 3**. That small change makes a useful teaching example. Moving up by one level can flip all three bits.

## My contributions

- Prototyped an Arduino ADC display with LED and binary output modes.
- Co-designed the Raspberry Pi 5 audio and control interfaces and drew GPIO wiring diagrams in Cirkit Designer.
- Compared component options, updated the bill of materials and measured clearance for the HDMI connection, SD card and power switch.
- Investigated microphone peaking and display lag and helped move the interface from Tkinter to Qt.

## A display problem worth solving

When a sample was close to its quantized level, the two markers could overlap. We separated the original and quantized points horizontally and connected them with a thin line. That kept the vertical positions accurate while making small differences visible.

The eight levels illustrate quantization for visitors. The microphone’s native resolution is a separate specification.

[All projects](README.md)
