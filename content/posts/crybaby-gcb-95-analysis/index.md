---
title: Dunlop CryBaby GCB-95 Circuit Analysis
date: 2026-12-01
draft: false
description: Electronic analysis of the Dunlop CryBaby GCB-95 Wah-Wah guitar pedal
summary: ""
tags:
  - Dunlop
  - Crybaby
  - GCB95
  - Analysis
  - Guitar
  - Pedal
  - Study
categories:
  - Audio Electronics
author: ElectroSmash
---
{{< katex >}}

The Dunlop Crybaby is a Wah-Wah pedal released around 1982. The pedal is a copy of the original VOX model made by VOX/Thomas Organ Co in 1970. The effect is basically a bandpass filter, it boosts the resonant frequency around 750Hz attenuating above and below harmonics. The rocketing action of the pedal shifts the resonant frequency up and down.

Due to the great success of the pedal, being maybe the most sold guitar pedal of all times, Dunlop produced several versions of the Wah-Wah and signature models adding enclosure customization and small circuit modifications. This study is focused on the first model, the Dunlop Crybaby GCB-95 which is considered to have the classic wah tone.

<img src="images/dunlop-crybaby-pedal.jpg" alt="dunlop-crybaby-pedal" style="width:70%;">

## **Table of Contents:**

- [1. The Wah-Wah Effect.](#link1)
- [2. The Dunlop Cry Baby GCB-95 Circuit.](#link2)
  - [2.1 Dunlop CryBaby Wah GCB-95 Guts / PCB Layout.](#link21)
  - [2.2 Dunlop Cry Baby GCB-95 Frequency Response.](#link22)
  - [2.3 Dunlop CryBaby GCB-95 VS. VOX V847 Differences.](#link23)
  - [2.4 Dunlop CryBaby GCB-95 Circuit Bias.](#link24)
  - [2.5 Dunlop Cry Baby GCB-95 Components Part List / Bill of Materials.](#link25)
- [3. Power Supply.](#link3)
- [4. Input Buffer.](#link4)
- [5. Active Filter.](#link5)
- [6. Output Stage.](#link6)
- [7. How the Dunlop Cry Baby GCB-95 works.](#link7)
- [8. Dunlop Cry Baby GCB-95 Wah Modifications.](#link8)
- [9. Resources.](#link9)

## **1. The Wah-Wah Effect.** {#link1}

The Wah-Wah pedal was invented in November 1966 by Lester Kushner and Brad Plunkett working at Warwick Electronics, a division of Whirlpool that owned Thomas Organ Company and Vox. Thomas Organ patented the Wah circuit design but by the time the patent was granted, there were already dozens of copies of the pedal in the market. Enforcing the patent was too expensive so no attempt was made to stop the knockoffs.

Dunlop started manufacturing the Cry Baby GCB-95 in 1982, copying the original VOX design under license, becoming the most sold pedal of all times. Dunlop Wah-Wahs models are: GCB-95, GCB-95F Classic, GCB-95Q, GCB-535Q, EW-95V, 105Q Bass and 1999 Purple, White, Red or Gray Limited Edition.

Signature models include: JH-1 Jimi Hendrix, JH-1FW Jimi Hendrix Fuzz Wah, DB-01 Dimebag Darrel, ZW-45 Zakk Wylde, SC-95/SW-95 Slash Signature, EVH Signature, KH-95 Kirk Hammett, JC-95 Jerry Cantrell, etc...

![cry-baby-wah-signature-models](images/cry-baby-wah-signature-models.jpg)

## **2. The Dunlop Cry Baby GCB-95 Circuit.** {#link2}

The Dunlop [Cry Baby GCB-95 schematic](images/cry-baby-wah-gcb-95-schematic.png) can be broken down into four blocks: Power Supply, Input Buffer, Active Filter and Output Stage.

![cry-baby-wah-gcb-95-schematic-parts-small](images/cry-baby-wah-gcb-95-schematic-parts.jpg)

The circuit is undoubtedly inspired on the [VOX V847](/vox-v847-analysis). One of the major concerns of the original VOX design was the tone sucking due to the low input impedance of the Input Stage which was 69.5KΩ. Dunlop fixed this problem adding a buffer which raises the input impedance to 1MΩ preserving the guitar original tone. Besides the Input Buffer there are only two changes in the circuit:

- R4 size is reduced (from 510Ω to 390Ω): creating a slightly higher voltage gain in the Q1 stage.
- R8 is also reduced (from 100KΩ to 82KΩ): this change just varies a bit the bias of Q1, not affecting the tone at all. It is just a component resource change.

The design is built using 3 cascaded transistor stages with a couple of passive components and an inductor; the simple circuit makes the power consumption below 1mA.

The gist of the design remains in how the resonant frequency of an LC filter made up of a fixed inductor L1 and a fixed capacitor C2 can be changed using a variable resistor VR1.

### **2.1 Dunlop CryBaby Wah GCB-95 Guts / PCB Layout.** {#link21}

Before 1990 all Dunlop Wah pedals had wires between the jacks and the circuit board. In mid-1990 Dunlop changed the PCB design and started mounting the jacks directly on the PCB. Also, from mid-1991 onwards, a buffer circuit was added before the actual wah circuit (it is there if your PCB says "Rev F" or higher).

![cry-baby-wah-gcb-95-guts-before1990](images/cry-baby-wah-gcb-95-guts-before1990.jpg)

![cry-baby-wah-gcb-95-guts-after1990](images/cry-baby-wah-gcb-95-guts-after1990.jpg)

The current revision looks much like the models that have been running since mid-1992. For more detailed info about the different versions of the circuit you can check the [StinkFoot](http://stinkfoot.se/archives/546) website.

![dunlop-crybaby-gcb95-pcb](images/dunlop-crybaby-gcb95-pcb.jpg)

The single layer PCB fits without problems inside the big pedal enclosure using through-hole components.

### **2.2 Dunlop Cry Baby GCB-95 Frequency Response.** {#link22}

The frequency response is characterized by a resonant peak centered in 750 Hz (with the variable resistor VR1 at mid position). The peak sweeps up and down from 450 Hz to 1.6 kHz. The selected frequencies are amplified up to 18dB while the surrounding ones are attenuated:

![dunlop-crybaby-gcb95-frequency-response](images/dunlop-crybaby-gcb95-frequency-response.png)

### **2.3 Dunlop CryBaby GCB-95 VS. VOX V847 Differences.** {#link23}

The circuit of these 2 pedals is pretty similar; the Dunlop design includes the Input Buffer to preserve the signal integrity but the price (Dunlop slightly cheaper), quality construction and sound are really similar. Players often decide between the two of them just on the looks.

Dunlop CryBaby GCB-95 Vs VOX V847 Frequency Response: The crybaby has slightly less bass content. You can check in the graph below how the low freq harmonics are more present in the VOX than in the Dunlop due to the Input Buffer which filters part of this bass content.

![VOX V847 vs Dunlop GCB95 Comparison](images/VOX%20V847%20vs%20Dunlop%20GCB95%20Comparison.png)

### **2.4 Dunlop CryBaby GCB-95 Circuit Bias.** {#link24}

The most important DC bias points are shown in the image below. It is useful for circuit failure troubleshooting:

![dunlop cry baby wah gcb 95 bias](images/cry-baby-wah-gcb-95-bias.jpg)

### **2.5 Dunlop Cry Baby GCB-95 Components Part List / Bill of Materials.** {#link25}

- Q0: MPSA13
- Q1: MPSA18
- Q2: MPSA18
- Cin1: 0.01uF
- Cin2: 22pF
- C1: 0.01uF
- C2: 0.01uF
- C3: 4.7uF
- C4: 0.22uF
- C5: 0.22uF
- C6: 220uF
- C7: 0.1uF
- L1: 500mH
- Rin1: 2.2MΩ
- Rin2: 1.8MΩ
- Rin3: 1KΩ
- Rin4: 10KΩ
- R1: 68KΩ
- R2: 1K5Ω
- R3: 22KΩ
- R4: 390Ω
- R5: 470KΩ
- R6: 470KΩ
- R7: 33KΩ
- R8: 82KΩ
- R9: 1KΩ
- R10: 10KΩ
- VR1: 100KΩ
- Input/Output Jack Connector
- True Bypass Switch

## **3. Power Supply.** {#link3}

The simple Power Supply Stage provides a stable energy supply to the circuit.

<img src="images/cry-baby-wah-gcb-95-power-supply.png" alt="cry-baby-wah-gcb-95-power-supply" style="width:50%;">

The 9V supply will feed the transistors. The ZL9M3 is a 9.1 zener diode which helps to regulate the power line (protecting the circuit from voltage peaks over 9.1V) and also prevents reverse polarity connections.

- Capacitors C6 and C7 between 9V and ground remove noise from the power line.

## **4. Input Buffer.** {#link4}

The first stage is an Emitter Follower / Common Collector NPN amplifier, with unity voltage gain, high input impedance and low output impedance which makes it very suitable for buffering the signal, avoiding high-frequency signal loss:

<img src="images/cry-baby-wah-gcb-95-input-buffer.png" alt="cry-baby-wah-gcb-95-input-buffer" style="width:70%;">

- The 0.01uF input capacitor Cin1 isolates the guitar from any pedal DC potential, protecting the pickups in case of circuit failure and removing hum.
- The resistors Rin1 and Rin2 form a voltage divider in order to bias the transistor Q0.
- Resistor Rin3 in the collector is included to suppress the oscillation tendency.

![dunlop-crybaby-gcb95-input-stage-frequency-response](images/dunlop-crybaby-gcb95-input-stage-frequency-response.png)

**Dunlop Cry Baby GCB-95 Input Impedance:**

For simplification we can ignore Rin3, the input impedance is Rin1 in parallel with Rin2 and the input impedance of the emitter follower. It can be calculated following the formula:

$$
Z_{in}=R_2//R_{in2}//Z_{in\,BJT}=2\mathrm{M}2//1\mathrm{M}8//(5000\cdot10\mathrm{K})=1\mathrm{M}\Omega
$$

1MΩ can be considered a good input impedance to avoid signal degradation. The effect of the resistor Rin3 reduces this value to 750KΩ which is still a good input resistance value.

Note: The hybrid-pi model and mathematics behind the Voltage Gain and Input Impedance calculation are similar as in Tube Screamer input buffer, [check it for further details.](/posts/tube-screamer-analysis#impedance)

## **5. Active Filter.** {#link5}

The Active Filter stage is a Common-Emitter Amplifier with Voltage Shunt Feedback network:

<img src="images/cry-baby-wah-gcb-95-active-filter.png" alt="cry-baby-wah-gcb-95-active-filter" style="width:80%;">

- The C1 is a bypass capacitor that isolates the Input Buffer from the Active filter.
- The resistor R1 is almost all the input impedance of this Active Filter stage and helps to raise the input impedance of this stage preserving signal integrity.
- Resistors R6 and R8 form a voltage divider for determining the bias applied to the base of Q1 through the inductor L1 and resistor R2.

**Active Filter Voltage Gain.**

In Common Emitter amps, the voltage gain is calculated as GV = RC/RE = 22K/390 = 56.4 = 35dB. The effect of the feedback network has to be taken into consideration, reducing in practice the gain to 19dB. The feedback network from collector to base is composed by the resistance R6 470KΩ and R8 82KΩ to ground (The inductor in parallel with the resistor R7 33KΩ, can be considered as a shortcut).

Applying negative feedback in the transistor amplifier results in an overall reduced voltage gain and transistor input impedance with some improvements like stabilized frequency response and immunity against transistor variations.

The output of the Q2 is connected to the 100K VR1 voltage divider, with the rocketing foot action the voltage gain delivered by the Active Filter Stage is regulated, from 19dB to 1dB.

## **6. Output Stage.** {#link6}

The last stage is an Emitter Follower used as a low output impedance amplifier with approximately unity gain. The topology is almost the same as in the Input Buffer.

<img src="images/cry-baby-wah-gcb-95-output-stage.png" alt="cry-baby-wah-gcb-95-output-stager" style="width:80%;">

This block will buffer the signal taken from the wiper of the VR1 potentiometer.

- The Q2 transistor is biased through the resistor R5.
- Resistor R10 is a DC return for the Emitter Follower.
- Resistor R9 in the collector is included to suppress the tendency to oscillation.

The output jack of the pedal is taken before the variable resistor VR1 and is not affected by the position of the foot pedal. The position of the potentiometer does not affect the output volume level.

### **6.1 Dunlop Cry Baby GCB-95 Output impedance.** {#link61}

Once again the output impedance can be estimated using the hybrid-pi model, but in this case, the formula is complex and does not give any intuitive idea. Alternatively, the value can be calculated using PSpice accurate simulation giving a value of 5KΩ. The real value is between 630Ω and 8.6KΩ (The position of the VR1 potentiometer effects the value of the output impedance) which can be considered as good output impedance. For more details check the [V847 output impedance calculation](/posts/vox-v847-analysis#link41) which is the same circuit as the GCB95.

## **7. How the Dunlop Cry Baby GCB-95 works.** {#link7}

The core of the wah design remains in the cap C2 which close the feedback loop between the output (Q2 emitter) and the input stage of the circuit:

The Active Filter Stage amplifies the feedbacked signal coming from the Q2 emitter through C2 and R2. Because of this amplification of the signal applied across the C2 capacitor, the apparent reactance seen by the input signal looking into the capacitor is different from the real one.

This apparent magnitude of the cap C2 reactance magnitude depends on the gain of the signal of the first stage which is fixed by the position of the rocket pedal potentiometer VR1:

- If the pedal is in the lower position, Gain = min, Current through feedback cap C2 = min, Apparent reactance = max, Apparent capacitance = min.
- If the pedal is in the upper position, Gain = max, Current through feedback cap C2 = max, Apparent reactance = min, Apparent capacitance = max.

Connecting a complementary reactance (inductor L1) will produce a resonant circuit which is adjusted by tuning the apparent capacitance of C2.

Note: The impedance of an element can be expressed as Z = R + jX

- In ideal resistors Z = R (impedance = resistance [Ω])
- In ideal capacitor Z = jX (impedance = reactance [Ω])

Capacitor Reactance: It is the opposition of the Capacitor to the change of voltage through it. The built-up electric field resists the change of voltage between the capacitor pins. (reactance) XC = -1/wC (capacitance). Reactance is measured in Ohms, not Farads. The Farads is the measure of the capacitance, an intrinsic property of the capacitor element.

## **8. Dunlop Cry Baby GCB-95 Wah Modifications.** {#link8}

The Dunlop CryBaby GCB-95 can be modified in the same way as the VOX V847.

### **8.1 GCB-95 True Bypass Mod.** {#link81}

This mod uses a 3PDT switch to bypass the whole circuit in the typical boutique pedal arrangement. Removing the standard switch and installing the 3PDT, it can be done before or after the Input Buffer stage, most of the people do it before the Input Buffer because is easiest to do and to reverse.

<img src="images/3PDT.jpg" alt="3PDT Switch" style="width:40%;">

In the StinkFoot website, there is a great article about [how to do True Bypass for the GCB-95.](http://stinkfoot.se/archives/546)

### **8.2 Modifying the Wah-Wah Q factor or "Vocal Mod".** {#link82}

The Quality Factor is a parameter that characterizes how narrow or spread is the selected frequency band.

The 33KΩ resistor R7 adjusts this sharpness of the resonant peak. This modification is also known as "Vocal Mod", some users replace the 33K for a bigger one like 39KΩ, 68KΩ or even 100KΩ to have more vocal sounding.

![dunlop-crybaby-gcb95-vocal-mod](images/dunlop-crybaby-gcb95-vocal-mod.png)

In the above graph, the effect of the R7 is shown, reducing its value, the Q factor is reduced, and the filter bell is spread.

### **8.3 Modifying the Sweep Range or "Bass Players Mod".** {#link83}

The C2 cap determines the center frequency of the wah sweep. Changing C2 the whole wah sweep range moves up or down. In the images below the shift of the sweep range can be appreciated, using 0.1uF, 0.01uF (default) and 0.001uF.

![dunlop-crybaby-gcb95-sweep-range-C201](images/dunlop-crybaby-gcb95-sweep-range-C201.png)

![dunlop-crybaby-gcb95-sweep-range-C2001](images/dunlop-crybaby-gcb95-sweep-range-C2001.png)

![dunlop-crybaby-gcb95-sweep-range-C20001](images/dunlop-crybaby-gcb95-sweep-range-C20001.png)

Bigger values move it down towards bass, smaller values move it up. Bass players like to increase the value (typically 0.068µF) for a better bass wah response.

### **8.4 More Bass and Gain Modification.** {#link84}

The emitter resistor R4 controls the gain level of the effected signal. Reducing it will result in a slight addition of gain and bass content. In the figure below you can see how smaller R4 values modify the frequency response:

![dunlop-crybaby-gcb95-bass-gain-mod](images/dunlop-crybaby-gcb95-bass-gain-mod.png)

### **8.5 More Mid Content Modification.** {#link85}

This mod subtle sets the midrange content. Increasing the value of the R2 resistor the heel-down position will sound slightly more strong and emphasized. Typical values for this mod are 2KΩ and 2.7KΩ (default R2 resistor is 1.5KΩ).

![dunlop-crybaby-gcb95-more-mid-mod](images/dunlop-crybaby-gcb95-more-mid-mod.png)

### **8.6 The V847 Wah-Wah Inductor.** {#link86}

In all vintage pedals, there is some component which is often impossible-to-find/expensive which somehow adds the best sound or the legendary original tone. In this case, the Fasel inductor from the first series is considered the holy grail.

There are several options in the market to play with, everything with a DC resistance between 10 to 200Ω (15Ω typ.), and inductance between 200mH to 1H (500mH typ.) can be used: The Dunlop Yellow/Red Fasel, TDK, Sabbadius Soul Inductor, Coloursound Inductor, Wipple inductor, SOD inductors, miniature audio transformers and coils from industrial filters.

### **8.7 Budda Bud-Wah Mod:** {#link87}

The Bud-Wah is basically a GCB-95 basic schematic with premium grade components and equipped with True Bypass. However, the sound of the Bud-Wah against the *standard* GCB-95 is sometimes reported as sharper/strident where the notes tend to get lost easier. In order to improve the sound and get a "Hendrix" tone, 2 components need to be changed:

- **C2** (in GCB-95) = 0.022 uF = C5 (in Bud-Wah) – ok to jump with .01 uF on back side of board.
- **R7** (in GCB-95) = 20K = R5 (in Bud-Wah) - ok to jump with 47K on back side of board.
  Lowering R7 works as a *voice mod* (section 8.2), only going the other direction with R7 that found the sweet spot. The change allows for more of the original note to come through while retaining a very lush wah.

For those who want the standard sweep range with a sound more like the current Bud-Wah, we suspect that changing R7 to 20K and retaining the .01 uF sweep capacitor will likely produce this result based on the results of the above mods.

As an additional info for builders, this is the part equivalence between the GCB-95 and the Bud-Wah:

| GCB-95 | Bud-Wah (rev. B) |
| :--- | :--- |
| Rin1 | R16 |
| Rin2 | R13 + R20 in series (1.8M + 100K) |
| Rin3 | R2 |
| Rin4 | R14 |
| R1 | R15 (2%) |
| R2 | R1 |
| R3 | R4 |
| R4 | R9 |
| R5 | R7 |
| R6 | R6 |
| R7 | R5 |
| R8 | R3 (2%) |
| R9 | R18 |
| R10 | R8 |
| Cin1 | C9 |
| Cin2 | C10 |
| C1 | C1 |
| C2 | C5 |
| C3 | C3 |
| C4 | C6 |
| C5 | C8 |
| C7 | C11 |
| C6 | C4 |

## **9. Resources.** {#link9}

- [The Technology of Wah Pedals](http://www.geofex.com/article_folders/wahpedl/wahped.htm) by Geofex.
- [Stinkfoot Wah mods.](http://stinkfoot.se/archives/557)

Our sincere appreciation to Mike S. for helping us with the article.

Thanks for reading, all feedback is appreciated.