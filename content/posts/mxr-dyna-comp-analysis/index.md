---
title: MXR Dyna Comp Analysis
date: 2026-12-17
draft: false
description: Electronic analysis of the MXR Dyna Comp guitar pedal
summary: "Electronic analysis of the MXR Dyna Comp guitar pedal"
tags:
  - MXR
  - Dyna Comp
  - compressor
  - guitar
  - pedal
  - analysis
  - circuit
  - Schematic
  - Study
  - electrosmash
categories:
  - Audio Electronics
author: ElectroSmash
---
{{< katex >}}

The MXR 102 Dyna Comp is a compressor guitar pedal, released in 1972 by MXR and rapidly becoming popular because of its price and ease of use. The electronic circuit was also used as a reference design on many other compressor effects like the Ross Compressor, T-Rex CompNova, Ibanez/Maxon CP5/CP9/CP10, and boutique pedals. This model is neither the most silent nor the most hi-definition piece of gear, but it has real character and is easy to find.

<img src="images/mxr-dyna-comp-pedal.jpeg" alt="image" style="width:75%;">

This pedal produces dynamic range compression—basically smoothing out volume differences between notes, giving more body and level to weak notes so the sound does not change drastically regardless of signal level, and providing better articulation and sustain. The pedal also adds its own coloring and tone to the signal.

## **Table of Contents:**

- [1. MXR Dyna Comp Schematic.](#schematic)
  - [1.2 MXR Dyna Comp Part List / Bill of Materials.](#bom)
  - [1.3 MXR Dyna Comp PCB Layout.](#layout)
- [2. Power Supply Stage.](#power)
- [3. Input Buffer.](#input)
  - [3.1 Input Buffer Frequency Response.](#input_frequency)
- [4. The OTA Amplifier.](#OTA)
  - [4.1 The OTA Chip: CA3080.](#ca3080)
- [5. Envelope Detector Block.](#envelope)
- [6. Output Stage.](#output)
- [7. Resources.](#resources)

<img src="images/mxr-dyna-comp-circuit-electrosmash.png" alt="image" style="width:50%;">

## **1. MXR Dyna Comp Schematic.** {#schematic}

To make the circuit easier to understand, it is divided into five blocks: Input Buffer, OTA Amplifier, Envelope Detector, Output Stage, and Power Supply:

<img src="images/mxr-dyna-comp-schematic-parts.png" alt="image" style="width:100%;">

The main design idea is that the Input and Output Buffers isolate the circuit, keeping good signal integrity. The core of the circuit is the OTA amplifier, which applies higher or lower amplification to the signal. To decide the amount of amplification, the Envelope Detector measures how big or small the guitar signal is at a given moment and feeds a current proportional to the guitar level to the OTA, amplifying weak signals. The simple Power Supply provides energy and bias points to all circuit stages.

**Note:** The circuit is redrawn to make it simpler. Usually, the _Envelope Detector_ stage is represented in parallel looking like a [Long Tailed Pair or a Differential Amplifier](https://www.google.co.uk/search?q=long+tailed+pair&client=firefox-b&source=lnms&tbm=isch&sa=X&ved=0ahUKEwi046Lxk-rPAhXhB8AKHbe_BvsQ_AUICSgC&biw=1366&bih=696), which can be misleading.

### **1.2 MXR Dyna Comp Part List / Bill of Materials.** {#bom}

The parts in the design are not critical; you can use substitutes for the transistors (2N3904) or the silicon diodes (1N914). The only part that is not easy to find nowadays is the CA3080 IC.

- **C1:** 0.01uF
- **C2, C3:** 1uF
- **C4, C6, C7:** 10nF
- **C5:** 1nF
- **C8, C10, C11:** 10uF
- **C9:** 50nF
- **Q1, Q2, Q3, Q4, Q5:** 2N3904
- **D1, D2:** 1N914
- **D3:** 1N4148
- **RV1:** 500K
- **RV2:** 50K
- **Rtrimmer:** 2K
- **R1, R3, R9, R10, R14:** 10K
- **R2, R4, R6, R11, R12:** 1M
- **R5:** 470K
- **R7:** 15K
- **R8, R13:** 150K
- **R17:** 27K
- **R15:** 56K
- **R16:** 22K
- **U1:** CA3080
- **J1, J2:** Audio Jacks

### **1.3 MXR Dyna Comp PCB Layout.** {#layout}

The original MXR Script model, which is no longer available, used the classic MXR white/yellow PCB with a distinctive shape. It was a single-layer PCB with all components on one side. When Dunlop acquired MXR in 1987, the PCB was progressively redesigned using modern materials and components on a double-sided PCB with a red solder mask.

<img src="images/mxr-dyna-comp-pcb.jpg" alt="image" style="width:100%;">

## **2. Power Supply Stage.** {#power}

The Power Supply block provides a +9V supply to the circuit components and also an unusual +2.5V bias via a resistor divider (R15 and R16) to serve as a virtual ground for the CA3080 and as a bias voltage for the transistor stages:

<img src="images/mxr-dyna-comp-power-supply.png" alt="image" style="width:70%;">

- The original design does not appear to include decoupling capacitors in the power supply, though moderate-to-high-value 10uF capacitors (C10 and C11) can be added to reduce power-supply noise.
- A protection diode (D3) helps guard against reverse polarity connections. Some schematics place this diode in series and others in parallel with the 9V source; both approaches work.
- A stereo guitar input jack can act as an on/off switch by connecting the battery negative terminal to ground when a mono guitar plug is inserted.

## **3. Input Buffer.** {#input}

The Input Buffer is implemented using a basic Common Collector (Emitter Follower) transistor circuit. It provides high input impedance and unity gain to preserve signal integrity and avoid high-frequency loss (tone sucking).

<img src="images/mxr-dyna-comp-input-buffer.png" alt="image" style="width:75%;">

- The base of the transistor is biased to 2.54V through high-value resistor R2 (1MΩ).
- The input series resistor R1 (10KΩ) limits current into the transistor base, protecting Q1 against electrostatic discharge and making the pedal more robust.
- Input capacitor C1 (10nF) provides DC isolation and, together with R2 (1MΩ)—ignoring R1 since 10KΩ is much smaller than 1MΩ—and the Emitter Follower input impedance (1MΩ, calculated below), forms a high-pass filter:

$$f_c = \frac{1}{2\pi R C} = \frac{1}{2 \cdot 3.14 \cdot (1\,\mathrm{M\Omega}//1\,\mathrm{M\Omega}) \cdot 10\,\mathrm{nF}} = 31.8\,\mathrm{Hz}$$

- The buffer output is DC-isolated through capacitor C2 (1uF). Together with R4, it forms another high-pass filter:

$$f_c = \frac{1}{2\pi R C} = \frac{1}{2\pi \cdot 1\,\mathrm{uF} \cdot 1\,\mathrm{M\Omega}} = 0.15\,\mathrm{Hz}$$

This filter removes DC between stages without modifying audio levels.

**MXR Dyna Comp - Input Impedance Calculation:**

To calculate the input impedance of the Emitter Follower, the hybrid-pi model can be used for small-signal analysis. For full details, see the [Tube Screamer Input Impedance Calculation](/posts/tube-screamer-analysis#impedance), which uses a similar circuit with different component values, or use the general formula:

$$Z_{in} = R_1 + \left(R_2 // \left[r_{\pi} + (\beta + 1) \cdot R_3\right]\right)$$
$$Z_{in} = 10\,\mathrm{K\Omega} + 1\,\mathrm{M\Omega} // \left[r_{\pi} + (300 + 1) \cdot 10\,\mathrm{K\Omega}\right] \approx 1\,\mathrm{M\Omega}$$

**Note:** Here β = 300 (from the 2N5088 datasheet), and rπ is very small compared with (β + 1) · R3, so it can be neglected.

Therefore, the MXR Dyna Comp input resistance is approximately 1MΩ (dominated by biasing resistor R2), which accounts for almost all input loading and represents a high input impedance.

### **3.1 Input Buffer Frequency Response.** {#input_frequency}

The Input Stage frequency response plot shows unity gain and filtering of excess low-frequency/DC content, preserving a flat response between 20Hz and 20KHz.

<img src="images/mxr-dyna-comp-input-buffer-frequency-response.png" alt="image" style="width:100%;">

The low-frequency region is dominated by high-pass filtering that rolls off sub-audio/low harmonics while leaving the 20Hz–20KHz audio band largely untouched.

## **4. The OTA Amplifier.** {#OTA}

The OTA Amplifier is the heart of this effect. To understand its role, it helps to review how an audio compressor works:

- An audio compressor modifies the volume of the guitar signal by attenuating peaks and narrowing the dynamic range between soft and loud notes above a defined threshold (unlike distortion, which clips/squashes the waveform).

<img src="images/compressed-signal-waveform-electrosmash.png" alt="image" style="width:75%;">

The OTA applies variable gain to the guitar signal—more amplification for weak signals and less for high-level waveforms. That gain is set by the bias current at pin 5 of the CA3080, supplied by the Envelope Detector.

<img src="images/mxr-dyna-comp-ota-amplifier.png" alt="image" style="width:80%;">

- The CA3080 has a differential input that amplifies the current/voltage difference between its inverting (-) and non-inverting (+) pins.
- The 2K trimmer resistor balances the bias currents of the OTA differential inputs. Imbalances between the + and - pins can introduce noise as signal levels change. In practice, it is usually left centered.
- The bias point for the inverting and non-inverting inputs is around 4V, as illustrated below:

<img src="images/mxr-dyna-comp-ota-amplifier-bias-points.png" alt="image" style="width:100%;">

- The input resistance of the CA3080 inputs (Zin) depends on the bias current, sitting around a middle value of roughly 1MΩ.

With the simplified middle circuit, the bias at the CA3080 input (Vx) is approximately:

$$V_x = R_5 \cdot \frac{9\,\mathrm{V}}{R_5 + (R_4 // Z_{in} // Z_{in} // R_6)} \approx 3.1\,\mathrm{V}$$

**Note:** Rtrimmer is neglected because its resistance is much smaller than R4, R5, R6, or Zin. Typically, the bias point sits around 3–4V depending on the CA3080 bias current.

**CA3080 Input Filter:**

A filter on the non-inverting input—involving R7, C3 (1uF), and C4 (10nF)—creates different frequency responses at each input:

<img src="images/mxr-dyna-comp-ota-amplifier-input-signals.png" alt="image" style="width:100%;">

The blue trace (positive input) is slightly lower (~1dB) than the negative input due to bleed through Rtrimmer and R5/R6. Because the CA3080 amplifies the difference between the two inputs:

- Pin 2 (-) has a relatively flat response.
- Pin 3 (+) rolls off high frequencies due to the input filter network.

At low/mid frequencies (e.g., 300Hz), the difference is small (~1dB), whereas at high frequencies (e.g., 10KHz), the difference is larger (~4dB), producing a stronger high-frequency output:

<img src="images/mxr-dyna-comp-ota-amplifier-input-vs-outputs.png" alt="image" style="width:100%;">

Capacitor C5 (1nF) at the OTA output smooths harsh high harmonics. This is often viewed as a pre-emphasis/de-emphasis strategy to tame noise from the CA3080 while shaping the pedal's signature voice.

**MOD:** Some builders lower or remove C5 (e.g., 100pF–470pF or omitted) for a brighter, more open top end.

### **4.1 The OTA Chip: CA3080.** {#ca3080}

The OTA is built around the CA3080, originally introduced by RCA in 1969 (and later made by Intersil/Harris, now discontinued). Transconductance (gm, measured in siemens) relates differential input voltage to output current.

<img src="images/ca3080-internal-circuit-small.png" alt="image" style="width:80%;">

For full internal transistor-level details, see the Intersil application note referenced in the Resources section.

## **5. Envelope Detector Block.** {#envelope}

This block provides the control/feedback current to the OTA amplifier to drive compression:

<img src="images/mxr-dyna-comp-envelope-detector.png" alt="image" style="width:100%;">

- Q2's base is biased around 2.5V via R8.
- C5 (1nF) rounds off excessive treble at the OTA output.
- After the OTA, a common-collector phase splitter produces OUT_1 and OUT_2 with unity gain and opposite phase:

<img src="images/mxr-dyna-comp-phase-splitter.png" alt="image" style="width:75%;">

- Two parallel networks average both half-cycles into a unipolar control voltage (roughly 0V to 9V) representing signal loudness:

<img src="images/mxr-dyna-comp-ota-amp-working.gif" alt="image" style="width100%;">

In the animation, the averaged trace (blue, at C8) drops as the guitar signal (purple/green, at R11/R12) rises past roughly 1Vpp, reducing bias feedback to the OTA.

- Parallel high-pass networks (C6/R11 and C7/R12) feed clamping diodes D1 and D2, which protect the transistor base from damaging negative excursions.

**MOD:** Disconnecting C7 removes the lower half-wave detector path. Because the pedal output connects near Q2's emitter, D2 can clip the output; dropping C7 avoids that clipping at the cost of half-wave ripple on decaying low notes.

- Q4 and Q5 act as switches once their base voltage exceeds Vbe (~0.6V typical), conducting through R13 (150KΩ). Capacitor C8 (10uF) acts as a low-pass filter so the control voltage tracks the overall envelope smoothly.

**MOD:** Replacing R13 (150KΩ) with a switched or series network (e.g., 10KΩ + 150KΩ or a toggle between 150KΩ and 10KΩ) adjusts attack behavior.

## **6. Output Stage.** {#output}

The output is taken from the emitter of phase splitter Q2 to keep the parts count low:

<img src="images/mxr-dyna-comp-output-stage.png" alt="image" style="width:80%;">

- Coupling capacitor C9 (0.05uF) blocks DC and interacts with R14 and RV2 to shape the low end.
- Because R14 and RV2 interact, the exact corner frequency is not a simple fc = 1 / (2 * pi * R * C) calculation, though in practice it shifts roughly between:
  - **Minimum fc (RV2 max, 50KΩ):** ~52Hz
  - **Maximum fc (RV2 min):** ~310Hz

<img src="images/mxr-dyna-comp-output-stage-frequency-response.png" alt="image" style="width:100%;">

**MOD:** Increasing C9 from 0.05uF to 1uF gives a fuller low-end response.

## **7. Resources.** {#resources}

- [Don Tillman article on the CA3080 background.](http://www.till.com/blog/archives/2005/06/last_of_the_ota.html)
- [MXR Dyna Comp mods by JC Maillet](http://www.lynx.net/~jc/pedalsDynacomp.html)
- [Dyna/Ross Clones and Variations.](http://www.pisotones.com/Articulos/DynaMod/DynaMod.htm) [(Mirror)](assets/mxr-dyna-comp-analysis/mxr_comp_clones.pdf)

Thanks for reading; all feedback is appreciated. My sincere appreciation to Eric ([ontheroadeffects](http://ontheroadeffects.com/)), C. Chiuchiolo, and Dror S. for their support.