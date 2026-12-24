---
title: MXR Distortion + Analysis
date: 2026-12-24
draft: false
description: Electronic analysis of the MXR Distortion + guitar pedal
summary: Electronic analysis of the MXR Distortion + guitar pedal
tags:
  - MXR
  - distortion
  - plus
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

The M-104 MXR Distortion + (aka Distortion Plus or D+) is a distortion guitar pedal designed by MXR and released between 1978 and 1979. The original stompbox did not have an external power jack or indicator LED. Jim Dunlop bought the MXR licensing rights and currently manufactures reissues of this classic MXR distortion effect (with a power jack and an LED).

<img src="images/distortion_plus_guitar_pedal.jpg" alt="mxr distortion plus guitar pedal" style="width:50%;">

The MXR Distortion + uses germanium diodes and its sound could be defined as a mild fuzzy distortion, like all of the 70's rock and 80's metal recordings that made this iconic pedal famous. The design of this circuit was reliable and used later on as a starting point for the [M-133 MicroAmp](/posts/mxr-microamp-analysis) which is, in fact, an _un-distorted_ redesign of this (previous) M-104 MXR Distortion+ pedal.

## **Table of Contents:**

- [1. MXR Distortion + Schematic.](#link1)
  - [1.1 The Power Supply Stage.](#link11)
  - [1.2 Op-Amp Amplifier Stage.](#link12)
  - [1.3 Clipping Stage.](#link13)
- [2. MXR Distortion + Frequency Response.](#link2)
- [3. MXR Distortion + Sound Signature.](#link3)
- [4. Resources.](#link4)

## **1. MXR Distortion + Schematic.** {#link1}

The MXR Distortion + circuit can be divided into three blocks: Op-Amp Stage, Clipping Stage, and Power Supply:

<img src="images/mxr_distortion_schematic_parts.png" alt="mxr distortion schematic parts" style="width:100%;">

The simple and reliable design uses only 1 operational amplifier and a pair of germanium diodes in order to create a distortion effect that boosts the guitar signal up to 46dB, with a simple mid-hump frequency response and using only two potentiometers: Output (output level) and Distortion (op-amp gain). It does not feature a Tone control.

**MXR Distortion + Circuit Layout**

The original circuit is built on a single-layer cream-colored PCB; this PCB material was extensively used by MXR. All the components are placed on one side of the PCB that contains the inspiring text "_hand built by guitar players_". The jacks and potentiometers are hand-soldered to the board, which makes it quite labor-intensive during production. When Dunlop took over MXR, the PCB was redesigned using a more modern approach to the board: the power connector, LED, jacks, and potentiometers are directly mounted on the PCB, making it easier/cheaper to be mass-produced.

<img src="images/MXR_Distortion_PCB.jpg" alt="MXR Distortion PCB" style="width:100%;">

**The MXR Distortion + Operational Amplifier: The 741**

The 741 is a bipolar op-amp sourced by many manufacturers, designed in 1968 by David Fullagar at Fairchild Semiconductor after Bob Widlar's LM301 integrated circuit design.

The arrival of the LM741 was a considerable relief; it was the first really practical op-amp, and it was suddenly possible to build complex circuitry with a good chance of it being stable, doing what it should do, and not blowing up at the first shadow of an excuse. The LM741 worked reliably; the snag with using it for audio was the leisurely slew rate of 0.5 V/µs, which made full output at 20 kHz impossible.

<img src="images/lm741.jpg" alt="lm741" style="width:25%;">

The noise in this part is pretty high (there are no noise specifications in the datasheet), and the slew rate is slow (0.5 V/µs) which cannot cope with the audio band (up to 20KHz), but this is not necessarily a bad thing. Other mythic op-amps like the [LM308 used in the Pro-Co Rat](/posts/proco-rat-analysis#link33) are even slower (0.3 V/µs) and seem to contribute in a positive way to the distorted sound. To put it in context, other modern bipolar op-amps like the 4558 have a slew rate of 1.7 V/µs (3 times faster than the 741).

In the Distortion +, different flavors of the 741 were used during its life: the **LM741CN** operational amplifier that was later changed to a **UA741CP** and many others (JRC741, LM741, etc.). Players seem to tell a difference between the old original op-amps and the new models. As usual, the vintage impossible-to-find ones are the best rated because they seem to give a thicker/smoother distortion.

### **1.1 The Power Supply Stage.** {#link11}

The Power Supply Stage provides bias voltage and energy to the circuit:

<img src="images/mxr_distortion_power_supply.png" alt="mxr distortion power supply" style="width:40%;">

The curious thing in this stage is the high-value resistors used for the resistor divider. 1MΩ is a rather high value (similar pedals use 100KΩ or 47KΩ for the same operation):

- This factor will reduce the power consumption of the pedal.
- The virtual ground created (+4.5V) will have a 1M//1M = 500KΩ impedance to ground. This will help to increase the input impedance of the circuit.
- The resistors junction (+4.5V) is decoupled to ground with an electrolytic capacitor C6 (1uF) which removes all ripple from the supply voltage.

### **1.2 Op-Amp Amplifier Stage.** {#link12}

The core of the circuit is this non-inverting op-amp which provides high input impedance, voltage gain, and signal filtering:

<img src="images/mxr_distortion_op-amp_stage.png" alt="mxr distortion op amp stage" style="width:80%;">

The op-amp is configured in a _classic_ [non-inverting topology](https://en.wikipedia.org/wiki/Operational_amplifier_applications#Non-inverting_amplifier); the resistors R3, R4, and the pot RV set the voltage gain as will be seen in the Voltage Gain Section. Several capacitors (C1, C2, C3, and C4) filter the guitar signal as explained in the Frequency Response Section.

- The 1nF input cap to ground (C1) avoids RF noise going into the circuit; it also helps with ESD discharges.
- The (+) input of the op-amp (pin 3) is biased to 4.5V through the R2 resistor (1MΩ), keeping the virtual ground at 4.5V and being able to amplify bipolar guitar input signals. Usually, the value of this R2 resistor is 10x bigger than the resistor that creates the virtual ground (R6 and R7). In this case, the rule is not applied, but the low input current of the op-amp makes the voltage on pin 3 pretty close to 4.5V. When using an op-amp with higher bias current/lower input impedance, the voltage on pin 3 could be lower than expected.

**MXR Distortion + Input Impedance.**

The input impedance is defined by the formula:

$$Z_{in} = R_1 + (R_2 // Z_{in\text{ Op-Amp}}) + Z_{\text{Virtual Ground}}$$

$$Z_{in} = 10\,\mathrm{K\Omega} + (1\,\mathrm{M\Omega} // 2\,\mathrm{M\Omega}) + 500\,\mathrm{K\Omega} = 1176\,\mathrm{K\Omega}$$

1.17MΩ is a good input impedance, not loading the guitar pickups and preventing tone sucking.

- As a rule of thumb, the input impedance of a pedal should be 1MΩ minimum.
- The Virtual Ground impedance (ZVirtual Ground) is defined by R6 and R7 (ZVirtual Ground = 1MΩ//1MΩ). The fact that very high-value resistors are used to create the virtual ground (+4.5V) helps to increase the general input impedance of the pedal.

**MXR Distortion + Voltage Gain.**

The voltage gain is defined by the non-inverting operational amplifier and calculated as follows:

$$G_v = 1 + \frac{R_4}{R_3 + R_V}$$

$$G_{v(\min)} = 1 + \frac{1\,\mathrm{M\Omega}}{4.7\,\mathrm{K\Omega} + 1\,\mathrm{M\Omega}} = 1.5\text{ (3.5 dB)}$$

$$G_{v(\max)} = 1 + \frac{1\,\mathrm{M\Omega}}{4.7\,\mathrm{K\Omega} + 0\,\mathrm{\Omega}} = 213\text{ (46.5 dB)}$$

46.5 dB is a big amount of gain. Other distortion guitar pedals have similar numbers: [Klon Centaur (40dB)](/posts/klon-centaur-analysis), [Boss DS-1 (35dB)](/posts/boss-ds1-analysis#transistor-booster), or [Tube Screamer (41dB)](/tposts/ube-screamer-analysis#clip-stage), but the Distortion + is still the highest one.

This big amount of gain may lead us to think that the op-amp power supply rails may clip the guitar signal. But the 2 diodes (D1 and D2) explained in the next section will limit and clip the guitar waveform when it reaches 700~800mVpp and before the power supply rails get into the mix.

<img src="images/mxr_distortion_plus_op_amp_gain.png" alt="mxr distortion plus op amp gain" style="width:100%;">

In the image above, the output signal voltage level is shown sweeping the volume potentiometer. The gain goes from 3.5 to 46.5dB as calculated before. The humpy shape of the graph is explained in the Frequency Response section.

### **1.3 Clipping Stage.** {#link13}

The last stage is the clipping stage that contains two back-to-back diodes (D1 and D2) connected to ground. This type of topology adds a _hard clip_ distortion, making the audio signal clip with a hard knee which creates a strong distortion.

<img src="images/mxr_distortion_clippling_stage.png" alt="mxr distortion clipping stage" style="width:80%;">

- **The R5 resistor** is needed to limit the amount of current into the diodes; 10KΩ is a pretty standard value. Other pedals like the [Boss DS-1 use 2.2KΩ](/posts/boss-ds1-analysis), the [Pro-Co Rat uses 1KΩ](/posts/proco-rat-analysis), and the [Klon Centaur uses 1KΩ](posts/klon-centaur-analysis/images/Klon-Centaur-Schematic-Parts.png).
- **The RV-Output 10K potentiometer** controls the output volume using a 10K potentiometer which bleeds part of the input signal to ground.

**The MXR Distortion + Diodes: The 1N270 Germanium**

The 1N270 are the germanium diodes used in the MXR Distortion +. They are the most important factor for the distortion sound signature. People also try other popular germanium diodes, like the 1N34A ([used in the Klon Centaur](/posts/klon-centaur-analysis#germanium_diodes)) or the 1N60. They all sound subtly different.

<img src="images/germanium_diodes.jpg" alt="germanium diodes" style="width:50%;">

These germanium diodes have a small forward voltage (Vf = 0.3 to 0.45V) and a _soft-saturation_ behavior compared to modern silicon diodes (Vf = 0.7V). This low Vf adds extra compression to the distorted guitar signal.

<img src="images/mxr_distortion_plus_clipping_stage_waveform.png" alt="mxr distortion plus clipping stage waveform" style="width:100%;">

**The 1nF C5 Capacitor:**

The 1nF C5 cap placed in parallel with D1 and D2 is used to filter out the harsh high harmonics. The resistor R5 and C5 form a low-pass filter with fc = 1/(2 × π × R5 × C5) = 15.9KHz that mellows the severe clipping applied by the diodes. This kind of cap is used in many other similar pedals like the [Boss DS-1](/posts/boss-ds1-analysis) (using a 2K2 resistor and a 10nF cap) and the [Pro-Co RAT](/posts/proco-rat-analysis) (using a 1.5K resistor and a 3.3nF cap).

<img src="images/mxr_distortion_plus_c5_capacitor.png" alt="mxr distortion plus c5 capacitor" style="width:100%;">

In the graph above you can see the difference between using or not using this 1nF cap in parallel with the clipping diodes. Frequencies over 15.9KHz get attenuated, generating a softer tone with less bright harmonics.

## **2. MXR Distortion + Frequency Response.** {#link2}

The tone response of the Distortion Plus features a mid hump around 1.5KHz, helping the guitar to shine over the band mix. To do this, a series of caps are used to create filters that shape the frequency response like the graph below:

<img src="images/mxr_distortion_plus_frequency_response.png" alt="mxr distortion plus frequency response" style="width:100%;">

Some other distortion pedals in the same Distortion + category show a relatively similar mid hump: the [Tube Screamer at 723Hz](/posts/tube-screamer-analysis#frequency), and the [Pro-Co Rat at 1KHz](/posts/proco-rat-analysis#link6).

To do so, 4 capacitors are used to place 4 poles and tailor the tone response:

- **C2 (10nF):** Together with the input impedance of the circuit, calculated before as 676KΩ, creates a high-pass filter. This input cap will just remove any DC content from the guitar signal; it has no effect at all on the audio signal. The cut-off frequency can be calculated as:

$$f_{c2} = \frac{1}{2\pi \cdot Z_{in} \cdot C_2} = \frac{1}{2\pi \cdot 676\,\mathrm{K\Omega} \cdot 10\,\mathrm{nF}} = 23.5\,\mathrm{Hz}$$

- **C3 (47nF):** This capacitor and the series resistors R3 and RV from the (-) input to ground act as a high-pass filter. Many other guitar pedals like the [Tube Screamer (C3)](/posts/tube-screamer-analysis), the [Pro-Co Rat (C5, C6)](/posts/proco-rat-analysis), the [Boss DS-1 (C8)](/posts/boss-ds1-analysis), and the [MicroAmp (C3)](/posts/mxr-microamp-analysis#link2) have a cap at the same point. The intention is to attenuate low frequencies that can overload the op-amp, causing instability or hum. The cut-off frequency can be calculated as:

$$f_{c3} = \frac{1}{2\pi \cdot (R_3 + R_V) \cdot C_3}$$

$$f_{c3(\text{MAX Gain})} = \frac{1}{2\pi \cdot (4.7\,\mathrm{K\Omega} + 0\,\mathrm{\Omega}) \cdot 47\,\mathrm{nF}} = 720\,\mathrm{Hz}$$

$$f_{c3(\text{MIN Gain})} = \frac{1}{2\pi \cdot (4.7\,\mathrm{K\Omega} + 1\,\mathrm{M\Omega}) \cdot 47\,\mathrm{nF}} = 3\,\mathrm{Hz}$$

So the frequency response will slightly change with the gain of the pedal. With maximum gain (RV = 0Ω) the bass will start to roll off at 720Hz; this is why if you look at the hump, from 0 to 720Hz the shape is steeper as the gain is higher.

- **C5 (1nF):** Together with R5 (10KΩ) creates a low-pass filter; the cut-off frequency is calculated as:

$$f_{c5} = \frac{1}{2\pi \cdot R_5 \cdot C_5} = \frac{1}{2\pi \cdot 10\,\mathrm{K\Omega} \cdot 1\,\mathrm{nF}} = 15.9\,\mathrm{KHz}$$

As mentioned before in the Clipping Stage, this 1nF cap removes the harsh harmonics from the clipping action, resulting in a smoother distortion.

Note: The **C1** and **C4** caps do not affect the frequency response shape; the small 1nF **C1** from the input to ground is placed to reduce RF noise, oscillation, and provide ESD protection. The big 1uF **C4** cap between the Op-Amp Stage and the Clipping Stage removes DC voltage; it is big enough so any amp or pedal connected to the output of the Distortion + will have an impedance big enough to not affect the frequency response.

**MXR Distortion + Output Impedance.**

As a rule of thumb, it is good for a guitar pedal to have a low output impedance; values around tens of KΩ are the usual. In the Distortion +, the output impedance is calculated as:

$$Z_{out} = R_5 + Z_{\text{Op-Amp output}}$$

$$Z_{out} = 10\,\mathrm{K\Omega} + 75\,\mathrm{\Omega} \approx 10\,\mathrm{K\Omega}$$

Note: The output impedance of the 741 operational amplifier is around 75 ohms.

## **3. MXR Distortion + Sound Signature.** {#link3}

The mild fuzzy sound of the MXR Distortion + comes from the germanium diodes and the op-amp saturation:

- **Germanium Diodes Clipping:** The maximum gain that the Op-Amp Stage provides is 46.5dB (around x200). The Clipping Diode Stage clips any signal bigger than 350mV (or 700mVpp), so at the beginning of the Distortion potentiometer sweep, when a standard guitar signal (100 - 200mVpp) is amplified more than x3.5 times (10.8dB), the signal starts to clip due to the diodes and creates a germanium smooth-type distortion.

Once the guitar signal starts to clip, the Distortion potentiometer still has a long sweep, so the guitar signal gets steeper and more saturated, creating harder distortion sounds.

The frequency response shows a classic lead guitar distortion pedal—a mid hump in the 1KHz region that helps the guitar lead over the band mix.

## **4. Resources.** {#link4}

- [Premier Guitar MXR Distortion + Mods](https://www.premierguitar.com/articles/mxr-distortion-plus-mods-1)
- [741 Op-Amp on Wikipedia](https://en.wikipedia.org/wiki/Operational_amplifier#Internal_circuitry_of_741-type_op-amp)
- [Op-Amps History on EETimes](https://www.eetimes.com/document.asp?doc_id=1278805)

Our sincere appreciation to J. Parać, T. Van Ginkel, and JP Desruisseaux for helping us with the article.

Thanks for reading, all feedback is appreciated.