---
title: Klon Centaur Analysis
date: 2026-12-22
draft: false
description: Electronic analysis of the Klon Centaur overdrive guitar pedal
summary: "Electronic analysis of the Klon Centaur overdrive guitar pedal"
tags:
  - Klon
  - Centaur
  - Overdrive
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

The Klon Centaur is an overdrive guitar pedal designed by Bill Finnegan with the help of two [MIT](http://web.mit.edu/) electronic engineers between 1990 and 1994. The initial idea was to improve the Tube Screamer transient response and midrange-bass frequencies in order to create a _big open sound_ with a hint of tube clipping: the so-called _transparent overdrive_.

<img src="images/Klon-Centaur-intro.jpg" alt="Klon Centaur intro" style="width:75%;">

The design process took more than four years, and the result was a mythic $329 hand-built pedal that remained in production for 15 years. Nowadays, original models are highly appreciated; you just need to [check eBay to see how high it goes.](https://www.ebay.com/sch/i.html?_from=R40&_trksid=p2380057.m570.l1313.TR0.TRC0.H0.Xoriginal+klon+centaur.TRS0&_nkw=original+klon+centaur&_sacat=0)

## **Table of Contents:**

- [1. Klon Centaur Circuit.](#circuit)
  - [1.1 Klon Centaur Circuit Layout.](#layout)
- [2. Power Supply.](#power_supply)
  - [2.1 The importance of a big fat power supply.](#big_power_supply)
- [3. The Input Buffer.](#input_buffer)
  - [3.1 Klon Centaur Input Impedance Calculation.](#input_impedance)
  - [3.2 Klon Centaur Op-Amp: The TL072.](#TL072)
- [4. The Op-Amp Gain Stage.](#op_amp_gain_stage)
  - [4.1 Gain Calculation.](#gain_calculation)
  - [4.2 Germanium Clipping Diodes.](#germanium_diodes)
  - [4.3 FeedForward Networks.](#feedforward)
- [5. The Summing Op-Amp.](#summing_op_amp)
- [6. Klon Centaur Tone Control.](#tone_control)
- [7. The Output Stage.](#output_stage)
- [8. Bypass Mode.](#bypass_mode)
- [9. Klon Centaur Sound Signature.](#sound_signature)
- [10. Analysis Resources.](#resources)

## **1. Klon Centaur Circuit.** {#circuit}

The [Klon Centaur schematic](images/Klon-Centaur-Schematic-Big.png) can be broken down into five main functional areas (Input Stage, Op-Amp Gain Stage, Summing Stage, Tone Control, Output Stage, and Power Supply):

<img src="images/Klon-Centaur-Schematic-Parts.png" alt="Klon Centaur Schematic Parts" style="width:100%;">

The circuit is quite original, showing a mix of academic electronic design together with pure experimental, out-of-the-box blocks. The development process was based on long listening tests, trying different resistor and capacitor values and listening to the sound variation—which is why the bill of materials has so many references and tricky values.

The op-amp used is a simple TL072, proving that for a great-sounding guitar pedal no exotic, mojo, or expensive parts are needed—just pure and smart electronic design.

### **1.1 Klon Centaur Circuit Layout.** {#layout}

The circuit uses a single-layer PCB with standard through-hole components. Where double-sided routing would normally be required (crossing tracks), wire links (bridges) keep manufacturing simpler and cheaper. However, all potentiometers, jacks, and the battery are wired and hand-soldered to the PCB, making it quite labor-intensive.

This PCB is famous for being covered with black epoxy resin ("gooped") in order to prevent people from replicating it.

<img src="images/klon-centaur-analysis.jpg" alt="klon centaur analysis" style="width:100%;">

**Klon Centaur Models: Gold vs. Silver** — During its 15 years of production, the Klon enclosure and circuit had some variations in color and graphics, but in theory, the minimal variations between years do not affect the sound:

<img src="images/klon-centaur-silver-vs-gold-small.jpg" alt="klon centaur silver vs gold" style="width:100%;">

_“The fact is, under the hood they’re all basically the same. In 1995 I made three small changes: I added a resistor to give the circuit some protection against a static charge delivered to its input—a change that has no sonic effect. I also had the circuit board redesigned with a ground plane for better grounding—again, no sonic effect except the potential for a little less hum. And I added a resistor to give the circuit a very small amount of additional low-mid response—I wanted it to have a little more roundness when used with, say, a Strat into a Super Reverb. I made no other changes.” — Bill Finnegan, Premier Guitar interview_

## **2. Power Supply.** {#power_supply}

The power supply uses the MAX1044, a voltage converter that can invert, double, divide, or multiply an input voltage:

<img src="images/klon-centaur-power-supply.png" alt="klon centaur power supply" style="width:100%;">

The key factor in the power supply is that the IC is used in an unorthodox way. Normally used as a "Simple Negative Converter" or "Positive Voltage Multiplier," in the Klon circuit (and against the datasheet), the TC1044/MAX1044 derives multiple rails from the 9V battery at the same time: doubling the voltage (+18V), inverting it (-9V), and halving it (+4.5V using a resistor divider).

<img src="images/max1044-configurations.png" alt="max1044 configurations" style="width:100%;">

This variety of voltages is crucial to the circuit and is used in different areas to create the sound signature of the pedal:

- **9V:** Used in the first stages of the circuit (input buffer and op-amp amplifier); this arrangement is standard in most guitar pedals.
- **+18V and -9V:** Used in the later stages of the pedal, allowing double headroom and, as explained later, higher slew rate for added sound character.
- **+4.5V:** Used as a virtual ground in every stage of the circuit.

### **2.1 The importance of a big fat power supply.** {#big_power_supply}

The second op-amp is powered between +18V and -9V, giving a total of 27V of headroom.

If an op-amp has higher power supply rails, it will also have a higher slew rate and therefore be able to reproduce faster guitar signals (transients) and higher harmonics with higher fidelity. This factor is important for the Klon Centaur distortion sound signature.

<img src="images/op_amp_slew_rate_vs_power_supply.png" alt="op amp slew rate vs power supply" style="width:50%;">

**Note:** The slew rate of an op-amp describes how fast the output voltage can change in response to an immediate change in voltage at the input. The higher the value (measured in V/µs), the faster the output can change and the more easily it can reproduce high-frequency signals. The TL072 has a 13 V/µs slew rate, which is above the average op-amp slew rate (10 V/µs).

After the distortion stage, the following op-amp is fed with a high power supply (+18V, -9V) so it can keep up with the fast transitions and complex waveforms of the clipped guitar signal.

## **3. The Input Buffer.** {#input_buffer}

The input stage is a simple buffer based on the TL072 op-amp. Its task is to isolate the guitar pedal electronics from the external world, providing a high input impedance (avoiding sound coloration) and DC isolation.

<img src="images/klon-centaur-input_buffer.png" alt="klon centaur input buffer" style="width:75%;">

- The **R1** input resistor limits the amount of current going into the op-amp, protecting it against electrostatic discharges (ESD).
- The **C1** input capacitor blocks any DC coming from the guitar and, together with R2, forms a high-pass filter (fc = 1/(2 * pi * R * C) = 1/(2 * 3.14 * 1MΩ * 0.1uF) = 1.5 Hz). 1.5 Hz is completely out of the audio spectrum and will not affect the original signal or add tone coloration.
- **R2** is a biasing resistor adding virtual ground (+4.5V) at the non-inverting (+) pin of the op-amp. As a rule of thumb, its value is at least 10 times the value of the resistors forming the virtual ground (R27 and R30 are 27KΩ).

### **3.1 Klon Centaur Input Impedance Calculation.** {#input_impedance}

The input impedance is calculated as:

$$Z_{in} = R_1 + (R_2 // Z_{in,\text{TL072}})$$

The TL072 is a JFET op-amp, so it has a massive input impedance (Zin = 10^12 Ω in the datasheet). Therefore, Zin is approximately:

$$Z_{in} = R_1 + R_2 = 10\,\mathrm{K\Omega} + 1\,\mathrm{M\Omega} \approx 1\,\mathrm{M\Omega}$$

1MΩ is a high input impedance that avoids loading guitar pickups and tone sucking.

### **3.2 Klon Centaur Op-Amp: The TL072.** {#TL072}

The Klon Centaur is an engineering exercise in making a great-sounding guitar pedal without using exotic parts or obsolete integrated circuits.

The TL072 is a JFET op-amp, so it has low bias current (reducing battery consumption) and high input impedance (preserving signal integrity with minimal tone coloration). It is also inexpensive and widely available across audio circuits.

Regarding TL072 clipping behavior, when it goes into clipping and the signal hits its negative rail, the op-amp can invert its phase, causing latch-up or hard clipping behavior (even oscillation). The positive common-mode limit is comparatively trouble-free.

## **4. The Op-Amp Gain Stage.** {#op_amp_gain_stage}

The Op-Amp Gain Stage boosts and clips the input signal depending on the position of the _Gain_ potentiometer, while also shaping the frequency response.

<img src="images/klon-centaur-op-amp-gain-stage-circuit.png" alt="klon centaur op amp gain stage circuit" style="width:100%;">

### **4.1 Gain Calculation.** {#gain_calculation}

What looks at first like a simple non-inverting topology becomes complicated because C7 and C8 in parallel with R11 and R12 interact to shape the frequency response:

<img src="images/klon-centaur-op-amp-gain-stage.png" alt="klon centaur op amp gain stage" style="width:100%;">

In the graph above, maximum gain reaches 40 dB (100x) around 1 kHz and rolls off at lower and higher frequencies. This maximum gain is in line with similar pedals such as the [Boss DS-1 (35 dB)](/posts/boss-ds1-distortion-anaysis#transistor-booster) or [Tube Screamer (41 dB)](/posts/tube-screamer-analysis#clip-stage).

This 40 dB gain drives the TL072 into clipping, hitting the power supply rails when Gain is set high.

The "mid hump" around 1 kHz helps the guitar stand out in a mix, similar to other classics ([Tube Screamer humps at 723 Hz](/posts/tube-screamer-analysis#frequency) and [ProCo Rat at 1 kHz](/posts/proco-rat-analysis#link6)).

### **4.2 Germanium Clipping Diodes.** {#germanium_diodes}

According to Bill Finnegan, the clipping diodes in the op-amp stage make a major difference to the sound:

_"These diodes are the most important factor in how the circuit sounds when it's being used to create distortion."_

<img src="images/1n34a-0.jpg" alt="1n34a" style="width:50%;">

_"I have always used a germanium diode with the part number 1N34A, but you should understand that this particular part has since the 1950s or so been manufactured by literally hundreds of different companies, and having listened to as many different ones as I have, I can say with confidence that they all sound somewhat different in my circuit, and often they sound VERY different."_

The clipping diodes shape the distortion signature using two back-to-back diodes shunting the signal to ground—a hard-clipping arrangement also seen in pedals like the MXR Distortion+, RAT, and Boss DS-1.

<img src="images/klon-centaur-clipping-diodes.png" alt="klon centaur clipping diodes" style="width:100%;">

In the image above, after resistor R13, raising the Gain potentiometer causes the diodes to compress the signal—starting with a soft knee and becoming more aggressive as levels rise.

1N34A germanium diodes have a low forward voltage (VF ≈ 0.35 V) compared to silicon diodes (typically ~0.7 V), resulting in earlier, harder compression.

### **4.3 FeedForward Networks.** {#feedforward}

In parallel with the Op-Amp Gain Stage are two _FeedForward_ networks with distinct roles:

<img src="images/klon-centaur-networks.png" alt="klon centaur networks" style="width:100%;">

- **Network 1:** Formed by R7, C16, and R19. It acts as a low-pass filter attenuating harmonics above 106 Hz (fc = 1/(2 * pi * R7 * C16)). This filtered clean signal mixes with the distorted signal from the Op-Amp Gain Stage to add low-end weight.
- **Network 2:** More complex, incorporating the secondary gang of the Gain potentiometer. It works _against_ the primary gang in the Op-Amp Gain Stage, so as the op-amp output increases, this feedforward path decreases (and vice versa), balancing the mix. According to Finnegan, this network _“optimizes the circuit’s overall tonal response for whatever the main gain stage is generating in the way of level and distortion.”_

## **5. The Summing Op-Amp.** {#summing_op_amp}

This op-amp sums the output of the Op-Amp Gain Stage and the two FeedForward networks. Blending the clipped path with the clean feedforward paths preserves dynamics rather than producing pure distortion—the core of _transparent overdrive_.

<img src="images/klon-centaur-summing-op-amp.png" alt="klon centaur summing op amp" style="width:75%;">

The apparent gain shown in the summing stage is large—around 100 dB (see graph below)—because the three paths (Op-Amp Gain Stage and FeedForward Networks 1 and 2) converge at the summing node with their respective gains:

<img src="images/klon-centaur-summing-amplifier.png" alt="klon centaur summing amplifier" style="width:100%;">

- Resistor R20 and capacitor C13 form a low-pass filter attenuating frequencies above 495 Hz (fc = 1/(2 * pi * R20 * C13)), further accentuating the mid-hump boost.

## **6. Klon Centaur Tone Control.** {#tone_control}

The tone control is an active high-pass shelving equalizer. It passes frequencies up to roughly 400 Hz while boosting or cutting frequencies above that point:

<img src="images/klon-centaur-tone-control-circuit.png" alt="klon centaur tone control circuit" style="width:75%;">

- Default pass-band gain is unity (1). The turnover frequency is:

$$f_c = \frac{1}{2\pi R_{22} C_{14}} \approx 408\,\mathrm{Hz}$$

- Pass-band gain is defined by R24/R22 = 1 (unity gain).
- Boost/cut band gains are given by:

$$G_{v,\max} = \frac{R_{V2} + R_{23}}{R_{21}} = \frac{14.7}{1.8} = 8.16 \quad (18.24\,\mathrm{dB})$$

$$G_{v,\min} = \frac{R_{23}}{R_{V2} + R_{21}} = \frac{4.7}{11.8} = 0.4 \quad (-8\,\mathrm{dB})$$

**Note:** Shelving filters have many uses in audio; in the [Boss CE-2 Chorus](/posts/boss-ce-2-analysis#link6), they serve as pre/de-emphasis filters to reduce noise during processing.

As described above, this circuit adds or removes treble on the final signal:

<img src="images/klon-centaur-tone-control.png" alt="klon centaur tone control" style="width:100%;">

- Pass-band and boost/cut gains follow the formulas above.
- The Klon Centaur tone control is widely regarded as versatile enough to match almost any guitar into any amp.

## **7. The Output Stage.** {#output_stage}

The final stage sets output level using a 10K potentiometer shunting part of the signal to ground:

<img src="images/klon-centaur-output-stage.png" alt="klon centaur output stage" style="width:100%;">

- Capacitor C15 blocks DC from the output and forms a high-pass filter with RV3. As volume decreases, the cutoff shifts upward from fc = 1/(2 * pi * C15 * RV3) = 3.38 Hz.

**Note:** This cutoff shift is not an issue; even at 10% volume (RV = 1K), fc = 33.8 Hz remains low enough not to color the audio signal.

- The two 68KΩ resistors together with the 100KΩ resistor act as anti-pop resistors to reduce abrupt pops when plugging in. Not present on early revisions, they create a _marginal summing output network_: when engaged, a small amount of clean signal bleeds to the output; when bypassed, a small amount of effected signal bleeds through (around 1 dB, generally inaudible).

The output stage frequency response looks like this:

<img src="images/klon-centaur-output-stage-frequency-response.png" alt="klon centaur output stage frequency response" style="width:100%;">

## **8. Bypass Mode.** {#bypass_mode}

The Klon Centaur does not use a 3PDT true-bypass switch. When bypassed, the guitar signal still passes through the input buffer and two high-pass filters formed by C1/R2 (fc = 1/(2 * pi * 0.1uF * 1M) = 1.5 Hz) and C2/R3 (fc = 1/(2 * pi * 4.7uF * 100K) = 0.3 Hz), removing DC without altering audio frequencies.

<img src="images/klon-centaur-bypass-mode.png" alt="klon centaur bypass mode" style="width:100%;">

The bypassed frequency response is flat across the audio band, with sub-audio roll-off at 1.5 Hz and 0.3 Hz:

<img src="images/klon-centaur-bypass.png" alt="klon centaur bypass" style="width:100%;">

## **9. Klon Centaur Sound Signature.** {#sound_signature}

Original Klon Centaur prices are extreme, but the circuit does include unusual features rarely seen together elsewhere: classic elements (input buffer, back-to-back clipping diodes) combined with an unorthodox power supply, feedforward networks, and a dual-gang gain potentiometer.

Waveform processing unfolds in three main steps:

1. The Input Buffer keeps the signal pristine and protects the pedal from external faults (left).
2. The signal splits into three paths—the op-amp gain stage and FeedForward Networks 1 and 2—acquiring phase differences that create a "shark-teeth" look before summing (center), similar to how the [Tube Screamer](/posts/tube-screamer-analysis#myth) produces an asymmetric/lopsided waveform.
3. The summed signal is amplified by the summing stage on a 27V total rail, providing strong slew rate to preserve dynamics and harmonics (right).

<img src="images/klon-centaur-sound-signature.png" alt="klon centaur sound signature" style="width:100%;">

Beyond those steps, the dual-gang gain pot, flexible tone control, and germanium clipping diodes all contribute to its character.

## **10. Analysis Resources.** {#resources}

- [Premier Guitar Bill Finnegan Interview](https://www.premierguitar.com/articles/20210-builder-profile-klons-bill-finnegan).
- [Klon Centaur Study](http://www.coda-effects.com/p/klon-centaur-circuit-analysis.html) by Coda Effects.
- [TL072 Behaviour](https://www.eetimes.com/document.asp?doc_id=1278805&print=yes) by Douglas Self.

My sincere appreciation to D. Pereira, Charles D., P. Babiak, and A. Hofseth for their help with this analysis.

Thanks for reading, all feedback is appreciated.