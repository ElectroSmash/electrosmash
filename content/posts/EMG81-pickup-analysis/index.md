---
title: EMG81 Pickup Analysis
date: 2026-12-18
draft: false
description: Electronic analysis of the EMG81 active humbucker guitar pickup
summary: Electronic analysis of the EMG81 active humbucker guitar pickup
tags:
  - EMG81
  - EMG
  - humbucker
  - guitar
  - pickup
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

The EMG81 is an active humbucker guitar pickup manufactured by EMG Inc. It was developed in 1979 along with the EMG85 and released in 1981. The construction is similar to traditional U-shaped rail pickups with ceramic magnets.

<img src="images/emg81-intro.jpg" alt="EMG81 pickups" style="width:75%;">

The EMG81 is commonly used in the bridge position, giving high-end cut and fluid sustain. It has a three-pin header output which makes it easy to replace and mod without soldering. The EMG81 has two variants:

- **EMG81TW** features two separate pickups and preamps in a single pickup housing, allowing for single-coil and humbucking configurations.
- **EMG81-X** provides increased headroom, giving the voicing an organic and open tone while still maintaining clarity and response.

**EMG81 Pickup Specifications:**
- Resonant Frequency: 2.25 kHz.
- Average/Max Output Voltage: 1.25/1.75 V.
- Noise: -91 dBV.
- Output Impedance: 10 kΩ.
- Current Consumption: 80 μA.

**Coil Specifications:**
- Magnet: Ceramic 56x3x13 mm.
- Wire: 0.06 mm PE.
- Core: 54x3x12.5 mm solid steel.
- Coil: 4.18 kΩ (one coil), wax potted, approx. 5500–6000 turns, h = 7.5 mm.
- Bobbin: 64x13x9 mm (or with _tube legs_ 12.2 mm).

## **Table of Contents:**

- [1. Humbucker Pickups.](#humbuckers)
- [2. EMG81 Schematic.](#schematic)
  - [2.1 EMG81 Voltage Gain.](#voltage-gain)
- [3. EMG81 Frequency Response.](#frequency-response)
- [4. Electronic Humbucker Unbalance.](#unbalance)
- [5. Bajaman Active Pickup.](#bajaman)
- [6. Resources.](#resources)

## **1. Humbucker Pickups.** {#humbuckers}

The passive humbucker pickup was invented by Joseph Ray Butts (U.S. Patent 2,892,371) and Seth Lover from Gibson (U.S. Patent 2,896,491). It is composed of two coils wound in reverse relative to one another with the magnetic rails opposite in polarity in each winding. Ambient hum from power-supply transformers or radio frequencies reaches the coils as common-mode noise (inducing an electrical current with the same magnitude in each coil). Because the windings are reversed in each pickup coil, the hum signals are canceled (they are equal and in anti-phase).

A humbucker pickup senses a wider section of the string than a single-coil pickup and generally results in a less bright, smoother, and _fatter_ tone compared to single coils.

There are several configurations:

- **Wired in Series**: The most common setup. The overall inductance/resistance of the pickup is increased, which lowers its resonant frequency and attenuates the higher frequencies, giving a less trebly tone. The resulting signal output by the pickup is doubled in amplitude, making it more able to overdrive the early stages of the amplifier.
- **Wired in Parallel**: The equal common-mode hum interference is canceled, while the string variation signal sums. This method has a more neutral effect on resonant frequency; mutual capacitance is doubled and inductance/resistance is halved. The resulting tone is brighter, closer to a single-coil tone while keeping hum-canceling. A humbucker wired in parallel has about 30% less output than the same pickup wired in series.
- **Split Mode**: This wiring option shuts off one of the coils, resulting in a single-coil pickup. Hum canceling is lost.
- **Wiring Out-of-Phase**: The electrical connection of two coils in either series or parallel with the signal polarities combined in a way that cancels out part of the signal (usually low frequencies).
- **Unbalanced Winding**: Most humbuckers have their own degree of coil mismatch to achieve their signature sound. The more unbalanced they are, the more harmonic content they have, though they can also start to bring in single-coil hum.

**Active Pickups:**

Active pickups incorporate electronic circuitry, usually including a preamp and filters for tone modeling. Active pickups are relatively unaffected by cables and the input characteristics of subsequent devices, and generally tend to have a smooth and even response:

- They give higher output levels, more _headroom_, and greater dynamic range.
- They are less affected in tone by the amplifier/pedal input characteristics.
- They require an electrical power source (usually one or two 9 V/18 V batteries) to operate.

## **2. EMG81 Schematic.** {#schematic}

The EMG81 active pickup circuit is a simple differential amplifier:

<img src="images/emg81-schematic.jpg" alt="EMG81 Circuit Schematic" style="width:75%;">

A differential amplifier amplifies the voltage difference between two coils, but it does not amplify the single-coil common-mode hum voltage. Using an op-amp as a core, the circuit achieves high differential-mode gain, good input impedance, and low output impedance, which reduces pickup loading and tone sucking when connected to the next pedal or amp stage.

- The set-current resistor R8 programs the input bias current, input offset current, quiescent power consumption, slew rate, input noise, and gain-bandwidth product. The 1 MΩ value sets the current draw to 80 μA for very long battery life.
- Diode D1 protects the device against reverse-polarity connections.

<img src="images/emg81-layout.jpg" alt="EMG81 layout" style="width:100%;">

The schematic is hard to trace since it is totally encapsulated in epoxy in the baseplate of the EMG81. The circuit is implemented using a single-layer PCB with SMD components.

<img src="images/emg81-guts.jpg" alt="EMG81 Guts" style="width:100%;">

The coils are wired in a differential mode, so it is close to a parallel topology because the outputs of the two coils are summed together, but they do not interact the way passive parallel coils do, so DC resistance and inductance are not halved.

### **2.1 EMG81 Voltage Gain.** {#voltage-gain}

The op-amp is labeled with the EMG private IC number _EMG001_, though it appears to use the National Semiconductor LM4250 part because of its low standby power consumption (500 nW). The design is indeed very close to the datasheet circuit _x5 Difference Amplifier_.

<img src="images/lm4250-differential-amplifier.jpg" alt="LM4250 Differential Amplifier" style="width:50%;">

In the classic differential amplifier, the common-mode and differential gains are calculated as:

$$I_1 = \frac{V_{cm} - \frac{V_d}{2} - V_{out}}{R_1 + R_2}$$

$$I_2 = \frac{V_{cm} + \frac{V_d}{2}}{R_3 + R_4}$$

$$V_{(-)} = V_{out} + R_2 \cdot I_1$$

$$V_{(+)} = R_4 \cdot I_2$$

Setting V(+) = V(-):

$$V_{out} = V_{cm}\left(\frac{R_1 R_4 - R_2 R_3}{R_1(R_3 + R_4)}\right) + \frac{V_d}{2}\left(\frac{R_1 R_4 + R_2 R_3 + 2 R_2 R_4}{R_1(R_3 + R_4)}\right)$$

The two main factors multiplying Vcm and Vd are the common-mode gain Gcm (or hum gain) and the differential gain Gd (or signal gain):

$$G_{cm} = \frac{R_1 R_4 - R_2 R_3}{R_1(R_3 + R_4)}$$

$$G_d = \frac{1}{2} \frac{R_1 R_4 + R_2 R_3 + 2 R_2 R_4}{R_1(R_3 + R_4)}$$

With these equations, the common-mode rejection ratio (CMRR) can be defined easily:

$$\mathrm{CMRR} = 20\log\left(\frac{G_d}{G_{cm}}\right)$$

The CMRR shows the rejection in dB for hum noise.

In the classic balanced differential amplifier topology, the resistor values are selected so that R1 * R4 = R2 * R3, simplifying the equations:

$$G_{cm} = 0$$

(In practice, due to component limitations, this value can be considered less than -30 dB.)

$$G_d = \frac{R_2}{R_1}$$

$$\mathrm{CMRR} = 20\log\left(\frac{G_d}{G_{cm}}\right) = 20\log\left(\frac{\frac{R_2}{R_1}}{0}\right) = \infty$$

This gives good differential gain (5), low hum voltage gain (0), and maximum CMRR.

In the EMG81 circuit, the topology is deliberately imbalanced for tone modeling purposes, with R2 = 0 and R4 = R4 // R5 = 68 kΩ. Substituting these values into the general equations:

$$G_{cm} = \frac{R_1 R_4}{R_1 R_4} = 1 \quad (0\,\mathrm{dB})$$

$$G_d = \frac{1}{2}\left(1 + \frac{2 R_2}{R_1}\right) = 5.5 \quad (14.8\,\mathrm{dB})$$

$$\mathrm{CMRR} = 20\log\left(\frac{G_d}{G_{cm}}\right) = 20\log\left(\frac{5.5}{1}\right) = 14.8\,\mathrm{dB}$$

The numbers show that the EMG design does not reject hum as well as the classic balanced design. This does not make much difference to overall noise-canceling efficiency—14.8 dB of hum rejection is still respectable. As a rule of thumb in audio, 10 dB of hum rejection is quite noticeable, 20 dB is very good, and 30 dB and above is ideal.

**EMG81 Output Impedance**

The output impedance is defined by R7, whose value is 10 kΩ.

## **3. EMG81 Frequency Response.** {#frequency-response}

The resonant peak of a coil is modified (shifted, attenuated, or enhanced) depending on the load attached to it. There are [several](http://www.sugardas.lt/~igoramps/article57.htm) detailed articles explaining how pickup resonance is altered by load. In general, lower load values shift the resonant peak down in frequency, while higher values produce a more pronounced resonance at a higher frequency for a brighter-sounding pickup.

In the EMG81 circuit, each coil _sees_ a different equivalent circuit from its output to ground. These external loads consist of resistance and capacitance from the coil outputs to ground.

In passive pickups, the guitar pots, cable capacitance, and amp input impedance form an interactive system that modifies coil response. On active pickups, thanks to the buffering properties of the differential amplifier, the response is less affected by these factors.

The lack of a series resistor at the non-inverting input (+) shifts fres to higher frequencies, giving a more single-coil-like sound. Coupling capacitors C1 and C2 form a high-pass filter around 241 Hz, which additionally removes hum and sub-bass harmonics.

<img src="images/emg81-frequency-response.png" alt="EMG81 Frequency Response" style="width:100%;">

In the graph above, the signal at each coil output is shown in blue/red along with the circuit output in orange. Unbalancing the differential amplifier is the simplest way to do tone modeling—that is, shifting the resonant frequency of each coil differently so they are amplified across a wider spectrum of frequencies, or _double resonance_. This enrichment is traded for less hum canceling, which is acceptable within reasonable limits.

With this design topology, it is easy to create multiple humbucker models with distinct tonal signatures just by changing a few values in the circuit, using the same PCB and even the same coils across different models.

For this simulation, the equivalent model of a coil uses R = 4.2 kΩ, L = 5 H, and C = 500 pF. It is shown in the graph above in purple in an isolated response configuration (without any load).

<img src="images/humbucker-model.jpg" alt="Coil Model" style="width:50%;">

The real pickup coil equivalent model can be described electrically as an ideal inductance L in series with an ohmic resistance R, in parallel with a winding capacitance C:

- Inductance is the most important parameter—ranging from 1 H for a low-output single-coil pickup up to around 9 H for high-output humbuckers. It depends on the number of turns and the physical shape of the coils.
- Characteristic resistance typically ranges from 1 kΩ to 15 kΩ, depending on turn count and wire diameter.
- Distributed capacitance sits effectively in parallel with the coil inductance.

Together, these factors form a tuned circuit with a well-defined resonant frequency. Typical frequency response shows a smooth resonant peak in the upper midrange, from 1 kHz (humbuckers) to 8 kHz (single coils). This peak accounts for roughly 90% of a pickup's tonal character.

The resonant frequency fres of the coil can be calculated as:

$$f_{res} = \frac{1}{2\pi\sqrt{L \cdot C}} = \frac{1}{2\pi\sqrt{5\,\mathrm{H} \cdot 500\,\mathrm{pF}}} = 3.1\,\mathrm{kHz}$$

It shapes the audio character of the pickup: at 2 kHz the sound is warm and mellow, at 3 kHz brilliant or present, at 4 kHz piercing, and at 5 kHz or higher brittle and thin.

Other common values for guitar coils are:

- Typical Single-Coil: R = 5 kΩ, L = 2 H, C = 100 pF, fres = 9.2 kHz
- Typical Humbucker: R = 15 kΩ, L = 10 H, C = 200 pF, fres = 3.6 kHz

## **4. Electronic Humbucker Unbalance.** {#unbalance}

Humbucker pickups are usually unbalanced during manufacturing by winding each coil with a different number of turns or using a specific winding pattern (even, scattered, random, etc.) to produce a distinct tonal response.

The DiMarzio _Dual Resonance_ patent (US4501185) claims that winding coils with the same number of turns but different wire gauges emphasizes 60 Hz hum cancellation without affecting higher hum harmonics that may contribute to desired tonal qualities. Moreover, because of the impedance difference between coils, the overall frequency response can be selectively tailored for tone modeling.

Modern active pickup manufacturers like EMG or Seymour Duncan found ways to reduce mass-production costs, build a signature sound, and create dual resonance by keeping both coils mechanically equal while unbalancing them electronically:

> Seymour Duncan Blackouts: _"Active humbuckers use unbalanced inputs in a differential preamp. The problem is, an unbalanced differential preamp is not very effective at canceling hum. Our engineers figured out how to capture the tone that players want in an active design, but using balanced inputs. The result is 12dB to 14dB less noise, plus more lows, more highs, and more output. Simply put, Blackouts have more tone than other active pickups."_

This description from Seymour Duncan aligns closely with the EMG81 circuit analysis. Designing unbalanced preamps can enrich tone and widen frequency response, at the cost of higher common-mode hum voltage gain.

## **5. Bajaman Active Pickup.** {#bajaman}

Bajaman proposed a DIY project inspired by the EMG81 active circuit, modifying resistor values in the preamp to create a different tonal response. Bajaman designed a balanced differential amplifier with higher bias resistances (R4 and R5) of 1 MΩ and a feedback resistor R3 of 500 kΩ.

<img src="images/bajaman-active-schematic.jpg" alt="Bajaman Active Pickup Schematic" style="width:100%;">

- The coils are loaded with approximately 500 kΩ, giving a tone similar to most Gibson pickups used in Les Pauls and 335s (which use 500 kΩ volume pots), with more brightness because fres is higher and more pronounced than in the EMG81.
- Voltage gain is increased to 16x or 24 dB (Gdif = R3 / R1), making the EMG81 feel comparatively lifeless. Noise cancellation is better than in the EMG81 due to the balanced topology, though the double-resonance effect pursued by EMG is lost.

<img src="images/bajaman-frequency-response.png" alt="Bajaman frequency response" style="width:100%;">

- Coupling capacitors C1 and C2 can be decreased for more high-end response or increased for more bass:

<img src="images/bajaman-frequency-response-caps.png" alt="Bajaman frequency response caps" style="width:100%;">

## **6. Resources.** {#resources}

- [Seymour Duncan Wiring Information.](http://www.seymourduncan.com/images/schematics/501005-110.pdf%20)
- [Free Stompboxes Thread EMG81.](http://freestompboxes.org/viewtopic.php?f=3&t=880) (requires registration)
- Music Electronics Forum EMG81 [Thread 1](http://music-electronics-forum.com/t9095/) and [Thread 2](http://music-electronics-forum.com/t2145/).
- [Frequency Response for Guitar Pickups](http://www.syscompdesign.com/assets/images/appnotes/guitar-pickups.pdf).
- [The Secrets of Electric Guitar Pickups](http://buildyourguitar.com/resources/lemme/) by BuildYourGuitar.
- [Active Pickups Theory and Practice](http://guitar.ru/articles/pickup/sound-pickup_318.html) (in Russian).

Thanks for reading; all feedback is appreciated.

Some Rights Reserved; you are free to copy, share, remix, and use all material.  
Trademarks, brand names, and logos are the property of their respective owners.