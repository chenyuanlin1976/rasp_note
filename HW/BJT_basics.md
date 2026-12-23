# BJT basics: NPN vs. PNP, operating regions, breakdown ratings, switching

A **bipolar junction transistor (BJT)** is two PN junctions sharing a thin middle layer, the base.
How a single PN junction works (depletion region, bias, breakdown): [diode.md](diode.md).

For component overviews see [electronic_components.md](electronic_components.md#32-bjt-bipolar-junction-transistor);
for BJT vs. MOSFET and a GPIO-driven switch circuit see [transistor_BJT_MOSFET.md](transistor_BJT_MOSFET.md),
and for amplifier stages see [transistor_amplifier_configs.md](transistor_amplifier_configs.md). The MOSFET counterpart of this note is [MOSFET_basics.md](MOSFET_basics.md).

## 1. BJT: NPN vs. PNP

A BJT has three layers and three terminals: **emitter**, **base**, **collector**.
The order of the layers makes it **NPN** or **PNP**. Both electrons and holes take part in conduction, hence *bipolar*.

| Feature | NPN | PNP |
| --- | --- | --- |
| **Layers** | N emitter, thin P base, N collector | P emitter, thin N base, P collector |
| **Carriers injected by the emitter** | electrons | holes |
| **Emitter arrow in the symbol** | points **out** (away from the base) | points **in** (toward the base) |
| **Polarity in the active region** | V_C > V_B > V_E | V_E > V_B > V_C |
| **Junction bias in the active region** | BE forward, BC reverse | EB forward, CB reverse |
| **Conventional currents** | I_B and I_C flow in, I_E flows out (I_E = I_B + I_C) | I_E flows in, I_B and I_C flow out (I_E = I_B + I_C) |
| **Typical switching role** | **low-side** switch (between load and GND) | **high-side** switch (between supply and load) |

### 1.1 Why it is not just two diodes

Two separate diodes wired back to back do not amplify. A BJT does because of its structure:
the **base is very thin** (shorter than the distance a carrier travels before recombining) and the **emitter is much more heavily doped** than the base.

### 1.2 NPN in the active region

+ The **base–emitter junction is forward-biased** (V_BE ≈ 0.6–0.7 V for silicon) and the **base–collector junction is reverse-biased** (collector above base).
+ The heavily doped emitter injects many electrons into the thin P-type base.
+ Almost all of them diffuse across the base and are swept into the collector by the field of the reverse-biased BC junction: the large **collector current I_C**.
+ The small **base current I_B** is mostly holes injected from the base back into the emitter, plus a little recombination in the base.
  Heavy emitter doping keeps the back-injection small, which is what makes β = I_C / I_B large (typically 50–300).
+ The reverse-biased BC junction is **not in breakdown**: it works well below its breakdown voltage and only collects the carriers arriving from the base.
  Because its field sweeps them across whatever V_CE is, I_C is nearly independent of V_CE in the active region, apart from a slight rise from the **Early effect** (base-width modulation).
  Breakdown ratings: section 3.

### 1.3 PNP in the active region

The same with polarities and carriers swapped: the **emitter–base junction is forward-biased** (emitter about 0.6–0.7 V above the base)
and the **collector–base junction is reverse-biased** (collector below base).
The emitter injects holes into the thin N-type base, most reach the collector, and a small base current flows **out** of the base.

## 2. BJT operating regions

The bias of the two junctions, base–emitter (BE) and base–collector (BC), decides the region.
Values below are for an NPN; for a PNP, reverse the polarities and current directions.

| Region | BE junction | BC junction | Behavior | Typical role |
| --- | --- | --- | --- | --- |
| **Cutoff** | reverse or below turn-on | reverse | I_B ≈ 0, I_C ≈ 0; V_CE ≈ V_CC | switch **off** |
| **Forward-active** | forward (V_BE ≈ 0.6–0.7 V) | reverse | I_C ≈ β · I_B; V_CE,sat < V_CE < V_CC | linear amplifier |
| **Saturation** | forward | forward | V_CE = V_CE,sat ≈ 0.05–0.3 V; I_C < β · I_B, set by the external circuit | switch **on** |
| **Reverse-active** | reverse | forward | emitter and collector swapped; very low β | rarely used |

**Naming trap:** BJT "saturation" means fully on (switch), while MOSFET "saturation" is the amplifying region (see [transistor_BJT_MOSFET.md](transistor_BJT_MOSFET.md#21-operating-regions-and-the-naming-trap); MOSFET regions: [MOSFET_basics.md](MOSFET_basics.md#1-operating-regions)).

### 2.1 How to find the region (NPN)

1. **Is the BE junction on?** If V_BE stays below about 0.5–0.6 V, the transistor is in **cutoff** (I_B ≈ 0, I_C ≈ 0).
2. **Assume active**, with V_BE ≈ 0.7 V. Compute I_B, then I_C,active = β · I_B.
3. **Check the collector voltage** with KVL on the collector loop, e.g. V_CE = V_CC − I_C,active · R_C for a grounded emitter:
   + V_CE > V_CE,sat (≈ 0.2 V): the assumption holds, the BJT is **active**.
     Strictly, the BC junction is forward-biased as soon as V_C < V_B, but it carries little current until V_BC ≈ 0.4–0.5 V, so V_CE > V_CE,sat is the practical test.
   + V_CE would come out at or below V_CE,sat (or negative): R_C cannot **supply** that much current from V_CC.
     The BJT is in **saturation**: set V_CE = V_CE,sat and compute I_C,sat = (V_CC − V_CE,sat) / R_C, which is less than β · I_B.

### 2.2 Worked example

NPN with β = 100, V_BE,on = 0.7 V, V_CE,sat = 0.2 V, V_CC = 10 V, R_B = 100 kΩ (from V_BB to the base), R_C = 2 kΩ, emitter grounded.

```text
 V_CC (10 V)
     |
    R_C 2k
     |
     C
V_BB --R_B 100k-- B  Q (NPN)
     E
     |
    GND
```

| V_BB | I_B | I_C if active | V_CE if active | Region | Actual I_C, V_CE |
| --- | --- | --- | --- | --- | --- |
| 0.4 V | 0 (below 0.7 V) | – | – | **cutoff** | 0, 10 V |
| 1.7 V | (1.7 − 0.7) / 100 kΩ = 10 µA | 1 mA | 10 − 1 mA · 2 kΩ = 8 V | **active** | 1 mA, 8 V |
| 5.7 V | (5.7 − 0.7) / 100 kΩ = 50 µA | 5 mA | 10 − 5 mA · 2 kΩ = 0 V | **saturation** | (10 − 0.2) / 2 kΩ = 4.9 mA, 0.2 V |

In the 5.7 V case the overdrive factor is I_B / (I_C,sat / β) = 50 µA / 49 µA ≈ 1.02: the transistor is only **barely** saturated.
That is not a reliable switch, because β varies widely between parts and with temperature: with β = 50 it would stay active at 2.5 mA and V_CE = 5 V.
For switching, design for a **forced β** (I_C,sat / I_B) of about 10–20: here I_B ≈ 0.25–0.5 mA, so R_B ≈ (5.7 − 0.7) V / 0.5 mA = 10 kΩ (section 4.3).

## 3. BJT breakdown ratings

In the active region the collector–base junction is reverse-biased, but reverse bias is not breakdown. Both states have the same bias polarity; only the voltage differs:

| State | CB bias | Voltage | Collector current |
| --- | --- | --- | --- |
| **Forward-active** | reverse | well below the breakdown rating | carriers injected by the emitter are swept into the collector; I_C ≈ β · I_B |
| **Collector breakdown** | reverse | V_CB reaches V_CBO, or V_CE reaches V_CEO | avalanche multiplication in the lightly doped collector junction; I_C rises sharply, set by the circuit instead of I_B, and can overheat and destroy the transistor if it isn't limited |

Datasheets give three breakdown ratings (absolute maximums, NPN polarity):

| Rating | Meaning | Example: 2N3904 |
| --- | --- | --- |
| **V_CBO** | collector–base, emitter open | 60 V |
| **V_CEO** | collector–emitter, base open | 40 V |
| **V_EBO** | emitter–base in reverse, collector open | 6 V |

+ **V_CEO < V_CBO:** with the base open, the holes generated by avalanche in the CB junction flow into the base and act as base current.
  The transistor amplifies that current by β, which adds to the multiplication, so breakdown starts at a lower voltage.
  A resistor or short from base to emitter lets part of that current bypass the base and raises the limit toward V_CBO (ratings V_CER and V_CES), but a design should use V_CEO.
+ **Design margin:** for a common-emitter stage or a low-side switch, the highest V_CE (supply plus inductive spikes) must stay below V_CEO with margin.
  The safe operating area (SOA) in the datasheet also limits combinations of V_CE and I_C below that voltage.
+ **Deliberate breakdown:** avalanche pulse generators operate some BJTs in breakdown on purpose, to make very fast edges. Ordinary linear amplifiers and switches never do.

## 4. BJT as a switch

### 4.1 Switch circuits

+ **NPN low-side switch:** load (LED with its resistor, relay coil) between +V_CC and the collector, emitter to GND, base driven through a resistor from a control pin.
  A high pin turns it on and pulls the collector toward GND.
+ **PNP high-side switch:** emitter to +V_CC, load between the collector and GND. Pulling the base below +V_CC (by about 0.7 V plus the base-resistor drop) turns it on.
  To turn it **off**, the base must go back up to +V_CC. A 3.3 V GPIO can do that only if V_CC ≤ 3.3 V;
  for a higher rail, drive the PNP's base through a small NPN stage (the same issue as with P-channel MOSFETs).
  Also, the base–emitter junction breaks down at about 5–6 V in reverse (V_EBO, section 3), so never apply more than that from emitter to base.

The complete low-side circuit for a 12 V load from a GPIO (pull-down, flyback diode, part choices): [transistor_BJT_MOSFET.md](transistor_BJT_MOSFET.md#3-low-side-switch-for-a-gpio-12-v-load-33-v--5-v-pwm).

### 4.2 Saturation drop V_CE(sat) and conduction loss

A saturated BJT has no true ohmic on-resistance.
Its drop is a junction offset plus a smaller resistive part: V_CE(sat) ≈ V_offset + I_C × R_sat,
about 0.05–0.3 V for small-signal parts at moderate current and up to 1–2 V for power BJTs at high current (datasheets plot V_CE(sat) vs. I_C).
So its loss grows roughly linearly with current, plus the base drive loss:

$$P_{cond} \approx I_C \cdot V_{CE(sat)} + I_B \cdot V_{BE(sat)}$$

Turn-off is slowed by **storage time**: the excess charge in a saturated base must be cleared before I_C can fall, which limits the switching frequency
([transistor_high_frequency.md](transistor_high_frequency.md#41-bjt-storage-time-t_s)).
How V_CE(sat) compares with a MOSFET's R_DS(on): [transistor_BJT_MOSFET.md](transistor_BJT_MOSFET.md#22-on-state-loss-r_dson-vs-v_cesat).

### 4.3 Base resistor: forced β

Drive the BJT into saturation with a **forced β** (I_C / I_B) of about 10–20, i.e. I_B ≈ I_C / 10 … I_C / 20, well below the datasheet h_FE, so that it stays saturated across part spread and temperature (section 2.2).
Keep I_B within the GPIO's current limit.

Example: 3.3 V GPIO, V_BE ≈ 0.7 V, 100 mA load, I_B ≈ 5 mA:
R_B ≈ (3.3 − 0.7) / 0.005 ≈ 520 Ω, so use 470 Ω.
Many MCU pins are specified for only a few mA, so for loads much above 100 mA use a MOSFET (or a Darlington / driver IC such as ULN2003).
Add a 10–100 kΩ pull-down from base to GND so the transistor stays off while the pin floats.

### 4.4 Example: 2N3904 switching a 20 mA LED

A 2N3904 (TO-92; V_CEO = 40 V, I_C = 200 mA absolute maximum, P_D = 625 mW at 25 °C) as a low-side switch for one LED.
The LED's own series resistor sets the 20 mA; the transistor only switches it.
This is the common-emitter connection (emitter to GND) used as a switch, not as a linear amplifier.

**Base resistor.** Saturation needs a forced β of about 10–20, so I_B ≈ 1–2 mA for I_C = 20 mA.
With V_BE(sat) ≈ 0.75 V (datasheet: 0.65–0.85 V at I_C = 10 mA), R_B = (V_OH − V_BE(sat)) / I_B:

| R_B | 5 V drive: I_B, forced β | 3.3 V drive: I_B, forced β |
| --- | --- | --- |
| 2.2 kΩ | 1.93 mA, 10 | 1.16 mA, 17 |
| 3.3 kΩ | 1.29 mA, 16 | 0.77 mA, 26 |
| 4.7 kΩ | 0.90 mA, 22 | 0.54 mA, 37 |

+ **5 V MCU:** 3.3–4.7 kΩ. A forced β of 22 still saturates a 2N3904 well at 20 mA, because its h_FE there is about 100 or more (datasheet minimum: 100 at 10 mA, 60 at 50 mA).
+ **3.3 V GPIO (Raspberry Pi, most modern MCUs):** use 2.2 kΩ. With 4.7 kΩ the forced β of 37 leaves little margin, and V_CE(sat) rises.
+ V_OH under load is below the supply rail; check the MCU datasheet. 1–2 mA is within the pin limit of almost every MCU.

**Saturation drop and dissipation.** The datasheet maximum V_CE(sat) is 0.2 V at I_C = 10 mA / I_B = 1 mA and 0.3 V at 50 mA / 5 mA.
At 20 mA with 1–2 mA of base drive, expect about 0.1 V (0.05–0.2 V across parts and temperature).

$$P_{on} = V_{CE(sat)} I_C + V_{BE(sat)} I_B = 0.1\ \text{V} \cdot 20\ \text{mA} + 0.75\ \text{V} \cdot 1\ \text{mA} = 2.0 + 0.75 = 2.75\ \text{mW}$$

+ Worst case (0.2 V, and 0.85 V at 2 mA): 4.0 + 1.7 = 5.7 mW, still under 1 % of the 625 mW rating. With θ_JA ≈ 200 °C/W the junction warms by only about 0.5–1.2 °C.
+ Off: only nanoamp leakage, so ≈ 0 mW.
+ PWM: P_avg ≈ D × P_on. Switching losses are negligible for a 20 mA LED at usual PWM frequencies.

**Pinout.** The usual TO-92 2N3904 pinout, flat face toward you and leads down, is E, B, C from left to right.
Some vendors and packages (SOT-23 MMBT3904) differ, so check the datasheet of your part.

Small-signal amplifier stages with the 2N3904: [amplifier_2N3904.md](amplifier_2N3904.md).

## Related notes

+ [diode.md](diode.md): PN junction, breakdown mechanisms, equivalent resistance, diode types
+ [electronic_components.md](electronic_components.md): diodes, BJT, MOSFET overview
+ [MOSFET_basics.md](MOSFET_basics.md): the MOSFET counterpart (regions, R_DS(on), symbols, threshold voltage)
+ [transistor_BJT_MOSFET.md](transistor_BJT_MOSFET.md): BJT vs. MOSFET, on-state loss crossover, switching a load from a GPIO
+ [transistor_high_frequency.md](transistor_high_frequency.md): f_T, Miller effect, storage time
+ [amplifier_2N3904.md](amplifier_2N3904.md): worked 2N3904 amplifier stages
+ [transistor_amplifier_configs.md](transistor_amplifier_configs.md): CE/CC/CB and CS/CD/CG amplifier stages

## Reference

+ [All About Circuits: Bipolar Junction Transistors](https://www.allaboutcircuits.com/textbook/semiconductors/chpt-4/bipolar-junction-transistors/)
+ [onsemi: 2N3903, 2N3904 datasheet](https://www.onsemi.com/pdf/datasheet/2n3903-d.pdf)
+ A. S. Sedra, K. C. Smith: *Microelectronic Circuits* (BJTs)
