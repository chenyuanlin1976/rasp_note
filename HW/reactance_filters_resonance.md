# Reactance, RC filters, and LC resonance

Capacitors and inductors do not change the frequency of a sine wave (they are linear), but their opposition to AC, the **reactance**, depends on frequency in opposite ways.
As frequency rises, a capacitor's reactance falls and an inductor's rises.
This shifts the phase between voltage and current, makes RC and RL networks into filters, and makes L and C together resonate.

The parts themselves (decoupling, bulk capacitors, ferrite beads) are described in [electronic_components.md](electronic_components.md#2-passive-components).

## 1. Reactance of C and L

$$X_C = \frac{1}{2\pi f C} \qquad\qquad X_L = 2\pi f L$$

| Property | Capacitor C | Inductor L |
| --- | --- | --- |
| **Stores energy in** | Electric field; resists changes in **voltage** (I = C · dV/dt) | Magnetic field; resists changes in **current** (V = L · dI/dt) |
| **Reactance vs. frequency** | Falls as f rises | Rises as f rises |
| **At DC / low frequency** | Very high: nearly an open circuit, blocks DC | Very low: nearly a short (only winding resistance), passes DC |
| **At high frequency** | Low: a bypass path for AC | High: chokes fast current changes |
| **Phase (ideal part)** | Current **leads** voltage by 90° | Current **lags** voltage by 90° |

A resistor keeps voltage and current in phase. In RC, RL and RLC networks the phase angle changes continuously with frequency.

## 2. First-order RC and RL filters

```text
RC low-pass                    RC high-pass

Vin ── R ──┬── Vout            Vin ── C ──┬── Vout
           │                              │
           C                              R
           │                              │
GND ───────┴───                GND ───────┴───
```

The **cutoff (corner) frequency** f_c is where |X_C| = R. There the output is 1/√2 ≈ 0.707 of the passband value (−3 dB):

$$f_c = \frac{1}{2\pi R C} \qquad \omega_c = \frac{1}{RC} \qquad\qquad \text{RL filter: } f_c = \frac{R}{2\pi L}$$

| | Low-pass (C to ground) | High-pass (R to ground) |
| --- | --- | --- |
| **Passes** | f ≪ f_c | f ≫ f_c |
| **At f_c** | \|V_out\| = 0.707 · \|V_in\|, phase −45° | \|V_out\| = 0.707 · \|V_in\|, phase +45° |
| **Far from f_c** | Falls at −20 dB/decade above f_c, phase → −90° | Falls at −20 dB/decade below f_c, phase → +90° |

**Which R?** R is the total resistance the capacitor sees: source resistance plus the series resistor, in parallel with the load (the Thevenin resistance at the capacitor).
A load on a low-pass output also divides down the passband gain. The coupling and bypass capacitor sizing in [amplifier_2N3904.md](amplifier_2N3904.md) and [transistor_amplifier_configs.md](transistor_amplifier_configs.md#45-example-and-c_e-sizing) applies the same rule.

**Example 1: R = 1.0 kΩ, C = 10 nF.**
RC = 1.0 × 10⁻⁵ s, so f_c = 1 / (2π · 1.0 × 10⁻⁵ s) ≈ **15.9 kHz**.
A 10 V peak sine at 15.9 kHz comes out at 10 V / √2 ≈ 7.07 V peak.

**Example 2: R = 2.2 kΩ, C = 4.7 nF.**
RC = (2.2 × 10³ Ω)(4.7 × 10⁻⁹ F) = 1.034 × 10⁻⁵ s, so f_c ≈ **15.4 kHz**.

## 3. LC resonance

With both L and C in a circuit, their reactances cancel at the frequency where X_L = X_C:

$$2\pi f_r L = \frac{1}{2\pi f_r C} \quad\Rightarrow\quad f_r = \frac{1}{2\pi\sqrt{LC}} \qquad \omega_r = \frac{1}{\sqrt{LC}}$$

+ **Series RLC:** at f_r the net reactance is zero, so the impedance is purely resistive and minimal (Z = R), the current is maximal, and voltage and current are in phase. Below f_r the circuit is capacitive, above it inductive.
+ **Parallel LC (tank):** at f_r the currents in L and C are equal and opposite, so a large current circulates inside the tank while little flows from the source: the impedance is maximal (infinite for ideal parts). Tuned RF amplifiers, LC oscillators and crystal-like filters use this.
  With winding resistance in series with L, the frequencies of maximum impedance and of zero phase move slightly away from 1/(2π√LC); for a high-Q tank the difference is negligible.
+ **Resistance does not set f_r** (for ideal parts), but it sets the damping, the quality factor Q, and the bandwidth.

**Quality factor and bandwidth (series RLC):**

$$Q = \frac{2\pi f_r L}{R} = \frac{1}{R}\sqrt{\frac{L}{C}} \qquad\qquad \Delta f_{-3\,dB} = \frac{f_r}{Q}$$

At resonance the voltage across L (or C) is Q times the source voltage, so a high-Q series circuit can develop much more voltage across its reactive parts than it is driven with.

**Example 3: series RLC with R = 50 Ω, L = 100 µH, C = 100 pF.**

+ LC = 1.0 × 10⁻¹⁴ s², √(LC) = 1.0 × 10⁻⁷ s, so f_r = 1 / (2π · 1.0 × 10⁻⁷ s) ≈ **1.59 MHz**.
+ At f_r, X_L = X_C = √(L/C) = 1 kΩ; the impedance is R = 50 Ω at 0° phase.
+ Q = 1000 Ω / 50 Ω = **20**, so the −3 dB bandwidth is 1.59 MHz / 20 ≈ **80 kHz**.

**Example 4: L = 47 µH, C = 220 pF.**
LC = 1.034 × 10⁻¹⁴ s², √(LC) ≈ 1.017 × 10⁻⁷ s, so f_r ≈ **1.57 MHz**.
Take the square root of the product before dividing; forgetting it is the usual mistake.

## 4. Real parts: ESR, ESL, and self-resonance

Every real component has parasitics:

+ A **capacitor** has series resistance (ESR) and series inductance (ESL) from its leads, terminations and internal structure.
+ An **inductor** has winding resistance (DCR) and capacitance between its turns.

Each part therefore resonates by itself at its **self-resonant frequency (SRF)**:

+ A capacitor is capacitive below its SRF, purely resistive (ESR) at it, and **inductive above** it. Example: 100 nF with 0.5 nH ESL (a small MLCC plus its pads and vias) has an SRF of about 22 MHz; above that, a smaller-ESL capacitor or a better layout helps more than more capacitance. This is why decoupling uses small packages placed close to the pins.
+ An inductor is inductive below its SRF and **capacitive above** it, so it stops choking. Choose an inductor or ferrite bead whose SRF is well above the frequencies it must block.

## 5. Quick reference

| Quantity | RC cutoff f_c | LC resonance f_r |
| --- | --- | --- |
| **Condition** | X_C = R | X_L = X_C |
| **Formula** | 1 / (2πRC) | 1 / (2π√(LC)) |
| **Depends on R?** | Yes, f_c ∝ 1/R | No (ideal parts); R sets Q and bandwidth |
| **Phase at that frequency** | ±45° (low-pass / high-pass) | 0° (series: Z = R; parallel: Z maximal) |

## Related notes

+ [electronic_components.md](electronic_components.md): resistors, capacitors, inductors and ferrite beads on a board
+ [transistor_high_frequency.md](transistor_high_frequency.md): transistor capacitances, f_T, Miller effect
+ [transistor_amplifier_configs.md](transistor_amplifier_configs.md): emitter bypass capacitor sizing
+ [amplifier_2N3904.md](amplifier_2N3904.md), [amplifier_2N7000.md](amplifier_2N7000.md): coupling capacitor corner frequencies in worked designs

## Reference

+ [All About Circuits textbook, Vol. II: Alternating Current (reactance, filters, resonance)](https://www.allaboutcircuits.com/textbook/alternating-current/)
+ P. Horowitz, W. Hill: *The Art of Electronics*, chapter 1 (RC filters, LC circuits)
