# PN junction and BJT basics: breakdown, NPN vs. PNP, operating regions

A **PN junction** is the boundary inside one semiconductor crystal where a **P-type** region (majority carriers: holes) meets an **N-type** region (majority carriers: electrons).
It conducts in one direction and is the building block of diodes, LEDs, photodiodes, solar cells, and bipolar junction transistors (BJTs).
A **BJT** is two PN junctions sharing a thin middle layer, the base.

For component overviews see [electronic_components.md](electronic_components.md#3-semiconductors);
for using a BJT as a switch see [transistor_BJT_MOSFET.md](transistor_BJT_MOSFET.md),
and as an amplifier see [transistor_amplifier_configs.md](transistor_amplifier_configs.md).

## 1. PN junction

### 1.1 Formation and equilibrium

When P-type and N-type regions meet, two opposing processes run until they balance:

1. **Diffusion:** the concentration difference drives electrons from the N-side into the P-side and holes from the P-side into the N-side, where they recombine near the boundary.
2. **Depletion region:** the carriers that leave uncover fixed dopant ions: **negative acceptor ions** on the P-side and **positive donor ions** on the N-side.
   This zone, almost empty of mobile carriers, is the **depletion region** (space-charge region).
3. **Built-in field and drift:** the fixed charges create an electric field pointing from the N-side to the P-side, which pushes carriers back (**drift current**).
   In equilibrium the drift current cancels the diffusion current, and the junction has a **built-in potential** V_bi.

For silicon, V_bi is roughly 0.6–0.9 V, depending on the doping (V_bi = V_T · ln(N_A N_D / n_i²)).
It cannot be measured with a voltmeter across the diode, and it is not the same thing as the forward voltage drop of about 0.6–0.7 V, although the two are similar in size.

### 1.2 Behavior under bias

| Mode | External connection | Depletion region | Current |
| --- | --- | --- | --- |
| **Zero bias** | none | equilibrium width | net current zero (diffusion balances drift) |
| **Forward bias** | + to P-side, − to N-side | **narrows**, barrier drops to V_bi − V_D | grows exponentially with V_D; becomes significant around 0.6 V for silicon |
| **Reverse bias** | − to P-side, + to N-side | **widens**, barrier rises | small, nearly constant reverse current until breakdown (section 1.3) |

The ideal current–voltage relationship is the **Shockley diode equation**:

$$I = I_S\left(e^{\frac{V_D}{n V_T}} - 1\right)$$

I_S is the reverse saturation current, V_D the diode voltage, n the ideality factor (about 1–2), and V_T = kT/q ≈ 25–26 mV at room temperature the thermal voltage.
A real diode's reverse current is larger than I_S (generation current, surface leakage) and roughly doubles every 10 °C.

### 1.3 Reverse breakdown

When the reverse voltage (− to P-side, + to N-side) exceeds the **breakdown voltage** V_BR, the reverse current rises sharply while the voltage across the junction stays almost constant.
On the I–V curve, forward conduction is in the first quadrant; breakdown is in the third quadrant, where the current plunges downward (more negative) once the reverse voltage passes V_BR.

Breakdown itself does not damage the junction. It is **reversible** as long as the external circuit (for example a series resistor) limits the current so that the power V_BR · I stays within the diode's rating;
lower the reverse voltage and the diode returns to normal blocking. Without current limiting, the heat destroys the junction (thermal failure).

There are two mechanisms. They differ in doping and in how the breakdown voltage changes with temperature:

| Comparison | Avalanche breakdown | Zener breakdown |
| --- | --- | --- |
| **Mechanism** | The field accelerates carriers in the depletion region until they hit lattice atoms hard enough to free new electron–hole pairs (**impact ionization**). The new carriers do the same, a chain reaction. | The field across a very narrow depletion region is strong enough for electrons to **tunnel** directly from the P-side valence band into the N-side conduction band (quantum tunneling). |
| **Doping, depletion width** | light to moderate doping, wide depletion region | heavy doping on both sides, very narrow depletion region |
| **Typical V_BR** | above about 6 V | below about 5 V |
| **Temperature coefficient** | **positive**: more lattice vibration scatters carriers before they gain enough energy, so a higher voltage is needed | **negative**: the bandgap narrows as temperature rises, tunneling gets easier, so V_BR drops |

Between about 5 V and 6 V both mechanisms contribute and their temperature coefficients partly cancel; Zener diodes of about 5.6 V drift the least with temperature.

### 1.4 Applications

+ **Zener diodes (voltage reference and regulation):** designed to operate in breakdown, where the voltage stays nearly constant over a wide range of reverse current.
  With a series resistor they give a reference voltage or a simple shunt regulator. Despite the name, Zener diodes above about 6 V use avalanche breakdown.
+ **TVS diodes and ESD arrays (surge protection):** avalanche diodes that break down quickly during ESD or a voltage spike, clamp the voltage, and shunt the energy away from sensitive ICs.
+ **Rectifiers and power diodes:** conduct in one direction and block in the other, for AC-to-DC conversion. They are not meant to operate in breakdown:
  their peak reverse voltage rating (PIV, or V_RRM on datasheets) must exceed the highest reverse voltage in the circuit, with margin.
+ **LEDs:** electrons and holes recombine in a forward-biased junction and emit light. This needs a direct-bandgap compound semiconductor (GaAs, GaP, InGaN);
  silicon has an indirect bandgap and emits almost no light.
+ **Photodiodes and solar cells:** the junction field separates electron–hole pairs generated by light.
+ **BJTs:** two junctions sharing a thin base (section 2). A BJT's base–emitter junction is heavily doped and breaks down at only about 5–6 V in reverse (section 4).

## 2. BJT: NPN vs. PNP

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

### 2.1 Why it is not just two diodes

Two separate diodes wired back to back do not amplify. A BJT does because of its structure:
the **base is very thin** (shorter than the distance a carrier travels before recombining) and the **emitter is much more heavily doped** than the base.

### 2.2 NPN in the active region

+ The **base–emitter junction is forward-biased** (V_BE ≈ 0.6–0.7 V for silicon) and the **base–collector junction is reverse-biased** (collector above base).
+ The heavily doped emitter injects many electrons into the thin P-type base.
+ Almost all of them diffuse across the base and are swept into the collector by the field of the reverse-biased BC junction: the large **collector current I_C**.
+ The small **base current I_B** is mostly holes injected from the base back into the emitter, plus a little recombination in the base.
  Heavy emitter doping keeps the back-injection small, which is what makes β = I_C / I_B large (typically 50–300).
+ The reverse-biased BC junction is **not in breakdown**: it works well below its breakdown voltage and only collects the carriers arriving from the base.
  Because its field sweeps them across whatever V_CE is, I_C is nearly independent of V_CE in the active region, apart from a slight rise from the **Early effect** (base-width modulation).
  Breakdown ratings: section 4.

### 2.3 PNP in the active region

The same with polarities and carriers swapped: the **emitter–base junction is forward-biased** (emitter about 0.6–0.7 V above the base)
and the **collector–base junction is reverse-biased** (collector below base).
The emitter injects holes into the thin N-type base, most reach the collector, and a small base current flows **out** of the base.

### 2.4 Switch circuits

+ **NPN low-side switch:** load (LED with its resistor, relay coil) between +V_CC and the collector, emitter to GND, base driven through a resistor from a control pin.
  A high pin turns it on and pulls the collector toward GND.
+ **PNP high-side switch:** emitter to +V_CC, load between the collector and GND. Pulling the base below +V_CC (by about 0.7 V plus the base-resistor drop) turns it on.
  To turn it **off**, the base must go back up to +V_CC. A 3.3 V GPIO can do that only if V_CC ≤ 3.3 V;
  for a higher rail, drive the PNP's base through a small NPN stage (the same issue as with P-channel MOSFETs).
  Also, the base–emitter junction breaks down at about 5–6 V in reverse (V_EBO, section 4), so never apply more than that from emitter to base.

Component choice, base-resistor sizing, and flyback diodes: [transistor_BJT_MOSFET.md](transistor_BJT_MOSFET.md#3-low-side-switch-for-a-gpio-12-v-load-33-v--5-v-pwm).

## 3. BJT operating regions

The bias of the two junctions, base–emitter (BE) and base–collector (BC), decides the region.
Values below are for an NPN; for a PNP, reverse the polarities and current directions.

| Region | BE junction | BC junction | Behavior | Typical role |
| --- | --- | --- | --- | --- |
| **Cutoff** | reverse or below turn-on | reverse | I_B ≈ 0, I_C ≈ 0; V_CE ≈ V_CC | switch **off** |
| **Forward-active** | forward (V_BE ≈ 0.6–0.7 V) | reverse | I_C ≈ β · I_B; V_CE,sat < V_CE < V_CC | linear amplifier |
| **Saturation** | forward | forward | V_CE = V_CE,sat ≈ 0.05–0.3 V; I_C < β · I_B, set by the external circuit | switch **on** |
| **Reverse-active** | reverse | forward | emitter and collector swapped; very low β | rarely used |

**Naming trap:** BJT "saturation" means fully on (switch), while MOSFET "saturation" is the amplifying region (see [transistor_BJT_MOSFET.md](transistor_BJT_MOSFET.md#21-operating-regions-and-the-naming-trap)).

### 3.1 How to find the region (NPN)

1. **Is the BE junction on?** If V_BE stays below about 0.5–0.6 V, the transistor is in **cutoff** (I_B ≈ 0, I_C ≈ 0).
2. **Assume active**, with V_BE ≈ 0.7 V. Compute I_B, then I_C,active = β · I_B.
3. **Check the collector voltage** with KVL on the collector loop, e.g. V_CE = V_CC − I_C,active · R_C for a grounded emitter:
   + V_CE > V_CE,sat (≈ 0.2 V): the assumption holds, the BJT is **active**.
     Strictly, the BC junction is forward-biased as soon as V_C < V_B, but it carries little current until V_BC ≈ 0.4–0.5 V, so V_CE > V_CE,sat is the practical test.
   + V_CE would come out at or below V_CE,sat (or negative): R_C cannot **supply** that much current from V_CC.
     The BJT is in **saturation**: set V_CE = V_CE,sat and compute I_C,sat = (V_CC − V_CE,sat) / R_C, which is less than β · I_B.

### 3.2 Worked example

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

## 4. BJT breakdown ratings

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

+ [electronic_components.md](electronic_components.md): diodes, BJT, MOSFET overview
+ [transistor_BJT_MOSFET.md](transistor_BJT_MOSFET.md): BJT vs. MOSFET, switching a load from a GPIO
+ [transistor_amplifier_configs.md](transistor_amplifier_configs.md): CE/CC/CB and CS/CD/CG amplifier stages

## Reference

+ [All About Circuits: The P-N Junction](https://www.allaboutcircuits.com/textbook/semiconductors/chpt-2/the-p-n-junction/)
+ [All About Circuits: Zener Diodes](https://www.allaboutcircuits.com/textbook/semiconductors/chpt-3/zener-diodes/)
+ [All About Circuits: Bipolar Junction Transistors](https://www.allaboutcircuits.com/textbook/semiconductors/chpt-4/bipolar-junction-transistors/)
+ A. S. Sedra, K. C. Smith: *Microelectronic Circuits* (diodes, BJTs)
