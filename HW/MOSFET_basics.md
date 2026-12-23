# MOSFET basics: operating regions, R_DS(on), symbols, threshold voltage

A **MOSFET** (metal-oxide-semiconductor field-effect transistor) is **voltage-controlled**: the gate–source voltage V_GS controls how well the channel between drain and source conducts.
The gate is insulated by a thin oxide, so it draws almost no steady current; it only needs current to charge and discharge the gate capacitance when switching.
Fully on, it behaves like a small resistor, R_DS(on).

For component overviews see [electronic_components.md](electronic_components.md#33-mosfet-field-effect-transistor);
for BJT vs. MOSFET and a GPIO-driven switch see [transistor_BJT_MOSFET.md](transistor_BJT_MOSFET.md),
and for amplifier stages see [transistor_amplifier_configs.md](transistor_amplifier_configs.md). The BJT counterpart of this note is [BJT_basics.md](BJT_basics.md).

## 1. Operating regions

The region names describe the shape of the I_D–V_DS curve. In the **triode** (linear, ohmic) region the channel runs continuously from source to drain,
and I_D rises with V_DS like a resistor. Once V_DS passes V_GS − V_TH, the channel **pinches off** near the drain,
and I_D **saturates**: it levels off and depends mainly on V_GS.

**Naming trap:** MOSFET "saturation" is the amplifying region, while BJT "saturation" is the fully-on switch state.
The role-by-role comparison is in [transistor_BJT_MOSFET.md](transistor_BJT_MOSFET.md#21-operating-regions-and-the-naming-trap).

**Why "triode".** The name is an analogy to the vacuum-tube triode, whose plate current depends on both the grid voltage and the plate voltage.
In the MOSFET triode region I_D likewise depends on both V_GS and V_DS. In saturation the flat curves look more like those of a pentode, whose plate current hardly depends on the plate voltage.
The name says nothing about terminals: a MOSFET has four (gate, drain, source, body).

N-channel enhancement MOSFET regions (for a P-channel, reverse all polarities):

| Region | Condition | Drain current |
| --- | --- | --- |
| **Cutoff** | V_GS < V_TH | no inversion channel; I_D ≈ 0 (subthreshold leakage only) |
| **Triode** | V_GS > V_TH and V_DS < V_GS − V_TH | $I_D = \mu_n C_{ox}\frac{W}{L}\left[(V_{GS} - V_{TH})V_{DS} - \frac{V_{DS}^2}{2}\right]$; for small V_DS a voltage-controlled resistor, fully on: R_DS(on) |
| **Saturation** | V_GS > V_TH and V_DS ≥ V_GS − V_TH | $I_D = \frac{1}{2}\mu_n C_{ox}\frac{W}{L}(V_{GS} - V_{TH})^2(1 + \lambda V_{DS})$; nearly flat vs. V_DS, slope from channel-length modulation λ |

**Deep triode (V_DS ≪ 2(V_GS − V_TH)).** The V_DS² term drops out, I_D ≈ μ_n C_ox (W/L)(V_GS − V_TH) · V_DS, and the channel is a resistor set by V_GS:

$$R_{DS} \approx \frac{1}{\mu_n C_{ox}\frac{W}{L}(V_{GS} - V_{TH})}$$

That is why the region is also called **linear** or **ohmic**, and why a higher gate drive lowers R_DS(on) (section 2). Analog switches and MOSFET attenuators use this region.

**Quick region check (N-channel):** V_GS > V_TH and V_DS ≥ V_GS − V_TH means saturation, i.e. the drain is no more than V_TH below the gate (V_D ≥ V_G − V_TH).

## 2. On-resistance R_DS(on)

**R_DS(on)** (drain–source on-state resistance) is the resistance between drain and source when the MOSFET is fully on, in the triode region.
An ideal switch would have 0 Ω. Real parts range from below 1 mΩ (large power MOSFETs) to several ohms (small-signal MOSFETs),
depending on voltage rating, die area, and gate drive V_GS.

+ Voltage drop: V_DS = I_D × R_DS(on)
+ Conduction loss: P_cond = I_D² × R_DS(on)

Because the loss grows with I², a few milliohms matter at high current. At 20 A, a 50 mΩ part dissipates 20² × 0.05 = 20 W,
and a 5 mΩ part only 20² × 0.005 = 2 W.

What changes R_DS(on):

+ **Gate drive V_GS:** more overdrive above V_GS(th) gives a stronger channel and lower R_DS(on), flattening out at full enhancement.
  Datasheets specify R_DS(on) at given V_GS values: logic-level parts at 4.5 V (some also at 2.5 V or 1.8 V), standard power MOSFETs at 10 V
  (GPIO check: section 5).
+ **Temperature:** in silicon MOSFETs R_DS(on) **rises** with junction temperature, because carrier mobility drops.
  It is typically 1.5–2× the 25 °C value at 125–150 °C, so design with the datasheet's normalized R_DS(on)-vs.-temperature curve at the worst-case temperature.
  The positive temperature coefficient also helps paralleled MOSFETs share current.
+ **Voltage rating:** a higher V_DSS needs a thicker, lightly doped drift region, so R_DS(on) for a given die area rises steeply with the rating
  (roughly with V_DSS^2–2.5 in silicon). This is why high-voltage switches use IGBTs, superjunction MOSFETs, or SiC MOSFETs.

Where R_DS(on) matters:

| Application | Role of R_DS(on) | What to optimize |
| --- | --- | --- |
| DC-DC buck / boost converters | Switches carry the load current; lower R_DS(on) cuts conduction loss | Balance R_DS(on) against gate charge Q_g, which sets switching loss at high frequency |
| Load switches, power distribution | Passes a rail (3.3 V, 5 V, 12 V) to a subsystem; droop = I × R_DS(on) | Low R_DS(on) at the available V_GS (logic or charge pump); controlled turn-on slope to limit inrush |
| Motor drives, H-bridges | 4 or 6 MOSFETs switch the phase currents of DC, stepper, or BLDC motors | Very low R_DS(on), pulsed current, avalanche and body-diode ratings |
| Battery and reverse-polarity protection | MOSFET in series replaces a diode and avoids its 0.3–1 V drop (Schottky to silicon) | Ultra-low R_DS(on), V_DS margin for transients |
| Current sensing without a shunt | The V_DS drop is sampled to estimate current (common in DC-DC controllers) | R_DS(on) varies by part and with temperature (±20–30 % plus the curve above), so it needs compensation or calibration; accuracy stays coarse |

How R_DS(on) compares with a saturated BJT's V_CE(sat), and the crossover current: [transistor_BJT_MOSFET.md](transistor_BJT_MOSFET.md#22-on-state-loss-r_dson-vs-v_cesat).

## 3. Reading the MOSFET symbol: which way the arrow points

The arrow tells N-channel from P-channel, but two drawing styles are in use and their arrows point in **opposite** directions.
So first check **which line carries the arrow**:

| Symbol style | Arrow is on | N-channel (NMOS) | P-channel (PMOS) | What the arrow shows |
| --- | --- | --- | --- | --- |
| **Body arrow** (most discrete-part datasheets and board schematics) | the middle line (body/substrate), between the drain and source lines | points **in**, toward the channel | points **out**, away from the channel | PN junction between body and channel, from P to N |
| **Source arrow** (simplified 3-terminal symbol, common in IC design and textbooks) | the source lead | points **out**, away from the channel | points **in**, toward the channel | direction of conventional current in the source lead |

+ **Body arrow:** it works like a diode symbol. In an N-channel part it points from the P-type body to the N-type channel;
  in a P-channel part from the P-type channel to the N-type body.
+ **Source arrow:** the same idea as the emitter arrow of a BJT (NPN out, PNP in; see [BJT_basics.md](BJT_basics.md#1-bjt-npn-vs-pnp)).
+ **No arrow:** digital CMOS schematics often mark only the P-channel, with a small circle (bubble) on the gate.
+ **Channel line:** broken into three segments = enhancement type (normally off); solid = depletion type (normally on). Simplified symbols often omit this.

**Finding the source:**

+ Source-arrow symbol: the lead with the arrow is the source.
+ Body-arrow symbol, discrete part: the body line is joined to the source inside the package, so the source is the lead that the arrow line connects to.
+ Body-arrow symbol with a separate fourth terminal (B): the arrow marks only the body, not the source. Use the pin labels or the circuit.

What follows from the channel type (enhancement parts):

| Feature | N-channel | P-channel |
| --- | --- | --- |
| **Conventional current when on** | drain → source | source → drain |
| **Turns on when** | V_GS > V_TH (V_TH positive: gate above source) | V_GS < V_TH (V_TH negative: gate below source) |
| **Body diode** (body tied to source) | anode at source, cathode at drain | anode at drain, cathode at source |
| **Typical switching role** | low-side switch: source to GND | high-side switch: source to the supply |

The body diode conducts whenever the drain–source voltage is reversed by more than a diode drop, even with the gate off.
A single MOSFET with drain and source swapped therefore cannot block the supply.

## 4. Threshold voltage V_GS(th): typical values

There is no single value for the threshold voltage (V_TH, in datasheets V_GS(th)): it depends on the MOSFET type and the fabrication process.
Rough ranges by magnitude, so always check the datasheet:

| MOSFET category | Typical magnitude of V_TH | Typical gate drive |
| --- | --- | --- |
| **CMOS inside an IC** | ~0.3–1.0 V | the core or I/O supply voltage |
| **Low-threshold power MOSFET** (R_DS(on) specified at 2.5 V or 1.8 V) | ~0.4–1.5 V | 1.8–3.3 V logic |
| **Logic-level power MOSFET** (R_DS(on) specified at 4.5 V) | ~1–2.5 V | 4.5–5 V; at 3.3 V only if the datasheet specifies it |
| **Standard power MOSFET** (R_DS(on) specified at 10 V) | ~2–4 V, some up to 5 V | ~10 V from a gate driver |
| **Depletion-mode MOSFET** (normally on; the turn-off voltage is often listed as V_GS(off)) | ~1–4 V, opposite sign | 0 V = on; a gate voltage is needed to turn it off |

**Sign:** in enhancement mode V_TH is positive for N-channel and negative for P-channel. In depletion mode it is the reverse:
an N-channel part conducts at V_GS = 0 and needs a negative V_GS to turn off.

+ **V_GS(th) is not full turn-on.** It is specified at a very small drain current, typically 250 µA or 1 mA.
  A low R_DS(on) needs a V_GS well above it (logic-level check: section 5).
+ **It varies from part to part.** Datasheets often give a 2:1 range or wider, e.g. 0.8–3.0 V for the 2N7000 ([amplifier_2N7000.md](amplifier_2N7000.md)).
  For a switch, use the maximum to check turn-on and the minimum to check that it stays off.
+ **Its magnitude drops as temperature rises:** roughly 1–3 mV/°C in small-signal and IC devices, and often faster (several mV/°C) in power MOSFETs.
  A hot MOSFET therefore leaks more and is easier to turn on by accident.
+ **Body effect:** reverse bias between source and body (V_SB > 0 for N-channel) raises the magnitude of V_TH. For N-channel:
  $V_{TH} = V_{TH0} + \gamma\left(\sqrt{2\phi_F + V_{SB}} - \sqrt{2\phi_F}\right)$.
  Discrete parts normally have the body tied to the source, so it matters mainly inside ICs.

## 5. MOSFET as a switch

+ **Logic-level check.** V_GS(th) is where the MOSFET *starts* to conduct, not where it is fully on (section 4).
  A part with V_GS(th) = 2–4 V may barely conduct at 3.3 V. Check that the datasheet specifies R_DS(on) at a V_GS at or below your GPIO voltage.
+ **Gate resistor R_G** (100–330 Ω from a GPIO): limits the gate charging peak and damps ringing at the edges. A larger R_G slows the edges, which raises switching loss at high PWM frequencies.
+ **Gate pull-down** (10–100 kΩ gate to source): keeps the MOSFET off while the driver is floating, e.g. during MCU boot.
+ **High side:** a P-channel high-side switch needs its gate pulled up to the source (supply) voltage to turn off, so a 3.3 V GPIO cannot drive it directly from a higher rail; add an N-channel or NPN stage.
  An N-channel on the high side needs a gate voltage above the supply (gate driver with bootstrap or charge pump).
+ **Switching speed** is set by the gate charge Q_g and the driver current, with no storage-time delay: [transistor_high_frequency.md](transistor_high_frequency.md#42-mosfet-gate-charge-q_g).

The complete low-side circuit for a 12 V load from a 3.3 V / 5 V GPIO, with part choices and a flyback diode: [transistor_BJT_MOSFET.md](transistor_BJT_MOSFET.md#3-low-side-switch-for-a-gpio-12-v-load-33-v--5-v-pwm).

## Related notes

+ [BJT_basics.md](BJT_basics.md): the BJT counterpart (NPN vs. PNP, regions, breakdown, BJT as a switch)
+ [transistor_BJT_MOSFET.md](transistor_BJT_MOSFET.md): BJT vs. MOSFET, on-state loss crossover, switching a load from a GPIO
+ [transistor_amplifier_configs.md](transistor_amplifier_configs.md): CS/CD/CG stages, small-signal parameters
+ [transistor_high_frequency.md](transistor_high_frequency.md): MOSFET capacitances, Miller effect, gate charge
+ [amplifier_2N7000.md](amplifier_2N7000.md): worked 2N7000 design, threshold spread
+ [voltage_mismatch.md](voltage_mismatch.md): MOSFET level shifters between 3.3 V and 5 V logic

## Reference

+ [All About Circuits: Insulated-Gate Field-Effect Transistors](https://www.allaboutcircuits.com/textbook/semiconductors/chpt-7/insulated-gate-field-effect-transistors-mosfet/)
+ [TI: Fundamentals of MOSFET and IGBT Gate Driver Circuits (SLUA618)](https://www.ti.com/lit/ml/slua618a/slua618a.pdf)
+ B. Razavi: *Design of Analog CMOS Integrated Circuits* (MOSFET physics, regions, body effect)
