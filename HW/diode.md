# Diode: PN junction, breakdown, equivalent resistance, types

A **diode** is a two-terminal device, **anode** (+ in forward bias) and **cathode** (−, the striped end of the package), that conducts in one direction and blocks in the other.
Most diodes are a **PN junction**: the boundary inside one semiconductor crystal where a **P-type** region (majority carriers: holes; the anode side) meets an **N-type** region (majority carriers: electrons; the cathode side).
Schottky diodes use a metal–semiconductor junction instead.

The same junction is the building block of bipolar transistors, see [BJT_basics.md](BJT_basics.md).

## 1. Formation and equilibrium

When P-type and N-type regions meet, two opposing processes run until they balance:

1. **Diffusion:** the concentration difference drives electrons from the N-side into the P-side and holes from the P-side into the N-side, where they recombine near the boundary.
2. **Depletion region:** the carriers that leave uncover fixed dopant ions: **negative acceptor ions** on the P-side and **positive donor ions** on the N-side.
   This zone, almost empty of mobile carriers, is the **depletion region** (space-charge region).
3. **Built-in field and drift:** the fixed charges create an electric field pointing from the N-side to the P-side, which pushes carriers back (**drift current**).
   In equilibrium the drift current cancels the diffusion current, and the junction has a **built-in potential** V_bi.

For silicon, V_bi is roughly 0.6–0.9 V, depending on the doping (V_bi = V_T · ln(N_A N_D / n_i²)).
It cannot be measured with a voltmeter across the diode, and it is not the same thing as the forward voltage drop of about 0.6–0.7 V, although the two are similar in size.

## 2. Behavior under bias

| Mode | External connection | Depletion region | Current |
| --- | --- | --- | --- |
| **Zero bias** | none | equilibrium width | net current zero (diffusion balances drift) |
| **Forward bias** | + to P-side, − to N-side | **narrows**, barrier drops to V_bi − V_D | grows exponentially with V_D; becomes significant around 0.6 V for silicon (about 0.2–0.3 V for germanium) |
| **Reverse bias** | − to P-side, + to N-side | **widens**, barrier rises | small, nearly constant reverse current until breakdown (section 3) |

The ideal current–voltage relationship is the **Shockley diode equation**:

$$I = I_S\left(e^{\frac{V_D}{n V_T}} - 1\right)$$

I_S is the reverse saturation current, V_D the diode voltage, n the ideality factor (about 1–2), and V_T = kT/q ≈ 25–26 mV at room temperature the thermal voltage.
A real diode's reverse current is larger than I_S (generation current, surface leakage) and roughly doubles every 10 °C.
The equation has no threshold: the "knee" or "turn-on" voltage is only where the exponential becomes visible on the current scale in use.

### 2.1 Why the depletion region narrows or widens

+ **Forward bias:** the applied voltage opposes the built-in field. Majority carriers (holes from the P-side, electrons from the N-side) move toward the junction and neutralize ions at the edges of the depletion region.
  Fewer uncovered ions means a narrower region and a lower barrier, so more majority carriers have enough energy to diffuse across.
+ **Reverse bias:** the applied voltage adds to the built-in field. Majority carriers are pulled away from the junction and uncover more ions, so the region widens and the barrier rises.
  Only minority carriers, generated thermally, are swept across: the small reverse current.

For an abrupt junction, the width follows the square root of the barrier:

$$W = \sqrt{\frac{2\varepsilon}{q}\left(\frac{1}{N_A} + \frac{1}{N_D}\right)(V_{bi} - V_D)}$$

Example with V_bi = 0.8 V, relative to the zero-bias width W_0:

| V_D | Barrier V_bi − V_D | W / W_0 |
| --- | --- | --- |
| +0.6 V | 0.2 V | 0.5 |
| 0 V | 0.8 V | 1 |
| −5 V | 5.8 V | 2.7 |

**The region narrows in forward bias but does not disappear.** W would reach zero only at V_D = V_bi, and in normal operation the junction voltage stays below that:
the current rises so steeply that any extra supply voltage drops across the series resistor and the diode's own bulk resistance instead.
At very high current the formula no longer holds, because the injected carriers are not negligible in the depletion region.

## 3. Reverse breakdown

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

## 4. Equivalent resistance and circuit models

A diode is **nonlinear**, so it has no single resistance. Which equivalent to use depends on the question:

| Question | Model | Value |
| --- | --- | --- |
| DC voltage and current at one operating point | **static resistance** R_DC | V_D / I_D |
| Response to a small AC signal on top of a DC bias | **dynamic (small-signal) resistance** r_d | n V_T / I_D |
| Large signals, on/off behavior | **piecewise-linear**: V_D0 in series with r_f | V_D0 ≈ 0.6–0.7 V for silicon, r_f from the I–V curve |
| Reverse bias below breakdown | **open circuit** | V_R / I_leak, typically MΩ to GΩ; falls as temperature rises |

**Dynamic resistance** is the inverse slope of the I–V curve at the bias point, from differentiating the Shockley equation (for I_D ≫ I_S):

$$r_d = \left.\frac{dV_D}{dI_D}\right|_{I_D} \approx \frac{n V_T}{I_D}$$

Both resistances fall as the current rises, but r_d is much smaller than R_DC, because the voltage rises only by about n · 60 mV per decade of current.
Example for an ideal silicon junction with n = 1, V_T = 26 mV, and V_D = 0.70 V at 10 mA:

| I_D | V_D | R_DC = V_D / I_D | r_d = n V_T / I_D |
| --- | --- | --- | --- |
| 0.1 mA | 0.58 V | 5.8 kΩ | 260 Ω |
| 1 mA | 0.64 V | 640 Ω | 26 Ω |
| 10 mA | 0.70 V | 70 Ω | 2.6 Ω |
| 100 mA | 0.76 V | 7.6 Ω | 0.26 Ω |

+ **Do not mix them up:** R_DC does not predict the response to a small signal, and r_d · I_D does not give the DC voltage (it is always just n V_T).
+ **Small means small:** r_d is valid only while the AC voltage across the junction is well below n V_T, a few mV in practice.
+ **Series resistance:** a real diode adds the bulk and contact resistance R_S (from well below 1 Ω in power diodes to a few Ω in small ones).
  It dominates at high current, where the measured V_D is higher than in the table.
+ **High frequency:** the junction (depletion) capacitance, and in forward bias also the diffusion capacitance, are in parallel with r_d.

**Piecewise-linear model:** V_D ≈ V_D0 + r_f · I_D when conducting, open circuit otherwise. V_D0 and r_f come from a straight line fitted over the current range in use, so they are not constants of the diode.
Fitting the table between 1 mA and 10 mA gives r_f = 0.06 V / 9 mA ≈ 6.7 Ω and V_D0 ≈ 0.63 V.
For hand calculations with supplies of several volts, a constant drop of 0.7 V (r_f = 0) is usually enough.

**Worked example:** a 5 V supply with 100 mV of ripple feeds a silicon diode (cathode to GND) through 1 kΩ. The output is taken across the diode.

1. DC with the constant-drop model: I_D = (5 − 0.7) V / 1 kΩ = 4.3 mA.
2. Small signal: r_d = 26 mV / 4.3 mA ≈ 6 Ω (n = 1).
3. Output ripple: 100 mV · 6 / (1000 + 6) ≈ 0.6 mV, small enough for the r_d model to hold.

The same idea gives the emitter resistance of a BJT, r_e ≈ V_T / I_E (see [transistor_amplifier_configs.md](transistor_amplifier_configs.md)).
In breakdown, a Zener diode has its own dynamic resistance (Z_ZT on datasheets), specified at a test current.

## 5. Diode types and selection

| Type | Function | Key characteristics | Typical applications |
| --- | --- | --- | --- |
| **Rectifier** (1N4007) | converts AC to DC, blocks reverse voltage | high current and reverse-voltage ratings; about 0.7–1 V forward drop; slow reverse recovery | power-supply rectifiers, reverse-polarity protection, slow flyback diodes |
| **Small-signal / switching** (1N4148) | fast switching of small currents | low capacitance, reverse recovery of a few ns, low current rating | clipping and clamping, signal steering, diode logic |
| **Schottky** (1N5819, BAT54) | low forward drop, fast switching | metal–semiconductor junction; about 0.2–0.4 V forward drop (more at rated current); no minority-carrier reverse recovery; **higher reverse leakage** and lower reverse-voltage ratings than silicon PN diodes | switching regulators (buck/boost), OR-ing supplies, polarity protection, fast flyback diodes |
| **Zener** | reference or regulated voltage | designed to operate in reverse breakdown at a specified V_Z | voltage references, shunt regulators, overvoltage clamps |
| **LED** | emits light in forward bias | electroluminescence; color set by the semiconductor bandgap; needs current limiting | indicators, lighting, displays, optical links |
| **Photodiode** | converts light into current | reverse-biased (photoconductive, fast) or unbiased (photovoltaic) | light sensors, fiber-optic receivers, IR remote receivers |
| **TVS / ESD diode** | absorbs fast voltage spikes and surges | very fast clamping, high surge-current capability; uni- or bidirectional | ESD protection on USB, HDMI, and other ports; automotive and industrial surge protection |
| **Varactor (varicap)** | voltage-controlled capacitor | reverse bias changes the depletion width and therefore the junction capacitance | VCOs in PLLs, RF tuners, FM modulators |

### 5.1 Notes on the types

+ **Zener:** the voltage stays nearly constant over a wide range of reverse current, so a series resistor is enough for a simple shunt regulator.
  Despite the name, Zener diodes above about 6 V use avalanche breakdown (section 3).
+ **TVS and ESD arrays:** avalanche diodes that break down quickly during a spike, clamp the voltage, and shunt the energy away from sensitive ICs.
+ **Rectifiers and power diodes** are not meant to operate in breakdown:
  their peak reverse voltage rating (PIV, or V_RRM on datasheets) must exceed the highest reverse voltage in the circuit, with margin.
+ **LEDs:** electrons and holes recombine in a forward-biased junction and emit light. Efficient emission needs a direct-bandgap compound semiconductor (e.g. GaAs, InGaN);
  silicon has an indirect bandgap and emits almost no light.
+ **Photodiodes and solar cells:** the junction field separates electron–hole pairs generated by light.

### 5.2 Choosing one

+ **Low forward drop and fast switching** (switching regulators, battery-powered polarity protection): a **Schottky**. Check its reverse leakage, which rises steeply with temperature.
+ **Steady reference voltage**: a **Zener** in reverse breakdown with a series resistor that keeps its current within its rated range.
  For a precise reference, a shunt reference IC (TL431) or a dedicated voltage-reference IC is more accurate.
+ **ESD or surge protection on a pin**: a **TVS diode** with a reverse standoff voltage V_RWM at or above the line's highest normal voltage, and a clamping voltage V_C (at the expected surge current) below the IC's absolute maximum rating.
  On high-speed lines (USB, HDMI) use a low-capacitance ESD array.
+ **Emitting or sensing light**: an **LED** to emit it, a **photodiode** to sense it.

Flyback diode selection for relays and motors: [transistor_BJT_MOSFET.md](transistor_BJT_MOSFET.md#3-low-side-switch-for-a-gpio-12-v-load-33-v--5-v-pwm).

## Related notes

+ [electronic_components.md](electronic_components.md): overview of the parts on a board
+ [BJT_basics.md](BJT_basics.md): NPN vs. PNP, operating regions, breakdown ratings
+ [transistor_BJT_MOSFET.md](transistor_BJT_MOSFET.md): switching a load from a GPIO, with a flyback diode
+ [transistor_amplifier_configs.md](transistor_amplifier_configs.md): small-signal models of transistor stages

## Reference

+ [All About Circuits: The P-N Junction](https://www.allaboutcircuits.com/textbook/semiconductors/chpt-2/the-p-n-junction/)
+ [All About Circuits: Zener Diodes](https://www.allaboutcircuits.com/textbook/semiconductors/chpt-3/zener-diodes/)
+ A. S. Sedra, K. C. Smith: *Microelectronic Circuits* (diodes)
