# Transistors: BJT vs. MOSFET, and switching a load from a GPIO

BJTs (bipolar junction transistors) and FETs (field-effect transistors, in practice mostly MOSFETs) do 2 jobs in a circuit:
**switching** (on/off, PWM) and **amplification** (gain, buffering).
For the component basics, see [electronic_components.md](electronic_components.md#3-semiconductors).

The main difference is how they are controlled:

+ **BJT, current-controlled**: a base current I_B controls a larger collector–emitter current, I_C ≈ β × I_B in the active region.
  It needs base current the whole time it is on. Fully on (saturated), it drops a roughly constant V_CE(sat) ≈ 0.1–0.3 V.
+ **MOSFET, voltage-controlled**: the gate–source voltage V_GS controls the drain–source channel.
  The insulated gate draws almost no steady current; it only needs current to charge and discharge the gate capacitance when switching.
  Fully on, it behaves like a small resistor, R_DS(on), so the drop is I_D × R_DS(on).

## 1. Applications

### 1.1 Switching and PWM

+ **Low-side switch**: an NPN BJT or N-channel MOSFET between the load and GND.
  The control voltage is referenced to GND, so a GPIO pin can drive it directly. This is the usual choice (section 3).
+ **High-side switch**: a PNP BJT or P-channel MOSFET between the supply and the load, used when the load must stay connected to GND
  (e.g. a load that shares ground with other circuits, or switching a whole power rail).
  If the supply is higher than the GPIO voltage, the GPIO can't turn a P-channel off directly; drive its gate through a small NPN/N-channel stage.
  An N-channel on the high side needs a gate voltage above the supply (gate driver with bootstrap or charge pump).
+ **PWM**: switching fast varies the average power to LEDs, fans, or brushed DC motors (frequencies: [../Comm/pwm_remote_ctrl.md](../Comm/pwm_remote_ctrl.md)).
  MOSFETs are preferred for higher currents and higher PWM frequencies because of low R_DS(on) and no stored-charge turn-off delay.

### 1.2 Amplification

The transistor is biased in its linear region: the **active** region for a BJT, the **saturation** region for a MOSFET
(the names are confusing: BJT "saturation" means fully on, MOSFET "saturation" is the amplifying region; see section 2.1).
Configurations, gain formulas, and worked examples: [transistor_amplifier_configs.md](transistor_amplifier_configs.md).

+ **Common emitter (BJT) / common source (MOSFET)**: voltage gain with phase inversion. Audio preamps, sensor front-ends.
+ **Differential pair**: 2 matched transistors amplify the difference between 2 inputs and reject common-mode noise. The input stage of op-amps.
+ **Emitter follower (BJT) / source follower (MOSFET)**: voltage gain ≈ 1, high input impedance, low output impedance.
  A buffer that lets a high-impedance source drive a heavier load or a long cable.

### 1.3 Power conversion and drivers

+ **DC-DC converters and H-bridges**: power MOSFETs switch at tens of kHz up to a few MHz
  (buck converter: [electronic_components.md](electronic_components.md#6-buck-converter)).
+ **Pre-drivers / level shifters**: small BJTs or MOSFETs drive larger switches, relay coils, or translate logic levels
  ([voltage_mismatch.md](voltage_mismatch.md)).

## 2. BJT vs. MOSFET

| Aspect | BJT (NPN / PNP) | MOSFET (N-channel / P-channel) |
| --- | --- | --- |
| Control | Base current I_B | Gate–source voltage V_GS |
| Input | Needs continuous base current (series resistor) | Capacitive gate, ~0 DC current, charge needed when switching |
| On-state drop | V_CE(sat) ≈ 0.1–0.3 V, roughly constant | I_D × R_DS(on), very low in power MOSFETs |
| Switching | Slower turn-off (stored charge); drive power grows with load current | Fast if the gate charge is driven well; preferred for PWM and power |
| Small-signal | High transconductance (g_m = I_C / V_T) for a given current | High input impedance; RF and integrated circuits (CMOS) |
| Typical GPIO use | Small loads (LEDs, relay coils, < ~0.5 A) | Anything from small loads to many amperes |

### 2.1 Operating regions and the naming trap

The word **saturation** means opposite things for the two devices:
BJT saturation is the fully-on switch state, while MOSFET saturation is the amplifying region.
The names come from different features of each device:

+ **BJT:** the **active** region is where the transistor actively amplifies, turning a small base current into a proportional collector current.
  In **saturation** both junctions are forward-biased and the base is flooded with carriers.
  The collector current hits a ceiling set by the external circuit, so more base drive gives little more I_C.
+ **MOSFET:** the names describe the shape of the I_D–V_DS curve. In the **triode** (linear, ohmic) region the channel runs continuously from source to drain,
  and I_D rises with V_DS like a resistor. Once V_DS passes V_GS − V_TH, the channel **pinches off** near the drain,
  and I_D **saturates**: it levels off and depends mainly on V_GS.

**Why "triode".** The name is an analogy to the vacuum-tube triode, whose plate current depends on both the grid voltage and the plate voltage.
In the MOSFET triode region I_D likewise depends on both V_GS and V_DS. In saturation the flat curves look more like those of a pentode, whose plate current hardly depends on the plate voltage.
The name says nothing about terminals: a MOSFET has four (gate, drain, source, body).

N-channel enhancement MOSFET regions (for a P-channel, reverse all polarities):

| Region | Condition | Drain current |
| --- | --- | --- |
| **Cutoff** | V_GS < V_TH | no inversion channel; I_D ≈ 0 (subthreshold leakage only) |
| **Triode** | V_GS > V_TH and V_DS < V_GS − V_TH | $I_D = \mu_n C_{ox}\frac{W}{L}\left[(V_{GS} - V_{TH})V_{DS} - \frac{V_{DS}^2}{2}\right]$; for small V_DS a voltage-controlled resistor, fully on: R_DS(on) |
| **Saturation** | V_GS > V_TH and V_DS ≥ V_GS − V_TH | $I_D = \frac{1}{2}\mu_n C_{ox}\frac{W}{L}(V_{GS} - V_{TH})^2(1 + \lambda V_{DS})$; nearly flat vs. V_DS |

**Deep triode (V_DS ≪ 2(V_GS − V_TH)).** The V_DS² term drops out, I_D ≈ μ_n C_ox (W/L)(V_GS − V_TH) · V_DS, and the channel is a resistor set by V_GS:

$$R_{DS} \approx \frac{1}{\mu_n C_{ox}\frac{W}{L}(V_{GS} - V_{TH})}$$

That is why the region is also called **linear** or **ohmic**, and why a higher gate drive lowers R_DS(on) (section 2.2). Analog switches and MOSFET attenuators use this region.

Side by side, by role (NPN and N-channel enhancement MOSFET):

| Role | BJT region | BJT condition | MOSFET region | MOSFET condition |
| --- | --- | --- | --- | --- |
| **Off (open switch)** | Cutoff | V_BE below turn-on (≈ 0.5 V), BC reverse-biased | Cutoff | V_GS < V_TH |
| **Linear amplifier** | Forward-active | BE forward, BC reverse; V_CE > V_CE,sat | **Saturation** | V_GS > V_TH and V_DS ≥ V_GS − V_TH |
| **On (closed switch)** | **Saturation** | both junctions forward-biased; V_CE,sat ≈ 0.05–0.3 V | Triode | V_GS well above V_TH and V_DS < V_GS − V_TH; drop ≈ I_D × R_DS(on) |

| Aspect | BJT (NPN) | MOSFET (N-channel) |
| --- | --- | --- |
| **Control input current** | I_B ≈ I_C / β | I_G ≈ 0 (gate leakage only) |
| **Amplifier current law** | $I_C = I_S e^{V_{BE}/V_T}(1 + V_{CE}/V_A) \approx \beta I_B$ | square law above, in saturation |
| **Output curve in the amplifier region** | nearly flat vs. V_CE; slope from the Early voltage V_A | nearly flat vs. V_DS; slope from channel-length modulation λ |
| **Fully-on behavior** | roughly constant drop V_CE,sat; I_C set by the external circuit | resistor R_DS(on); I_D depends on both V_GS and V_DS |

**Quick check before analyzing an amplifier:**

+ **BJT:** V_BE ≈ 0.6–0.7 V (silicon) and V_CE > V_CE,sat (≈ 0.2 V). Details and a worked example: [BJT_basics.md](BJT_basics.md#2-bjt-operating-regions).
+ **MOSFET:** V_GS > V_TH and V_DS ≥ V_GS − V_TH, i.e. the drain is no more than V_TH below the gate (V_D ≥ V_G − V_TH).
+ **Mnemonic:** BJT active = MOSFET saturation (amplify); BJT saturation = MOSFET triode (switch on).

### 2.2 On-state loss: R_DS(on) vs. V_CE(sat)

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
  (GPIO check: section 3).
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

**BJT equivalent: V_CE(sat).** A saturated BJT has no true ohmic on-resistance.
Its drop is a junction offset plus a smaller resistive part: V_CE(sat) ≈ V_offset + I_C × R_sat,
about 0.05–0.3 V for small-signal parts at moderate current and up to 1–2 V for power BJTs at high current (datasheets plot V_CE(sat) vs. I_C).
So its loss grows roughly linearly with current, plus the base drive loss:

P_cond(BJT) ≈ I_C × V_CE(sat) + I_B × V_BE(sat)

| Aspect | MOSFET R_DS(on) | BJT V_CE(sat) |
| --- | --- | --- |
| On-state model | resistor (mΩ to Ω) | junction offset + small resistance (V) |
| Loss scaling | I_D² × R_DS(on) | ≈ I_C × V_CE(sat) + I_B × V_BE(sat) |
| Drive | gate voltage; no steady gate current | continuous base current, forced β ≈ 10–20 (section 3) |
| At low current | tiny drop: 10 mA × 10 mΩ = 0.1 mV | still ≈ 0.05–0.2 V |
| At high voltage | R_DS(on) rises steeply with V_DSS | conductivity modulation keeps the drop moderate; the IGBT (MOSFET gate + bipolar output) uses this |

**Crossover.** The MOSFET has the lower drop while I × R_DS(on) < V_CE(sat), i.e. I < V_CE(sat) / R_DS(on).
Example: V_CE(sat) = 0.2 V vs. R_DS(on) = 20 mΩ gives 10 A, and with a 2 mΩ part the MOSFET wins up to 100 A.
That is why low-voltage rails carrying many amperes use MOSFETs.
Bipolar conduction wins mainly at hundreds of volts, where in practice IGBTs have replaced discrete power BJTs.
BJTs also turn off more slowly (storage time: stored base charge must be cleared), which limits their switching frequency; storage time and MOSFET gate charge are compared in [transistor_high_frequency.md](transistor_high_frequency.md#4-switching-speed-bjt-storage-time-vs-mosfet-gate-charge).
Discrete BJTs remain common for cheap, low-frequency, small-load switching and for linear/analog stages.

### 2.3 Reading the MOSFET symbol: which way the arrow points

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

### 2.4 Threshold voltage V_GS(th): typical values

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
  A low R_DS(on) needs a V_GS well above it (logic-level check: section 3).
+ **It varies from part to part.** Datasheets often give a 2:1 range or wider, e.g. 0.8–3.0 V for the 2N7000 ([amplifier_2N7000.md](amplifier_2N7000.md)).
  For a switch, use the maximum to check turn-on and the minimum to check that it stays off.
+ **Its magnitude drops as temperature rises:** roughly 1–3 mV/°C in small-signal and IC devices, and often faster (several mV/°C) in power MOSFETs.
  A hot MOSFET therefore leaks more and is easier to turn on by accident.
+ **Body effect:** reverse bias between source and body (V_SB > 0 for N-channel) raises the magnitude of V_TH. For N-channel:
  $V_{TH} = V_{TH0} + \gamma\left(\sqrt{2\phi_F + V_{SB}} - \sqrt{2\phi_F}\right)$.
  Discrete parts normally have the body tied to the source, so it matters mainly inside ICs.

## 3. Low-side switch for a GPIO (12 V load, 3.3 V / 5 V PWM)

For medium or high currents and PWM, a **logic-level N-channel MOSFET** is the usual choice: low conduction loss (I² × R_DS(on), section 2.2)
and no steady gate current. An NPN BJT is fine for small loads.

```text
            V_load (+12 V)
               |
        +------+------+
        |             |
      load        D1 (cathode to +12 V)    D1 only for inductive loads
        |             |                    (motor, fan, relay, solenoid)
        +------+------+
               |
               D (drain)  / C (collector)
GPIO --R_G----G  Q1        / B (base), with R_B instead of R_G
          |    S (source) / E (emitter)
         R_PD  |
          |    |
GND ------+----+---- GND of the load supply (common ground)
```

| Part | MOSFET | BJT |
| --- | --- | --- |
| Q1 | Logic-level N-channel: AO3400A, IRLML6344 (SOT-23, rated at V_GS = 2.5 V, a few A); IRLZ44N (TO-220, rated from V_GS = 4 V, so use it with 5 V drive) | NPN: 2N3904 for small loads up to ~100 mA (section 3.1); BC337, 2N2222 / PN2222A for loads up to a few hundred mA |
| Series resistor | R_G = 100–330 Ω: limits the gate charging peak and damps ringing at the edges | R_B from the base current, see below |
| Pull-down R_PD | 10–100 kΩ gate to GND | 10–100 kΩ base to GND |
| D1 | Schottky (1N5819, 40 V / 1 A) or ultrafast (UF4007) for PWM; 1N4007 is fine for a relay switched only occasionally | same |

+ **Pull-down**: keeps the switch off while the MCU boots, its pin is an input, or the cable is disconnected.
+ **Flyback diode**: across the inductive load, cathode (striped end) to V_load, anode to the drain/collector.
  Its reverse voltage rating must exceed V_load and its current rating must cover the load current.
+ LEDs still need their own current-limiting resistor in series.

**Base resistor for a BJT.** Drive it into saturation with a forced β of about 10–20 (I_B ≈ I_C / 10 … I_C / 20),
and keep I_B within the GPIO's current limit. Example: 3.3 V GPIO, V_BE ≈ 0.7 V, 100 mA load, I_B ≈ 5 mA:
R_B ≈ (3.3 − 0.7) / 0.005 ≈ 520 Ω, so use 470 Ω.
Many MCU pins are specified for only a few mA, so for loads much above 100 mA use a MOSFET (or a Darlington / driver IC such as ULN2003).

**Logic-level check for a MOSFET.** V_GS(th) is where the MOSFET *starts* to conduct, not where it is fully on (section 2.4).
A part with V_GS(th) = 2–4 V may barely conduct at 3.3 V. Check that the datasheet specifies R_DS(on) at a V_GS at or below your GPIO voltage.

### 3.1 Example: 2N3904 switching a 20 mA LED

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

## 4. Build and test

1. **Check ratings and ground.** V_DS (MOSFET) or V_CEO (BJT) must exceed the load supply with margin (≥ 20–30 V for a 12 V rail; why V_CEO and not V_CBO: [BJT_basics.md](BJT_basics.md#3-bjt-breakdown-ratings)).
   The current rating and power dissipation (P ≈ I² × R_DS(on), or I_C × V_CE(sat)) must fit the load.
   Connect the MCU GND to the load supply GND.
   *Check:* continuity between both grounds, and no short between V_load and GND.
2. **Fit the series resistor and pull-down.**
   *Check:* with the MCU unpowered or the pin set as input, the gate/base measures ~0 V to GND.
3. **Connect the load and the flyback diode.**
   *Check:* diode stripe toward V_load; no bare leads touching neighbouring pins.
4. **Test static, then PWM.** Command 0 % and 100 % first, then 25 / 50 / 75 % duty cycle.
   *Check:* the load follows the duty cycle, and the transistor stays cool or only warm.

## 5. Troubleshooting

| Symptom | Likely causes |
| --- | --- |
| Transistor gets hot | MOSFET not fully on at the GPIO voltage (R_DS(on) specified only at 4.5 V / 10 V); BJT not saturated (R_B too large); PWM frequency too high for the gate drive (R_G too large, large gate charge); undersized part or no heatsink |
| Load turns on by itself or stays slightly on | Missing pull-down; wrong wiring (high side vs. low side); damaged, leaking transistor |
| MCU resets when a motor or relay switches | Inductive spikes or supply droop: diode missing or far from the load, missing decoupling/bulk capacitors, load current returning through the MCU's ground wire (route the load return directly to the supply) |
| P-channel high-side switch never turns off | Gate driven by a 3.3 V GPIO while the source is at 12 V; add an NPN/N-channel stage to pull the gate (section 1.1) |

## Related notes

+ [BJT_basics.md](BJT_basics.md): NPN vs. PNP, BJT operating regions
+ [transistor_amplifier_configs.md](transistor_amplifier_configs.md): CE/CC/CB and CS/CD/CG amplifier stages, small-signal gain
+ [transistor_high_frequency.md](transistor_high_frequency.md): high-frequency behavior, Miller effect, storage time vs. gate charge
+ [electronic_components.md](electronic_components.md): diodes, BJT, MOSFET, relay basics
+ [voltage_mismatch.md](voltage_mismatch.md): 3.3 V vs. 5 V logic and MOSFET level shifters
+ [power_tree.md](power_tree.md): power rails and sequencing
+ [../Comm/pwm_remote_ctrl.md](../Comm/pwm_remote_ctrl.md): PWM frequencies for LEDs, motors, fans

## Reference

+ [All About Circuits: Bipolar Junction Transistors](https://www.allaboutcircuits.com/textbook/semiconductors/chpt-4/bipolar-junction-transistors/)
+ [All About Circuits: Insulated-Gate Field-Effect Transistors](https://www.allaboutcircuits.com/textbook/semiconductors/chpt-7/insulated-gate-field-effect-transistors-mosfet/)
+ [onsemi: 2N3903, 2N3904 datasheet](https://www.onsemi.com/pdf/datasheet/2n3903-d.pdf)
+ [TI: Fundamentals of MOSFET and IGBT Gate Driver Circuits (SLUA618)](https://www.ti.com/lit/ml/slua618a/slua618a.pdf)