# BJT basics: NPN vs. PNP, operating regions, breakdown ratings

A **bipolar junction transistor (BJT)** is two PN junctions sharing a thin middle layer, the base.
How a single PN junction works (depletion region, bias, breakdown): [diode.md](diode.md).

For component overviews see [electronic_components.md](electronic_components.md#3-semiconductors);
for using a BJT as a switch see [transistor_BJT_MOSFET.md](transistor_BJT_MOSFET.md),
and as an amplifier see [transistor_amplifier_configs.md](transistor_amplifier_configs.md).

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

### 1.4 Switch circuits

+ **NPN low-side switch:** load (LED with its resistor, relay coil) between +V_CC and the collector, emitter to GND, base driven through a resistor from a control pin.
  A high pin turns it on and pulls the collector toward GND.
+ **PNP high-side switch:** emitter to +V_CC, load between the collector and GND. Pulling the base below +V_CC (by about 0.7 V plus the base-resistor drop) turns it on.
  To turn it **off**, the base must go back up to +V_CC. A 3.3 V GPIO can do that only if V_CC ≤ 3.3 V;
  for a higher rail, drive the PNP's base through a small NPN stage (the same issue as with P-channel MOSFETs).
  Also, the base–emitter junction breaks down at about 5–6 V in reverse (V_EBO, section 3), so never apply more than that from emitter to base.

Component choice, base-resistor sizing, and flyback diodes: [transistor_BJT_MOSFET.md](transistor_BJT_MOSFET.md#3-low-side-switch-for-a-gpio-12-v-load-33-v--5-v-pwm).

## 2. BJT operating regions

The bias of the two junctions, base–emitter (BE) and base–collector (BC), decides the region.
Values below are for an NPN; for a PNP, reverse the polarities and current directions.

| Region | BE junction | BC junction | Behavior | Typical role |
| --- | --- | --- | --- | --- |
| **Cutoff** | reverse or below turn-on | reverse | I_B ≈ 0, I_C ≈ 0; V_CE ≈ V_CC | switch **off** |
| **Forward-active** | forward (V_BE ≈ 0.6–0.7 V) | reverse | I_C ≈ β · I_B; V_CE,sat < V_CE < V_CC | linear amplifier |
| **Saturation** | forward | forward | V_CE = V_CE,sat ≈ 0.05–0.3 V; I_C < β · I_B, set by the external circuit | switch **on** |
| **Reverse-active** | reverse | forward | emitter and collector swapped; very low β | rarely used |

**Naming trap:** BJT "saturation" means fully on (switch), while MOSFET "saturation" is the amplifying region (see [transistor_BJT_MOSFET.md](transistor_BJT_MOSFET.md#21-operating-regions-and-the-naming-trap)).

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
For switching, design for a **forced β** (I_C,sat / I_B) of about 10–20: here I_B ≈ 0.25–0.5 mA, so R_B ≈ (5.7 − 0.7) V / 0.5 mA = 10 kΩ.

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

## Related notes

+ [diode.md](diode.md): PN junction, breakdown mechanisms, equivalent resistance, diode types
+ [electronic_components.md](electronic_components.md): diodes, BJT, MOSFET overview
+ [transistor_BJT_MOSFET.md](transistor_BJT_MOSFET.md): BJT vs. MOSFET, switching a load from a GPIO
+ [transistor_amplifier_configs.md](transistor_amplifier_configs.md): CE/CC/CB and CS/CD/CG amplifier stages

## Reference

+ [All About Circuits: Bipolar Junction Transistors](https://www.allaboutcircuits.com/textbook/semiconductors/chpt-4/bipolar-junction-transistors/)
+ A. S. Sedra, K. C. Smith: *Microelectronic Circuits* (BJTs)
