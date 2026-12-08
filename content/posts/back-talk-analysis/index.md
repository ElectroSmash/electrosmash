---
title: Back Talk Reverse Delay Analysis
date: 2026-12-08
draft: false
description: Electronic analysis of the Back Talk Reverse Delay guitar pedal
summary: ""
tags:
  - 
categories:
  - Audio Electronics
author: ElectroSmash
---

{{< katex >}}

The Back Talk Reverse Delay pedal is part of the *Miscellaneous Series Effects* released in 2001 by Danelectro. Built in a sturdy die-cast enclosure and running on a 9V supply, it is a cost-effective, fully digital reverse delay, capable of producing anything from subtle delay effects to psychedelic oscillating sounds.

![Back Talk Reverse Delay PCBs](images/back-delay-reverse-delay-pcbs.png)

## **Table of Contents:**

- [1. The Reverse Delay Effect](#reverse-delay)
  - [1.1 Control Knobs](#controls)
- [2. Back Talk Reverse Delay Circuit](#circuit)
  - [2.1 Analog PCB](#analog)
    - [2.1.1 Voltage Bias](#bias)
    - [2.1.2 Input Buffer](#input)
    - [2.1.3 Output Buffer](#output)
  - [2.2 Digital PCB](#digital)
    - [2.2.1 Power Supply](#power)
    - [2.2.2 Power On Reset](#reset)
    - [2.2.3 Potentiometers & Footswitch ADC](#adc)
    - [2.2.4 Audio Codec](#codec)
    - [2.2.5 Memory Management](#memory)
- [3. Clone](#clone)
- [4. Resources](#resources)

## **1. The Reverse Delay Effect** {#reverse-delay}

The concept behind a reverse delay device is simple: the input signal is passed through a memory buffer, where it is delayed for a short time and then played back in reverse.

Mixing the reverse-delayed sound with the original signal produces a single repeat following the original sound. Feeding a percentage of the delayed signal back into the input produces a repeating echo effect, where each subsequent echo is a little quieter than the previous one.

If the feedback gain is greater than unity, the echoes will build up in level rather than decay, resulting in an uncontrollable, psychedelic howl.

![Back Talk Reverse Delay Signal Diagram](images/back-delay-diagram.png)

To illustrate the operation, a sawtooth signal is used as the guitar input signal:

1. Original sawtooth input waveform.
2. The waveform is chopped into sections according to the pedal controls.
3. Each section is reversed and delayed.
4. Finally, the original waveform (blue) and the reverse-delayed waveform (green) are blended to create the effect.

![Back Talk Reverse Delay Signal](images/back-talk-signal.png)

### **1.1 Reverse Delay Back Talk Control Knobs** {#controls}

The pedal has three control knobs: Mix, Speed, and Repetitions.

- **Mix:** Controls the blend between the original *dry* signal and the *wet* processed signal, allowing more or less of the original sound to be heard.
- **Repetitions:** Sets the number of times the sampled delayed signal is repeated, creating an echo effect and controlling its depth.
- **Speed:** Adjusts the sample delay window, determining how much time the signal is delayed and the duration of the delay.

The following figure illustrates the reverse delay effect applied to two sawtooth signals using different Speed settings:

![Back Talk Reverse Delay Speed Knob](images/back-talk-speed.png)

## **2. Back Talk Reverse Delay Circuit** {#circuit}

The circuit is implemented on two PCBs: the *Analog PCB* and the *Digital PCB*, connected through a 7-pin connector.

The input signal enters the pedal through the Analog PCB, where it is buffered and prepared for digital processing. After the digital effect is applied on the Digital PCB, the signal is sent back to the Analog PCB for final buffering before reaching the output.

![Back Talk Reverse Delay Exploded View](images/back-delay-reverse-delay-exploded-view.png)

### **2.1 The Analog PCB Circuit** {#analog}

The small input/output buffer board is a single-layer PCB containing three stages: the Voltage Bias, Input Buffer, and Output Buffer.

<img src="images/back-delay-reverse-delay-analog-board.png" alt="Back Talk Reverse Delay Analog PCB" style="width:40%;">

The circuit is based on the [JRC4558 dual op-amp](/jrc4558-analysis). One half is used as the Input Buffer and the other as the Output Buffer. The 7-pin connector sends and receives signals between this PCB and the Digital Board.

![Back Talk Reverse Delay Analog Board Circuit](images/back-talk-analog-pcb-circuit.png)

#### **2.1.1 Voltage Bias Block** {#bias}

The Voltage Bias Block provides the voltage levels required by the 4558 dual op-amp and electrical protection against reverse-polarity supply connections.

![Back Talk Reverse Delay Voltage Bias](images/back-talk-voltage-bias.png)

- The resistor divider (R114, R115) generates +2.4 V from the +4.8 V supply. Their junction is decoupled to ground by the large electrolytic capacitor C907 (100 µF), which removes supply ripple.
- Diode D101 protects the pedal against reverse-polarity connections.
- The stereo input jack acts as an on/off switch, connecting the battery's negative terminal to ground when the guitar cable is plugged in.

#### **2.1.2 Input Buffer Stage** {#input}

The Input Buffer provides high input impedance, frequency filtering, and voltage gain. It preserves signal integrity and prepares the signal for digitisation.

![Back Talk Reverse Delay Input Buffer](images/back-talk-input-buffer.png)

Ignoring capacitors C3 and C4 for the moment, the non-inverting amplifier gain is:

$$
G_v = 1+\frac{R_6}{R_7}
=1+\frac{47\,k\Omega}{18\,k\Omega}
\approx 3.61
$$

Capacitors C3 and C4 create a band-pass filter, combining low-pass and high-pass sections:

- **Low-pass:** R6-C3 network.

$$
f_c=\frac{1}{2\pi R_6 C_3}
$$

- **High-pass:** R7-C4 network.

$$
f_c=\frac{1}{2\pi R_7 C_4}
$$

This band-pass filter is similar to the [non-inverting amplifier in the Tube Screamer](/tube-screamer-analysis#non-inverting). It adds a subtle honky tone, but its main purpose in a digital effect is to limit excess bass and treble before analogue-to-digital conversion.

- The C5-R8-R10 network, together with the 4558 input impedance (Zin = 50 MΩ), also creates a high-pass filter to remove the DC component from the input signal.
- Resistor R9, connected from the input jack to ground, is a pull-down resistor that prevents popping sounds when the pedal is switched on. It also determines the maximum input impedance of the pedal.

#### **2.1.3 Output Buffer Stage** {#output}

The Output Buffer provides low output impedance, filtering, and some voltage gain, preserving signal integrity before the signal reaches the output.

![Back Talk Reverse Delay Output Buffer](images/back-talk-output-buffer.png)

The op-amp is configured as an inverting amplifier. C6 smooths high-frequency harmonics, while C8 acts as a bass-cut filter, reducing excessive low-frequency content delivered to the next stage.

### **2.2 The Digital PCB Circuit** {#digital}

The two-layer PCB can be divided into several functional blocks: Power Supply, Potentiometers & Footswitch ADC, Audio Codec, and Memory Management.

![Back Talk Reverse Delay Digital PCB](images/back-delay-reverse-delay-digital-board.png)

The circuit is based on the 8-bit Atmel AT90S1200 microcontroller, which manages several peripherals. The input signal from the Analog Board is digitised by the PCM3500E Audio Codec. The resulting data is processed by the microcontroller using external RAM to generate the reverse delay effect.

Finally, the processed digital signal is converted back to analogue by the PCM3500E Codec. Two linear voltage regulators provide 5.0 V and 3.6 V supplies for the different circuit sections.

![Back Talk Reverse Delay Digital Board Circuit](images/back-delay-digital-board-circuit.png)

#### **2.2.1 Power Supply Stage** {#power}

The Power Supply Stage consists of two Holtek voltage regulators, which provide the supply voltages required by the different circuit sections.

![Back Talk Reverse Delay Power Supply](images/back-talk-power-supply.png)

- The IC5 HT7550 is a three-terminal, 5 V / 100 mA low-dropout CMOS linear voltage regulator.
- The 9 V battery supply and the 5 V output are decoupled to ground by several capacitors: C9, C8, C29 (4.7 µF), C30 (4.7 µF), and C5 (100 µF). These capacitors remove ripple from the supply voltage.
- The R14-C41 network generates a +4.8 V *Slow* supply, used only by the 4558 dual op-amp and the HC4066 analogue switch. Capacitor C41 provides a smooth supply ramp during charging and discharging:

$$
t=5RC
$$

$$
t=5\cdot100\,\Omega\cdot10\,\mu F
=5\,ms
$$

- The IC4 HT7136 is a three-terminal, 3.6 V / 30 mA low-dropout CMOS linear voltage regulator, supplying the Audio Codec.
- The 9 V battery supply and the 3.6 V output are decoupled to ground by capacitors C7, C10, and C6 (100 µF), removing ripple from the supply voltage.

#### **2.2.2 Power On Reset Circuit** {#reset}

It is important to keep the system under control during start-up. Otherwise, the microcontroller may initially operate in an unpredictable state.

![Back Talk Reverse Delay Power On Reset](images/back-talk-por.png)

The Power-On Reset circuit asserts a reset signal whenever the Vcc supply falls below a reset threshold. The reset timeout period can be adjusted using C42. Reset remains asserted for an interval determined by C42 after Vcc has risen above the threshold voltage.

#### **2.2.3 Potentiometers & Footswitch ADC Block** {#adc}

The VR3 Mix, VR1 Speed, and VR2 Repetitions 3K3 potentiometers, together with the pedal footswitch SW1, are read by the microcontroller through an external analogue-to-digital converter, IC7 TLC0834C.

![Back Talk Reverse Delay ADC](images/back-talk-adc.png)

The microcontroller does not have enough integrated ADC channels to read all the analogue levels from the potentiometers and footswitch. To handle these inputs while saving the microcontroller's resources, the Texas Instruments TLC0834C ADC is used. The conversion results are sent to the microcontroller over a single serial data line.

- D-latches from IC10 HC373 multiplex Port B of the microcontroller, keeping these lines available for other purposes.

#### **2.2.4 Audio Codec** {#codec}

The Audio Codec is a single chip that converts the guitar's analogue input into a digital serial signal for the microcontroller. It also converts the processed digital signal from the microcontroller back into analogue.

The Codec therefore contains both an analogue-to-digital converter (ADC) and a digital-to-analogue converter (DAC), running from the same 11.286 MHz clock.

![Back Talk Reverse Delay Audio Codec](images/back-talk-audio-codec.png)

The Burr-Brown PCM3500E contains 16-bit Delta-Sigma ADC and DAC sections, with a sampling frequency of 22.05 kHz:

$$
f_s=\frac{11.286\,MHz}{512}
\approx22.05\,kHz
$$

The chip also includes an anti-aliasing filter, a digital high-pass filter for DC blocking, and an output low-pass filter to improve performance.

The *dry* input signal is digitised by the ADC section of the PCM3500 and sent serially to the microcontroller. The microcontroller processes the data, adding the reverse delay effect. Finally, the *wet* signal is converted back to analogue by the DAC section of the PCM3500.

- Using the HC4066 analogue switch, controlled by the microcontroller, the input signal can bypass all digital processing and go directly to the output when the pedal is switched off.
- The power LED D1 turns on when the footswitch is pressed, indicating whether the effect is active.

#### **2.2.5 Memory Management** {#memory}

All delay-based pedals need some mechanism to store audio so that it can be played back later as a delayed version. This can be magnetic tape in older purely analogue effects, capacitors in Bucket Brigade Device (BBD) circuits, or RAM in fully digital pedals.

The two ISS RAM chips each provide 32K × 8 bits of memory. They can be combined to create a 32K × 16-bit memory system.

The Audio Codec works at 16 bits with a sampling frequency of 22.05 kHz. With this configuration, the memory system can store:

$$
t=\frac{32768}{22050}
\approx1.45\,s
$$

In the Back Talk pedal, the main hardware bottleneck is managing two 28-pin memory chips with a limited number of available microcontroller lines. To solve this, 16 D-type latches are used to extend the number of available lines by multiplexing Port B of the microcontroller.

![Back Talk Reverse Delay Memory Management](images/back-talk-memory.png)

The microcontroller receives the digitised guitar signal from the PCM3500 Audio Codec in serial mode. The data is processed and sent in parallel to the RAM memory through the HC373 D-latches. IC9 drives the address lines, while IC8 manages the memory I/O lines.

Depending on the user potentiometers (Mix, Speed, and Repetitions), the microcontroller applies different adjustments to the feedback, memory buffer depth, and mixing algorithm.

- The HC137 3-to-8 line decoder enables the latches and also extends the available address lines for the memory. Diodes D3, D4, D5, and D6 adjust logic levels between components.
- IC12 HC368 hex inverting buffers adapt the logic levels to negative logic to control the ICs.

## **3. Back Talk Reverse Delay Clone** {#clone}

After examining the circuit and Danelectro's approach to this pedal, it becomes clear that building a reverse-engineered clone would be quite challenging.

Despite the relatively complex PCB layout and the use of surface-mount components, some of which are now obsolete, the main obstacle is the microcontroller source code, which is not available.

The hardware design also indicates that the program code must be complex. Serial data handling for the Audio Codec and ADC, together with the management of 24 latches, two memory chips, and a decoder for real-time signal processing, is not a trivial task.

Nevertheless, this is a useful learning exercise for understanding how commercial manufacturers design DSP-based pedals. It can provide valuable ideas for your own designs.

## **4. Resources** {#resources}

- [Danelectro pedals](https://web.archive.org/web/20220504054741/http:/en.wikipedia.org/wiki/Danelectro) in Wikipedia.
- [Pulldown Resistors](http://www.muzique.com/news/pulldown-resistors/) by AMZFX.
- [Pulldown Resistors vs Input Impedance](http://www.muzique.com/news/pulldown-resistor-vs-input-impedance/) by AMZFX.
- [Sequencer Delay Masterclass](http://www.soundonsound.com/sos/jul03/articles/sequencerdelay.asp) in Sound on Sound.
- [Practical Modeling of Bucket-Brigade-Device Circuits](http://dafx10.iem.at/papers/RaffelSmith_DAFx10_P42.pdf) by C. Raffel & J. Smith.


Thanks for reading. All feedback is appreciated.
