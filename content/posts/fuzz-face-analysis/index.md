---
title: Fuzz Face Analysis
date: 2026-12-17
draft: false
description: Electronic analysis of the Fuzz Face distortion guitar pedal
summary: Electronic analysis of the Fuzz Face distortion guitar pedal
tags:
  - distortion
  - guitar
  - pedal
  - analysis
  - circuit
  - Schematic
  - Study
  - electrosmash
  - fuzz
  - face
categories:
  - Audio Electronics
author: ElectroSmash
---
{{< katex >}}

The Fuzz Face is a distortion guitar pedal designed in London by Arbiter Electronics Ltd in the autumn of 1966. It produces a characteristic high-distortion sound called _fuzz_.

Ivor Arbiter took the round-shaped enclosure idea from a microphone stand, and it was the first pedal including a DPDT stomp-switch. The effect became very popular because Jimi Hendrix played it, and there were not many distortion pedals around at that time.

<img src="images/fuzz-face-pedal.jpg" alt="fuzz face pedal" style="width:75%;">

The gist of the Fuzz Face remains in the simple circuit that uses eleven components (2 transistors, 4 resistors, 3 caps, and 2 pots) and the astonishing tones created with them, delivering a soft asymmetrical clipping that changes to hard clipping in both semi-cycles under the fuzz pot action.

Arbiter Electronics manufactured the pedal from 1966 to 1975, and Dallas Music Industries did a final batch in 1975–1977, after which production stopped. During its lifetime, the pedal went through some minor cosmetic but major sonic changes. The Fuzz Face was reissued from 1986 to 2000. In 1993, Dunlop took over production, selling the Fuzz Face in different flavors. Today, both the _Dallas Arbiter_ and _Fuzz Face_ trademarks are owned by Dunlop Manufacturing Inc.

This analysis covers the first Arbiter Fuzz Face model equipped with PNP germanium transistors from the first releases, which are considered the best sounding.

## **Table of Contents:**

- [1. The Fuzz Face Models.](#link1)
  - [1.1 The Fuzz Face Transistors.](#link11)
- [2. The Fuzz Face Circuit.](#link2)
  - [2.1 Fuzz Face Layout.](#link21)
  - [2.2 Fuzz Face Components Part List / Bill of Materials.](#link22)
  - [2.3 Fuzz Face Circuit Bias.](#link23)
- [3. Fuzz Face Input Stage.](#link3)
  - [3.1 Fuzz Face Input Impedance.](#link31)
  - [3.2 Voltage Gain of the Input Stage.](#link32)
- [4. Output Stage.](#link4)
  - [4.1 Fuzz Face Output Impedance.](#link41)
  - [4.2 Fuzz Face Total Voltage Gain.](#link42)
  - [4.3 Fuzz Face Power Supply.](#link43)
- [5. Fuzz Face Global Feedback Network.](#link5)
- [6. Fuzz Face Frequency Response.](#link6)
- [7. Building the Perfect Fuzz.](#building-the-perfect-fuzz)
- [8. Resources.](#link7)

## **1. The Fuzz Face Models.** {#link1}

The earliest models were covered in red, light, or dark gray Hammerite paint with the Fuzz Face logo in white or black; the text in the _smile_ reveals the pedal's age. The earliest ones were _Arbiter-England_, then they became _Dallas-Arbiter England_ sometime in 1968, and since then there have been a variety of words in the smile.

These days Dunlop manufactures a number of different finishes and sizes using various transistor flavors:

<img src="images/fuzz-face-family.jpg" alt="fuzz face pedals family" style="width:100%;">

### **1.1 The Fuzz Face Transistors.** {#link11}

The transistors are the most sensitive part of the design, with a whole mythology that has grown up around them. There are two main possibilities:

- **Germanium transistors:** claimed to have a warmer, creamier, smoother sound.
- **Silicon transistors:** with higher gain, a bit harsher with some more high end.

Germanium transistors are considered to have an overall better sound for this effect with some drawbacks: germanium manufacturing is not as consistent and controlled as silicon, and they have a shorter lifespan and more temperature sensitivity.

Dennis Cornell: _"All the transistors worked in a very similar way and all did the job, but they did give a slightly different tone. I think the Arbiter-England one didn't use the NKT275 germanium transistor; in those days we used the AC128."_

_"There were always problems with them, so I'd get involved in testing and repairing because they just didn't all work right!"_

<img src="images/ac128.jpg" alt="ac128-small" style="width:50%;">

This last quote from D. Cornell explains why production switched to the modern, temperature-independent, cheaper, and stable silicon transistors like the BC183L, BC183KA, BC130C, BC108C, BC109C, BC209C, and BC239C.

**Germanium Transistor Selection:** It is important to select the right transistor from the whole batch in order to achieve the best effect performance. Germanium transistors tend to have high leakage current and an inconsistent gain value. This gain variation is crucial in the design; the best match uses a low gain in the first stage (β = 70–80 approx.) and a high gain in the second stage (β = 110–130 approx.).

However, there are some other options: for a more compressed sound, you can use β = 90–120 for Q1 and β = 150–190 for Q2. There are [some circuits](http://www.geofex.com/article_folders/fuzzface/fftech.htm) that help to measure the transistor gain.

## **2. The Fuzz Face Circuit.** {#link2}

The circuit is a simple 2-stage amplifier with a feedback network path. It can be broken down into three parts: Input Stage, Output Stage, and Feedback Network. The last block (the Feedback Network) will affect the rest of the analysis because it will influence the most important parameters: voltage gain, input impedance, output impedance, and frequency response.

<img src="images/fuzz-face-original-schematic-parts.png" alt="fuzz face original schematic parts" style="width:75%;">

The Fuzz Face design was inspired by other contemporary fuzz pedals like the Maestro Fuzz Tone (designed by Glen Snoddy) and the Sola Sound Tone Bender (designed by Gary Hurst), although the Fuzz Face was a simpler circuit than the competitors with only 2 transistors instead of 3.

There is some controversy over when and where the 2-transistor topology appeared: the Tone Bender MK1.5 is similar to the Dick Denney-designed Vox Distortion Booster circuit, nearly identical to the Italian-made Vox Tone Bender circuit, and the Arbiter Fuzz Face circuit.

### **2.1 Fuzz Face Layout.** {#link21}

The single-layer PCB with through-hole components fits without problems inside the oversized cast-iron enclosure. In the picture below you can see the original enclosure (left) compared with the new compact Dunlop box (right):

<img src="images/fuzz-face-guts-by-spayne99.jpg" alt="fuzz face guts" style="width:100%;">

The original Fuzz Face uses a single-layer PCB with through-hole components. The right side of the board has all the pads to attach the cables to the battery clip, jacks, potentiometers, and the DPDT foot-switch.

<img src="images/fuzz-face-pcb.jpg" alt="fuzz face pcb layout" style="width:100%;">

### **2.2 Fuzz Face Components Part List / Bill of Materials:** {#link22}

This is the reduced list of components needed to build a Fuzz Face:

- **C1:** 2.2 uF
- **C2:** 20 uF
- **C3:** 0.01 uF
- **R1:** 33KΩ
- **R2:** 470Ω
- **R3:** 8.2KΩ
- **R4:** 100KΩ
- **Rvol:** 500KΩ (Audio taper)
- **Rfuzz:** 1KΩ (Linear taper)
- **Q1, Q2:** AC128
- **Hardware:** Jack in, Jack out, battery clip, DPDT foot-switch.

### **2.3 Fuzz Face Circuit Bias:** {#link23}

These are the most important DC bias points of the circuit.

<img src="images/fuzz-face-bias.jpg" alt="fuzz face bias circuit" style="width:100%;">

**Note:**

- For the bias values shown above, the fuzz potentiometer is set to the midpoint (500Ω).
- The DC voltages might change due to transistor β variations; in this case, we are using a Q1 with β = 85 and Q2 with β = 120. If you want to see the [AC128 PSpice simulation model, check the last part of this article](#link71).
- The important settings to get the best sound out of a Fuzz Face are to have Q1 Vc = -0.5 to -0.7V and Q2 Vc = -4.5V. For this purpose, some designers include trimmer resistors to substitute R1 and R3 so the Vc of the transistors can be easily adjusted. More info at [physics.mcgill.ca/~grant/Stuff/fuzzface.txt](http://www.physics.mcgill.ca/~grant/Stuff/fuzzface.txt).

## **3. Fuzz Face Input Stage.** {#link3}

The input stage is a Common Emitter (Collector Follower) PNP amplifier; it provides a high voltage gain with low input impedance and high output impedance. It is not the ideal input stage for signal integrity, but it is the best for simplicity and fast, high gain.

<img src="images/fuzz-face-input-stage.png" alt="fuzz face input stage" style="width:50%;">

- The 2.2uF input capacitor C1 blocks any DC level, removing hum and protecting the pedal/guitar against dangerous DC levels.
- The 33KΩ R1 resistor sets the main input stage parameters like the voltage gain, bias points, and maximum collector current.

### **3.1 Fuzz Face Input Impedance.** {#link31}

It is equal to the input impedance of a common emitter stage. It can be calculated as:

Zin = Zin of PNP Common Emitter = rπ

$$r_{\pi} = \frac{(\beta + 1) \cdot V_t}{I_{EQ}} = \frac{(\beta + 1)}{g_m} = \frac{(70 + 1)}{0.0088} = 8\,\mathrm{K\Omega}$$

For this math calculation the feedback network is ignored, but in practice, it will lower the input impedance to 5KΩ approx. The Fuzz Face has a very low input impedance that will change with the position of the Rfuzz potentiometer (between 5.2KΩ and 8.4KΩ in the simulation). So the feedback network has a negative impact on this parameter.

As a rule of thumb, Zin should be at least 1 MΩ. In other pedals with _similar_ input stages [like the one in the Big Muff Pi](/posts/big-muff-pi-analysis#link23), a series resistor is placed at the input in order to raise the impedance (at the cost of creating a voltage divider that reduces the available input signal).

The Fuzz Face's low input impedance will load the guitar pickups. This is the reason why they do not respond well when they are placed after other pedals. A practical piece of advice is to put your Fuzz Face first in the pedal chain, just after the guitar. The germanium transistor needs to see the inductance/impedance from the guitar pickups. If they see a buffer at the input, they tend to sound awful.

### **3.2 Voltage Gain of the Input Stage.** {#link32}

In a [Common Emitter](http://en.wikipedia.org/wiki/Common_emitter) transistor, the voltage gain can be calculated following the equation:

$$A_V = -g_m \cdot R_C = -g_m \cdot R_1 = 0.0088 \cdot 33\,\mathrm{K} = 290\ (49\,\mathrm{dB})$$

Note: The gm value of a transistor is defined as:

$$g_m = \frac{I_e}{V_T} = \frac{0.22\,\mathrm{mA}}{25\,\mathrm{mV}} = 0.0088$$

Where:

- Ie is the DC emitter current; it can be calculated looking at the [bias points](#link23) of the circuit, in a simplified form Ie = (VCC - VC) / R1 = (9V - 1.6V) / 33K = 0.22mA.
- VT is the thermal voltage of a transistor; at room temperature the value is approximately 25mV.

In real life, the input stage will not reach 49dB of gain; the feedback network will reduce these levels to 18.6dB approx. In the image below, the voltage gain of the input stage is shown varying the fuzz potentiometer.

<img src="images/fuzz-face-input-stage-voltage-gain.png" alt="fuzz face input stage voltage gain" style="width:100%;">

The above graph shows a high-pass filter with a cut-off frequency of 14Hz (18.6 - 15.6 = 3dB); all frequencies below 14Hz will suffer an attenuation of 6dB/oct. This is due to the RC filter created by C1 and the input impedance (5KΩ approx.):

$$f_c = \frac{1}{2\pi R C} = \frac{1}{2\pi \cdot Z_{in} \cdot C_1} = \frac{1}{2\pi \cdot 5\,\mathrm{K} \cdot 2.2\,\mathrm{\mu F}} = 14\,\mathrm{Hz}$$

Note: The _hump_ originated when the fuzz control is set to minimum (the _lowest_ dark green trace) is due to the C2 bypass capacitor, which also creates a filter (C2 - Rfuzz). This effect is more noticeable when the gain of the pedal is low because it has more signal feedback coming from the output through R4. When the gain goes high, the feedback is smaller and the high-pass filter influence is less important. The relationship between feedback and gain is explained in the [Feedback Network Section](#link5).

**_FF Sound Signature I: Asymmetrical Clipping:_** For maximum dynamic range, Common Emitter amplifiers are usually biased to have a collector voltage (Vc) equal to VCC/2; in this case, it should be -4.5V. In the Fuzz Face, the Q1 collector voltage sits around -1.6V, so the voltage swing on the positive semi-cycle is much bigger than in the negative semi-cycle.

For small signals (less than 50mVpp), the input stage will first hit soft saturation on the negative semi-cycle of the signal, like in the image below; this asymmetric clipping distortion is very _musical_.

<img src="images/fuzz-face-input-stage-signals-small.png" alt="fuzz face input stage signals" style="width:100%;">

When the input signal has a higher level, the input stage will soft-saturate in both semi-cycles, like in the image below. This feature of giving soft asymmetric distortion to small signals and clipping harder in both semi-cycles on big input signals (strong chords) gives a nice touch sensitivity which enhances the expressive possibilities.

<img src="images/fuzz-face-input-stage-signals.png" alt="fuzz face input stage signals" style="width:100%;">

## **4. Output Stage.** {#link4}

The output stage is again a PNP Common Emitter Amplifier, this time with a variable emitter degeneration resistor (Rfuzz = 1KΩ).

<img src="images/fuzz-face-output-stage.png" alt="fuzz face output stage" style="width:75%;">

### **4.1 Fuzz Face Output Impedance.** {#link41}

The value of the output impedance can be calculated using the formula:

Zout = Rvol // 470Ω  
Zout MAX = Rvol // 470Ω = 500K // 470Ω = 469Ω

The Fuzz Face output impedance is affected by the feedback network and has a real value of 15KΩ (measured at 1KHz with Rvol = 500KΩ). This value varies with the volume control level and the fuzz control position. However, it can be considered a poor output impedance—it is too high and can cause problems when it is placed in the pedal chain.

The output capacitor C3 blocks the DC level from saturating any device following the Fuzz Face. It creates a high-pass filter together with Rvol that will determine the lowest frequency that gets out of the pedal. Making this cap bigger will let more low frequencies out. The cut-off frequency of this HPFilter is:

$$f_c = \frac{1}{2\pi R C} = \frac{1}{2\pi \cdot R_{vol} \cdot C_3} = \frac{1}{2\pi \cdot 500\,\mathrm{K} \cdot 0.01\,\mathrm{\mu F}} = 31\,\mathrm{Hz}$$

The minimum cut-off frequency is 31Hz; it goes higher when Rvol goes down. That means that with low volume levels, the amount of bass frequencies in the signal is slightly reduced, and making C3 bigger will let more low harmonics out. You can read more about it in the [Frequency Response section](#link6).

### **4.2 Fuzz Face Total Voltage Gain.** {#link42}

The emitter degeneration resistor Rfuzz creates local negative feedback, making the second amplifier stage more stable and immune to gain variations due to temperature, bias current, and transistor intrinsic properties.

With this emitter resistance added, the Common Emitter PNP major parameters (ignoring for the moment the feedback network) can be determined by the ratio between the collector resistors (R2 + R3) and the emitter resistor (the portion of Rfuzz not _shorted_ to ground through the 20uF cap).

$$A_V = \frac{R_C}{R_E} = \frac{R_2 + R_3}{R_{pot1}}$$

$$A_V\min = \frac{470 + 8\,\mathrm{K2}}{1\,\mathrm{K}} = 8.2\ (18\,\mathrm{dB})$$

The voltage gain (AV) can go from 8.2 to as high as the transistor's basic internal gain (when Rfuzz is maxed out).

If we take into consideration the feedback network, once again the second stage will not reach values like 18dB. In this case, the total voltage gain measured at Q2 collector is around 19.5dB. Remember that the input stage had a gain of 18.6dB, which leaves the second stage a total amount of 1dB of gain (19.5 - 18.6 = 0.9dB). The general amount of gain is considerably reduced due to the feedback network.

<img src="images/fuzz-face-output-stage-voltage-gain-at-collector.png" alt="fuzz face output stage voltage gain at collector" style="width:100%;">

In the above image, the output voltage at Q2 is shown under the action of the Rfuzz potentiometer (the volume is set to max). It exhibits an attenuation in the low frequencies (high-pass filter) with an fc = 14Hz inherited from the input stage.

**BUT** the output of the pedal is not directly taken from Q2's collector; there is a voltage divider created by R2 and R3 (the power supply is effectively at AC ground). This divider reduces the gain by a factor of R2 / (R2 + R3) = 470 / (470 + 8K2) = 0.054 (-25dB), so the real gain of the output stage is:

GV_TOTAL = GV_PEDAL - Attenuation of R2/(R2+R3) = 19.5 - 25 = -5.5dB

This voltage divider created by R2 and R3 will greatly reduce the output level. The value usually does not get as low as -5.5dB; the series resistor of the battery should be taken into consideration and will raise the output level.

It might look funny, but it has a reason: the output signal is not much larger than the input signal to keep the huge amount of signal available from overdriving the input of the pedal or amplifier following it. The fuzz is not designed to overdrive the following _system_ by level.

<img src="images/fuzz-face-output-stage-voltage-gain.png" alt="fuzz face output stage voltage gain" style="width:100%;">

Note: The Fuzz Face sounds different with different batteries and with the same battery as it gets run down. The internal series resistance of the battery is added to the 470Ω R3 resistor, modifying the value by a significant amount.

**Emitter degeneration capacitor C2:**  
Any impedance between Q2's emitter and ground (Rfuzz) will reduce the gain of the output stage; it is a form of local negative feedback. Increasing this impedance will reduce the gain. If we are looking for high gain, it is common practice to have part or all of the emitter resistor grounded with a bypass capacitor.

Capacitors present an impedance that decreases with frequency; the bias (DC) points will remain the same, but high guitar (AC) signals will get higher voltage gain. In terms of design, the bypass capacitor C2 should have a reactance, at the lowest frequency you are interested in amplifying, less than the value of Rfuzz. We can use the formula:

$$f_c = \frac{1}{2\pi R C} = \frac{1}{2\pi \cdot R_{pot1} \cdot C_2} = \frac{1}{2\pi \cdot 1\,\mathrm{K} \cdot 20\,\mathrm{\mu F}} = 7.9\,\mathrm{Hz}$$

All the frequencies over 8Hz get full amplification. The 20uF cap is so big that almost all the frequencies get full amplification.

**_FF Sound Signature II: Soft Clipping - Hard Clipping:_** As the second stage is driven harder, it can reach hard clipping in both semi-cycles of the signal. The clipping begins softly for smaller signals (and gains), and then with the fuzz potentiometer action, the clipping goes harder with harder playing. The second amplifier stage can make the clipping harder, with sharper _squared_ corners under the fuzz potentiometer action.

<img src="images/fuzz-face-output-stage-soft-hard-clipping.png" alt="fuzz face soft hard clipping" style="width:100%;">

### **4.3 Fuzz Face Power Supply.** {#link43}

For component economy, the power supply does not include any capacitors to remove ripple from the power line, which is something common in _raw_ fuzz pedals. The usual solution in guitar pedals is to add some power filtering by placing a 47–100uF cap together with a 100nF cap from +9V to ground.

## **5. Fuzz Face Global Feedback Network.** {#link5}

Amplifiers use current or voltage as input or outputs; you can check the [amplifier classification](http://en.wikipedia.org/wiki/Negative_feedback_amplifier#Two-port_analysis_of_feedback). The Fuzz Face has a negative feedback called [_shunt-series feedback_](http://en.wikipedia.org/wiki/Negative_feedback_amplifier#Two-port_analysis_of_feedback) (Current Controlled Current Source **CCCS**). Part of the output current is taken from Q2's emitter and introduced as current into Q1's base, so the feedback resistor R4 is shunt-connected with the input and series-connected with the output.

<img src="images/fuzz-face-feedback-network.png" alt="fuzz face feedback network" style="width:50%;">

Why use feedback?

In amplifier design, degenerative (negative) feedback is used to:

- **Desensitize the gain:** make the gain value less sensitive to transistors (i.e., component variation caused by temperature).
- **Reduce nonlinear distortion:** make the gain constant.
- **Reduce the noise:** minimize the contribution to the output of unwanted electrical signals.
- **Control the input/output impedance:** raise or lower their values.
- **Extend the bandwidth of the amplifier.**

The properties above are obtained at the expense of a reduction of gain. As a rule of thumb, with more feedback, there is less global gain, following the formula:

$$A_{FB} = \frac{A_{OL}}{1 + B_{FB} \cdot A_{OL}}$$

Where:

- AFB = Total current gain of the amp in the closed loop.
- AOL = Current gain of the amp in open loop.
- B = Feedback constant (not to be confused with the transistor's β parameter).

**How does the feedback work in the Fuzz Face?**

The job of the feedback network is basically to reduce the huge gain of the Fuzz Face stages, making the whole circuit more stable and independent from problematic germanium transistors:

- When the fuzz control (1KΩ pot) is set to minimum, a large amount of signal is sent back to the input, creating a big feedback loop and reducing the total pedal gain (left image below).
- When the fuzz control increases the attack, the 20uF C2 cap will gradually shunt the negative feedback to ground, thus letting the circuit operate with more gain (right image below).

<img src="images/fuzz-face-feedback-options.png" alt="fuzz face feedback network action" style="width:100%;">

## **6. Fuzz Face Frequency Response.** {#link6}

The Fuzz Face frequency response is shaped by the three capacitors C1, C2, and C3:

- **C1:** The 2.2uF input cap creates a high-pass filter together with the input pedal impedance (5KΩ approx.), removing dangerous DC levels, hum, and overloading bass:

$$f_c = \frac{1}{2\pi R C} = \frac{1}{2\pi \cdot Z_{in} \cdot C_1} = \frac{1}{2\pi \cdot 5\,\mathrm{K} \cdot 2.2\,\mathrm{\mu F}} = 14\,\mathrm{Hz}$$

All harmonics below 14Hz will have 6dB/oct of attenuation.

- **C2:** Shunts part of the signal to ground, but its value is so high (20uF) that in the worst case only signals below 8Hz (outside the audio spectrum) will be affected, so its contribution to the general frequency response can be discarded.

- **C3:** The output cap also creates a high-pass filter, removing the excess bass that the Fuzz Face delivers:

$$f_c = \frac{1}{2\pi R C} = \frac{1}{2\pi \cdot R_{vol} \cdot C_3} = \frac{1}{2\pi \cdot 500\,\mathrm{K} \cdot 0.01\,\mathrm{\mu F}} = 31\,\mathrm{Hz}$$

All harmonics below 31Hz will have 6dB/oct of attenuation. If the level goes down, the 500KΩ resistor will be reduced and the filter will remove more bass.

[Eric Johnson](https://www.guitarworld.com/gear/interview-eric-johnson-discusses-his-dunlop-signature-fuzz-face-pedal) seems to prefer a 100KΩ level resistor over the stock 500KΩ. Using a smaller resistor, the filter will cut more lows out (fc = 160Hz), which will result in a brighter sound.

The plot below represents the total frequency response of the Fuzz Face; the different lines show the effect of the volume potentiometer. As the volume goes lower (blue line), the graph shows a steeper slope with more high content. This is due to the C3 output high-pass filter effect (C3 - Rvol).

The graph also shows a general roll-off of the bass harmonics under 14Hz; this is due to the high-pass filter created by C1 and Zin (input impedance of the pedal).

Broadly speaking, the frequency response of the Fuzz Face is not very innovative—it just removes some bass and keeps all the highs, which contributes to powerful distortion. Other fuzz pedals like the [Big Muff Pi have a more distinctive frequency response](/posts/big-muff-pi-analysis#link41) that can shape the tone in a more innovative way.

<img src="images/fuzz-face-frequency-response.png" alt="fuzz face frequency response" style="width:100%;">

This last image below shows in red the typical output signal, characterized by an asymmetric waveform and hard clipping when the fuzz potentiometer is maxed. The large amount of gain will clip the signal easily, creating large amounts of higher harmonic content. Note that the output signal is not completely flat when it clips (it is slightly tilted); this feature adds more character to the sound.

<img src="images/fuzz-face-output-signal.png" alt="fuzz face output signal" style="width:100%;">

## **7. Building the Perfect Fuzz.** {#building-the-perfect-fuzz}

The Fuzz Face circuit has 9 components. It seems like simple stuff, and in principle it is, but the actual implementation of the pedal has plenty of black magic and mystery associated with it, and it takes a lot of effort to get things sounding just right.

[We have created a project](/posts/germanium-fuzz) so you can build the perfect Fuzz with all the knowledge and experience that we have while keeping the tweaks and character that make this vintage pedal distortion sound round and harmonically pleasant.

<img src="images/perfect-fuzz-face.jpg" alt="the perfect fuzz face" style="width:100%;">

## **8. Resources.** {#link7}

- [The Technology of the Fuzz Face](http://www.geofex.com/article_folders/fuzzface/fftech.htm) by R.G. Keen.
- [Fuzz Face Description](http://screaminfx.com/tech/what-is-the-best-fuzz-pedal.htm) by ScreaminFX.
- [Discussion Paper About Fuzz Face Batteries](http://www.dingotone.com/wordpress/wp-content/uploads/2012/06/Discussion-about-fuzzface-batteries-V1.pdf) by DingoTone.com.
- [Arbiter Fuzz Face](http://fuzzcentral.ssguitar.com/fuzzface.php) by Fuzzcentral.


PSpice models used for AC128 Fuzz Face simulation:

```text
- AC128 with β = 85
.MODEL GERPNP_LOWGAIN PNP(IS=85.8N BF=85.000 NF=1.000 VAF=102.207
+IKF=9.981M ISE=0.435N NE=1.200 BR=20.000 NR=1.000 VAR=20.000
+IKR=1.248M ISC=120.8N NC=1.200 RB=173.312 IRB=5.000U RBM=43.328
+RE=20.000 RC=60.000 CJE=6.000P VJE=0.400 MJE=0.400 TF=0.150U
+XTF=9.996 VTF=2.000 ITF=9.983M PTF=1.000 CJC=3.750P
+VJC=0.600 MJC=0.330 XCJC=0.650 TR=2.865U
+CJS=0.0 VJS=0.700 MJS=0.500 XTB=1.000 EG=0.670
+XTI=4.000 KF=5.000F AF=1.000 FC=0.750)
.END
```


```text
- AC128 with β=120.
.MODEL GERPNP_HIGHGAIN PNP(IS=120.8N BF=120.000 NF=1.000 VAF=102.207  
+IKF=9.981M ISE=0.435N NE=1.200 BR=20.000 NR=1.000 VAR=20.000  
+IKR=1.248M ISC=120.8N NC=1.200 RB=173.312 IRB=5.000U RBM=43.328  
+RE=20.000 RC=60.000 CJE=6.000P VJE=0.400 MJE=0.400 TF=0.150U  
+XTF=9.996 VTF=2.000 ITF=9.983M PTF=1.000 CJC=3.750P  
+VJC=0.600 MJC=0.330 XCJC=0.650 TR=2.865U  
+CJS=0.0 VJS=0.700 MJS=0.500 XTB=1.000 EG=0.670  
+XTI=4.000 KF=5.000F AF=1.000 FC=0.750)  
.END
```


My sincere appreciation for D. Clark's support. Thanks for reading; all feedback is appreciated.