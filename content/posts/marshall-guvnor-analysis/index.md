---
title: Marshall The Guvnor Analysis
date: 2026-12-23
draft: false
description: Electronic analysis of the Marshall The Guvnor overdrive/distortion guitar pedal
summary: "Electronic analysis of the Marshall The Guvnor overdrive/distortion guitar pedal"
tags:
  - Marshall
  - Guvnor
  - overdrive
  - distortion
  - guitar
  - pedal
  - analysis
  - circuit
  - schematic
  - study
  - electrosmash
categories:
  - Audio Electronics
author: ElectroSmash
---
{{< katex >}}

The Guv'nor was the first guitar pedal designed by Marshall, released in 1988 and in production for 4 years. This overdrive/distortion *Made in England* effect replicates the classic tube Marshall amp sound in a compact, solid-state box featuring sustained gain with a touch of compression. There are later Guv'nor MK2 models in a different enclosure, but most people prefer the sound of the original discontinued model.

<img src="images/Marshall-guvnor-guitar-pedal.jpg" alt="Marshall Guvnor guitar pedal" style="width:75%;">

In this article, we are going to study the original design and see what makes this effect so desired.

## **Table of Contents:**

- [1. Marshall Guv'nor Schematic.](#schematic)
  - [1.1 Marshall Guv'nor Power Supply Stage.](#power-supply)
  - [1.2 Marshall Guv'nor Input Stage.](#input-stage)
  - [1.3 Marshall Guv'nor Clipping Stage.](#clipping-stage)
  - [1.4 Marshall Guv'nor Tone Control Stage.](#tone-control)
  - [1.5 Marshall Guv'nor Output Stage.](#output-stage)
- [2. Resources.](#resources)

## **1. Marshall Guv'nor Schematic.** {#schematic}

The Guv'nor circuit can be divided into 5 blocks: Input Stage, Clipping Stage, Tone Control, Output Stage, and Power Supply:

<img src="images/marshall-guvnor-schematic-parts.png" alt="Marshall Guvnor schematic parts" style="width:100%;">

The Guv'nor schematic is simple but perfectly tuned: one dual op-amp boosts the signal using the Gain knob. In the clipping stage, 2 diodes to ground hard-clip the guitar signal. This boosted and clipped waveform passes through the tone stack (with independent bass, mid, and treble potentiometers), and finally, the output stage adjusts the volume level. The original circuit has a stereo 1/4" effects loop just before the pedal's output, allowing the Guv'nor to include any pedal in its own loop (you would need a custom 1/4" *Y-cable* with tip-send and ring-return).

**Marshall The Guv'nor Circuit Layout**

The original circuit is made using two double-sided PCBs: one contains the potentiometers and core circuit, and the second one accommodates the audio/power jacks. The connection between elements is made by hand-soldered wiring. Although the enclosure and the feel of the pedal are sturdy, some parts of the pedal are famous for their fragility: the jacks (a good substitute is the Fender #0059922000 jack) and the footswitch (standard 2P2T) have a limited lifespan. Because of this factor (and discontinuation), this effect is a good candidate for DIYers.

<img src="images/marshall-guvnor-pcb-layout.jpg" alt="Marshall Guvnor PCB layout" style="width:75%;">

The first models were made in England; later boxes look the same but were made in Korea, and at the end of its production life, the pedal was made in Taiwan. The serial number plate on the battery cover should say where each box was built.

<img src="images/Marshall-Guvnor-sticker-made-in-UKKorea.jpg" alt="Marshall Guvnor sticker made in UK Korea" style="width:100%;">

### **1.1 Marshall Guv'nor Power Supply Stage.** {#power-supply}

The Power Supply Stage generates the bias voltage (+4.5V) and energy (+9V) for the circuit:

<img src="images/marshall-guvnor-power-supply-circuit.png" alt="Marshall Guvnor power supply circuit" style="width:50%;">

The Guv'nor uses a rather minimalistic power supply:

- Two **47K resistors (R13 and R14)** generate the +4.5V bias voltage for the op-amps (aka virtual ground).
- One electrolytic **capacitor C14 (10uF)** decouples the resistor junction (+4.5V), reducing noise from the supply line.

Other pedals include some extra parts, like a cap to also decouple the +9V line or a diode for reverse polarity protection. Marshall took the simple and effective path here.

### **1.2 Marshall Guv'nor Input Stage.** {#input-stage}

The first block is a TL072 op-amp in a [non-inverting topology](https://en.wikipedia.org/wiki/Operational_amplifier_applications#Non-inverting_amplifier) whose gain is adjusted by the 100K VR1 Gain potentiometer. This stage provides voltage gain, high input impedance, and signal filtering:

<img src="images/marshall-guvnor-input-stage-circuit.png" alt="Marshall Guvnor input stage circuit" style="width:75%;">

- The **2.2MΩ R1** resistor from the input to ground is an anti-pop resistor; it avoids abrupt pop sounds when the effect is engaged.
- The **9.6nF C1** input cap blocks DC and provides simple high-pass filtering. C1 and R2 create a 1st-order high-pass filter:

$$f_c = \frac{1}{2 \pi R_2 C_1} = \frac{1}{2 \times 3.14 \times 1\,\mathrm{M\Omega} \times 9.6\,\mathrm{nF}} = 16\,\mathrm{Hz}$$

With an fc = 16Hz, it blocks DC and any low-frequency parasitic oscillation.

- The non-inverting (pin 3 +) input of the op-amp is biased to +4.5V using the **R2 resistor** (1MΩ), keeping the virtual ground at +4.5V so it can amplify bipolar guitar input signals.

**Marshall Guv'nor Input Impedance Calculation.**

The input impedance is defined by the formula:

$$Z_{in} = R_1 // R_2 // Z_{in\text{ TL072 Op-Amp}}$$
$$Z_{in} = 2.2\,\mathrm{M\Omega} // 1\,\mathrm{M\Omega} // 10^{12}\,\mathrm{\Omega} = 690\,\mathrm{K\Omega}$$

690KΩ is a good input impedance, not loading the guitar pickups and preventing tone sucking (attenuation of high harmonics). As a rule of thumb, the input impedance of a pedal should be 1MΩ minimum, but 0.69MΩ is still pretty good.

Note: The 10^12 Ω input resistance value of the op-amp is taken from the [TL072 datasheet](http://www.ti.com/lit/ds/symlink/tl072.pdf).

Note: The "//" symbol means ["resistors in parallel."](https://en.wikipedia.org/wiki/Resistor#Series_and_parallel_resistors)

**Input Stage Voltage Gain.**

In a non-inverting op-amp like the one used in the Input Stage, the voltage gain is calculated as follows:

$$G_v = 1 + \frac{VR_1}{R_3}$$
$$G_{v(\text{min})} = 1 + \frac{0\,\mathrm{\Omega}}{2.2\,\mathrm{K\Omega}} = 1 \quad (0\,\mathrm{dB})$$
$$G_{v(\text{max})} = 1 + \frac{100\,\mathrm{K\Omega}}{2.2\,\mathrm{K\Omega}} = 46.45 \quad (33.3\,\mathrm{dB})$$

This 33.3 dB of gain is reasonably high and will be increased further in the next Clipping Stage.

**Input Stage Frequency Response.**

The frequency response is tailored by 3 capacitors (C1, C2, and C3), which create 3 filters:

- Two high-pass filters:
  - **Created by C1 and R2**, fc = 1 / (2 * pi * R * C) = 16Hz. This input cap removes DC content from the guitar signal and has no effect on the audio signal.
  - **Created by C3 and R3**, fc = 1 / (2 * pi * R * C) = 723Hz. This capacitor and the series resistors R3 and VR1 from the inverting (-) input to ground act as a high-pass filter. Many other guitar pedals have a cap at the same point, like the [MXR Distortion + (C3)](/posts/mxr-distortion-plus-analysis#link12), the [Tube Screamer (C3)](/posts/tube-screamer-analysis), the [Pro-Co Rat (C5, C6)](/posts/proco-rat), the [Boss DS-1 (C8)](/posts/boss-ds1-analysis), and the [MicroAmp (C3)](/posts/mxr-microamp#link2). The intention is to attenuate low frequencies that can overload the op-amp, causing instability or hum.
- One low-pass filter:
  - **Created by C2 and VR1**, fc = 1 / (2 * pi * R * C) = 13.2kHz. This 120pF cap removes harsh harmonics from hard clipping, resulting in a smoother distortion. Because VR1 is a variable potentiometer, the frequency response varies with it: at maximum gain (VR1 = 100KΩ), roll-off starts around 13.2kHz, and as gain is reduced, fc moves up in frequency. That is why the hump is more pronounced at higher gain (top part of the graph below).

<img src="images/marshall-guvnor-input-stage.png" alt="Marshall Guvnor input stage frequency response" style="width:100%;">

In the image above, the output signal voltage level is shown sweeping the Gain potentiometer. Gain goes from 0 to 33 dB as calculated before. The humped shape is common in overdrive/distortion pedals, reducing harsh high-frequency harmonics (filter at 13.2kHz) while keeping bass content from saturating the tone (filters at 723Hz and 16Hz).

### **1.3 Marshall Guv'nor Clipping Stage.** {#clipping-stage}

This block uses an op-amp (in inverting topology) to increase voltage gain after the Input Stage. Two back-to-back diodes (D1 and D2) connected to ground clip the guitar signal. This type of diode clipping (also used in the [Boss DS-1](/posts/boss-ds1-distortion-anaysis), the [RAT](/posts/proco-rat-analysis), the [Distortion+](/posts/mxr-distortion-plus-analysis), and the [Klon Centaur](/posts/klon-centaur-analysis)) adds a *hard-clip* sound with a hard knee, generating strong distortion.

<img src="images/marshall-guvnor-clipping-stage.png" alt="Marshall Guvnor clipping stage" style="width:75%;">

- **The C4 cap** is a bypass cap to eliminate DC from the previous stage. It does not affect the audio band.
- **The 2PDT footswitch** connects the D3 LED to ground when the pedal is engaged. When the pedal is OFF, the op-amp input is grounded to prevent oscillation.
- **The C5 capacitor** is redundant for the audio signal because DC is blocked by C4. However, when the pedal is off, the DPDT footswitch connects pin 6 (biased at 4.5V) to ground, so C5 prevents a DC short between +4.5V and 0V. Marshall uses a large value (100nF) so the audio signal is not affected.
- **The R6 resistor** limits current into the back-to-back diodes. 1KΩ is a standard value; other pedals include the [Pro-Co Rat (1KΩ)](/posts/proco-rat), the [Boss DS-1 (2.2KΩ)](/posts/boss-ds1-distortion-anaysis), and the [Klon Centaur (1KΩ)](/posts/klon-centaur-analysis).

**Clipping Stage Voltage Gain:**

R4 together with R5 defines the voltage gain of this op-amp:

$$G_v = -\frac{R_5}{R_4} = -\frac{680\,\mathrm{K\Omega}}{10\,\mathrm{K\Omega}} = -68 \quad (36\,\mathrm{dB})$$

In the graph below, the Clipping Stage Frequency Response is shown with different lines for the Gain potentiometer. Total gain is around 70 dB (33.3 dB from the Input Stage + 36 dB from the Clipping Stage). 70 dB is an enormousamount of gain, especially compared with pedals like the [Boss DS-1 (35dB)](/posts/boss-ds1-diistortion-analysis#transistor-booster), [Klon Centaur (40dB)](/posts/klon-centaur-analysis), [Tube Screamer (41dB)](/posts/tube-screamer-analysis#clip-stage), or [Distortion+ (46dB)](/posts/mxr-distortion-plus-analysis#link12).

This super-high 70 dB gain compensates for the next Tone Control stage, which attenuates the signal by roughly 10 to 20 dB.

<img src="images/marshall-guvnor-clipping-stage-frequency-response.png" alt="Marshall Guvnor clipping stage frequency response" style="width:100%;">

**The Marshall Guv'nor clipping diodes: Red LEDs.**

Marshall uses red LEDs in the Guv'nor. They are the most important factor in its overdrive/distortion tone. Marshall is known for using LEDs as clipping diodes in many designs: the Marshall Drivemaster and solid-state Marshall amps (MG10, MG15, MG30, MG50DFX, MG100DFX) [use 1 green and 1 red diode in the clipping stage](/posts/marshall-mg10-analysis#link4).

<img src="images/marshall-guvnor-diodes-red-led.jpg" alt="Marshall Guvnor diodes red LED" style="width:50%;">

These red LEDs have a large forward voltage (Vf = 1.8V to 2V) and *hard-saturation* behavior compared to germanium diodes (Vf = 0.3V, softer knee, [used in the MXR Distortion+](/posts/mxr-distortion-plus-analysis#link13)) or silicon diodes (Vf = 0.7V, similar hard knee, [used in the Boss DS-1](/posts/boss-ds1-analysis#op-amp)). This higher Vf adds extra headroom and output volume.

<img src="images/marshall-guvnor-clipping.png" alt="Marshall Guvnor clipping" style="width:100%;">

In the image above, the junction between the 2 diodes (D1 & D2) and the 1KΩ R6 resistor is measured. As the Gain potentiometer increases op-amp voltage gain, the signal clips with a hard-knee shape around 1.8V to 2V.

### **1.4 Marshall Guv'nor Tone Control Stage.** {#tone-control}

Unlike many other distortion/overdrive pedals, the Guv'nor includes independent controls for bass, mid, and treble:

<img src="images/marshall-guvnor-tonestack.png" alt="Marshall Guvnor tonestack" style="width:75%;">

The circuit is a variation of the classic FMV tonestack (the tone control topology used in most Fender, Marshall, and Vox amps). All these companies have many variations, and the Marshall Guv'nor uses one of them.

**Tone control Frequency Response:**

The Guv'nor tone control is highly interactive—adjusting one control affects the other two—but players got used to it and its ability to create many voicings for different amplifiers.

Below are 4 graphs showing:

1. All pots moving from 0 to 10 at the same time.
2. Mid and Treble at 50% with a **Bass** sweep.
3. Bass and Treble at 50% with a **Mid** sweep.
4. Bass and Mid at 50% with a **Treble** sweep.

Almost all variations retain a subtle Marshall mid-frequency scoop (between 1kHz and 3kHz).

<img src="images/marshall-guvnor-freq-response-all.png" alt="Marshall Guvnor frequency response all" style="width:100%;">

<img src="images/marshall-guvnor-freq-response-bass.png" alt="Marshall Guvnor frequency response bass" style="width:100%;">

<img src="images/marshall-guvnor-freq-response-mid.png" alt="Marshall Guvnor frequency response mid" style="width:100%;">

<img src="images/marshall-guvnor-freq-response-treble.png" alt="Marshall Guvnor frequency response treble" style="width:100%;">

### **1.5 Marshall Guv'nor Output Stage.** {#output-stage}

The output stage is a passive volume control. It also contains one final low-pass filter (R11 and C13) and the effects loop arrangement.

<img src="images/marshall-guvnor-output-stage.png" alt="Marshall Guvnor output stage" style="width:75%;">

- **The 100K VR5 potentiometer** bleeds part of the signal to ground to adjust pedal volume.
- **R11 and C13** create a low-pass filter with fc = 15.3kHz:

$$f_c = \frac{1}{2 \pi R_{11} C_{13}}$$

This is an unusual filter (also used in the Marshall Drive Master) because the 22K series resistor increases output impedance, which is not ideal.

**How the Loop jack works:**

- When the effect is OFF, the input jack is directly connected to the output jack, and R1 (2.2MΩ) stays connected.
- When the effect is ON with nothing connected to the loop jack, the output of the pedal (R11–C13 junction) goes to the output jack.
- When the effect is ON with pedals connected to the loop jack, the signal goes from the R11–C13 junction to the tip of the loop jack, through the external pedal chain, back to the ring of the loop jack, and finally to the output jack.
  - This requires a custom Y-cable to insert external pedals between Tip and Ring.

<img src="images/marshall-guvnor-loop-cable.jpg" alt="Marshall Guvnor loop cable" style="width:50%;">

**Output Stage Frequency Response:**

<img src="images/marshall-guvnor-vol-control.png" alt="Marshall Guvnor volume control" style="width:100%;">

In the graph above, the frequency response of the volume control rolls off above 15.3kHz due to the R11 and C13 low-pass filter, attenuating harsh high-frequency clipping harmonics near the top of the audio band.

**Marshall Guv'nor Output Impedance.**

As a rule of thumb, low output impedance (typically tens of KΩ) avoids tone sucking and interaction between pedals. It is calculated as:

$$Z_{out} = R_{11} + VR_5$$
$$Z_{out} = 22\,\mathrm{K\Omega} + 0\,\mathrm{\Omega} = 22\,\mathrm{K\Omega}$$

(Considering the ideal case where Level is set to maximum.)

## **2. Resources.** {#resources}

- [Inside Marshall's The Guv'nor with Analog Mike by Reverb.com](https://reverb.com/news/inside-marshalls-the-guvnor-with-analog-mike)
- [Teemu Kyttala Solid State Amplifiers PDF](https://www.thatraymond.com/downloads/solidstate_guitar_amplifiers_teemu_kyttala_v1.0.pdf)

My sincere appreciation to Pan and Aaron B. for your help with this analysis.

Thanks for reading; all feedback is appreciated.
