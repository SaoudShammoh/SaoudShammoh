# Signals & Sensors Explorer

**UNC Charlotte ECE Outreach · Senior Design · 2026**

A visitor speaks into a microphone and sees a live waveform on one display. A second display breaks the signal into samples, maps each sample to one of eight levels and shows its three-bit code. Turning a knob changes the signal on screen.

## Hardware and demonstration

![Completed Signals & Sensors Explorer exhibit with control enclosure and operating displays at the Expo](senior-design/expo-exhibit-crop.jpg)

*Completed exhibit on the Senior Design Expo table, showing the assembled physical control box and both operating displays. Cropped from an original team Expo photograph to focus on the equipment.*

![Team's outreach exhibits at the Senior Design Expo](senior-design/expo-demonstration.png)

*Senior Design Expo: the team presents the outreach exhibits to visitors. Original team photograph shared in December 2026.*

![Raspberry Pi prototype with microphone, two displays, pushbuttons and rotary controls](senior-design/dual-display-prototype.jpg)

*November 27 bench prototype: the Raspberry Pi 5, microphone, USB speaker, dual displays, pushbuttons and rotary controls connected for testing before enclosure integration.*

![Both displays running the waveform and ADC interface](senior-design/operating-displays.jpg)

*The two displays running side by side: waveform on the left, sampling, quantization and binary encoding on the right.*

## Electrical wiring and assembly

![Original system wiring diagram from November 2026 Senior Design Expo poster](senior-design/system-wiring.png)

*Original Cirkit Designer system wiring schematic from the November 24 Senior Design Expo poster. Shows power and peripheral connections for the Raspberry Pi, microphone, speaker and displays.*

![Original GPIO control wiring diagram from November 2026 Expo poster](senior-design/gpio-wiring.png)

*Original Cirkit Designer GPIO schematic from the November 24 Expo poster: four arcade buttons, two rotary encoders and the rocker switch for filter ON/OFF. The December 4 event guide confirms this control configuration and explicitly notes there is no separate power switch. These are presentation-stage wiring schematics, not a certified as-built pinout.*

| Raspberry Pi connections | Enclosure fit check |
| --- | --- |
| ![Raspberry Pi with connected GPIO and cables](senior-design/raspberry-pi-gpio.jpg) | ![Caliper measurement at the Raspberry Pi enclosure](senior-design/enclosure-clearance.jpg) |
| GPIO and peripheral connections during prototype assembly. | Checking clearance on the enclosure before final integration. |

## Prototype testing

![Testing the physical controls with both displays operating](senior-design/control-test.jpg)

*Still from the November 27 original prototype test video, showing a physical control being operated with both displays running.*

## Sampling and quantization

![Diagram of four quantized levels and their three-bit codes](adc.png)

*Illustration reconstructed for this portfolio from four samples displayed in the prototype’s simulated-input mode while the USB microphone was disconnected.*

The first four codes shown are **011, 100, 011 and 011**. Reading them as unsigned binary gives levels **3, 4, 3 and 3**. The transition from level 3 to level 4 changes all three displayed bits.

## My contributions

- Simulated an Arduino ADC display concept with LED-bar and binary output modes.
- Co-designed the Raspberry Pi 5 audio and control interfaces and developed and labeled system and GPIO wiring diagrams in Cirkit Designer with a teammate.
- Compared component options, updated the bill of materials, reviewed purchasing requirements with the faculty mentor and measured clearance for the HDMI connection, SD card and switch.
- Investigated audio clipping and display lag, helped move the interface from Tkinter to Qt and tested recording and playback on the prototype.

## Quantization display

When a sample was close to its quantized level, the two markers could overlap. We separated the original and quantized points horizontally and connected them with a thin line. That kept the vertical positions accurate while making small differences visible.

The eight levels illustrate quantization for visitors. The microphone’s native resolution is a separate specification.

## Activity 1 — Processor mailbox demonstration

The team also developed a physical processor demonstration using mailboxes and a tablet to illustrate how a CPU fetches instructions and updates registers. Juan led the activity design, with mechanical design and construction contributions from other teammates. My role was supporting fabrication and assembly: I helped cut wood, build the trolley, attach components and mount the mailboxes. I also contributed to early design discussions, including checking mailbox dimensions for LCD sizing, and participated in the team’s weekly discussions across both semesters.

| Trolley during construction | Mailboxes mounted on the trolley |
| --- | --- |
| ![Wooden trolley during construction](senior-design/mailbox-trolley-build.jpg) | ![Mailboxes mounted on a wooden wheeled trolley](senior-design/mounted-mailboxes.jpg) |

*Original team photos from October 16 and November 27, respectively; the photos document team construction rather than individual design ownership.*

[All projects](README.md)

