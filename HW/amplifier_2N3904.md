# 2N3904 amplifier stages: CE / CB / CC worked design at 2 mA

How the three configurations work, and where the formulas come from: [transistor_amplifier_configs.md](transistor_amplifier_configs.md).
The MOSFET counterpart of this note: [amplifier_2N7000.md](amplifier_2N7000.md).

The 2N3904 is a general-purpose small-signal NPN: f_T ≥ 300 MHz, V_CEO = 40 V, V_CBO = 60 V, I_C ≤ 200 mA (absolute maximum),
P_D = 625 mW at 25 °C in TO-92 (derate 5 mW/°C above), h_FE ≈ 100–300 at 10 mA.
Its use as a switch is in [transistor_BJT_MOSFET.md](transistor_BJT_MOSFET.md#31-example-2n3904-switching-a-20-ma-led).

## 1. Device values at I_E = 2 mA

Common assumptions: I_E = 2 mA, V_T ≈ 26 mV (kT/q is 25.7 mV at 25 °C; 26 mV is the usual round value), β = 150, so α = 150 / 151 ≈ 0.993.

+ r_e = V_T / I_E ≈ 26 mV / 2 mA = **13 Ω**, g_m ≈ 1 / r_e ≈ 77 mS
+ r_π = (β + 1) r_e ≈ 151 · 13 Ω ≈ **1.96 kΩ**

## 2. The three stages side by side

Example loads: CE and CB with R_C,eff = R_C ∥ R_L = 1.2 kΩ; CC with R_E = 1 kΩ and an AC-coupled R_L = 2 kΩ, so R_E,eff = 667 Ω;
base bias divider R_1 ∥ R_2 = 10 kΩ for CE and CC; CB with R_E = 1 kΩ.

| Quantity | CE (R_E bypassed) | CB | CC (emitter follower) |
| --- | --- | --- | --- |
| **Input → output** | base → collector | emitter → collector | base → emitter |
| **Input resistance, transistor** | r_π ≈ 1.96 kΩ | r_e ≈ 13 Ω | (β + 1)(r_e + R_E,eff) = 151 · 680 Ω ≈ 102.7 kΩ |
| **Input resistance, stage** | 10 kΩ ∥ 1.96 kΩ ≈ 1.6 kΩ | 1 kΩ ∥ 13 Ω ≈ 12.8 Ω | 10 kΩ ∥ 102.7 kΩ ≈ 9.1 kΩ |
| **Output resistance** | ≈ R_C (R_C ∥ r_o) | ≈ R_C | r_e + R_B,thev / (β + 1) ≈ 13–26 Ω (below) |
| **Voltage gain** | −R_C,eff / r_e ≈ −92 | +R_C,eff / r_e ≈ +92 | R_E,eff / (r_e + R_E,eff) ≈ 0.981 |
| **Current gain** | ≈ β = 150 | ≈ α = 0.993 | β + 1 = 151 |
| **Phase** | 180° | 0° | 0° |

+ **CE with R_E unbypassed:** a 1 kΩ R_E drops the gain to −1.2 kΩ / 1013 Ω ≈ −1.2 and raises the transistor input resistance to 151 · 1013 Ω ≈ 153 kΩ ([section 4.4](transistor_amplifier_configs.md#44-unbypassed-partly-bypassed-and-fully-bypassed-r_e) of the configurations note).
+ **CB source loading:** from a 1 kΩ source only 12.8 / 1012.8 ≈ 1.3 % of the signal reaches the emitter. CB needs a low-impedance (50 Ω line) or current source.
  R_E barely matters: any R_E ≥ 200 Ω leaves the input near 13 Ω.
+ **CE / CB output loading:** with R_C = 1.8 kΩ, a 10 kΩ load keeps 85 % of the unloaded gain, a 500 Ω load only 22 %.
+ **CC bias divider:** the 10 kΩ divider, not the 102.7 kΩ of the transistor, sets the stage input resistance. Larger divider resistors or bootstrapping raise it.

**CC output resistance.** The resistance at the base, R_B,thev = R_sig ∥ R_1 ∥ R_2, divided by β + 1, adds in **series** with r_e ([section 6.2](transistor_amplifier_configs.md#62-cc-buffer-in-front-of-a-low-impedance-load) of the configurations note):

+ R_B,thev = 50 Ω: 13 Ω + 50 Ω / 151 ≈ 13 + 0.33 ≈ **13.3 Ω**
+ R_B,thev = 2 kΩ: 13 Ω + 2 kΩ / 151 ≈ 13 + 13.2 ≈ **26 Ω**
+ R_E = 1 kΩ in parallel changes this very little (26.2 Ω ∥ 1 kΩ ≈ 25.5 Ω).

So r_e = 13 Ω is the floor at 2 mA; for a lower output resistance, raise the bias current.

## 3. Common-base bias design on a 9 V supply

Target: I_E ≈ 2 mA from V_CC = 9 V. The base is held by a divider and bypassed to ground by C_B; the signal is AC-coupled into the emitter.

```text
   V_CC = 9 V ---+-------------------+
                 |                   |
             R_1 30 kΩ           R_C 1.8 kΩ
                 |                   |
                 |                   +----||----> v_out
                 |                   |
   V_B ≈ 3 V ----+--------+------ B  C
                 |        |       Q1 2N3904
             R_2 15 kΩ  C_B 10 µF    E
                 |        |          |
                 |        |          +----||----< v_in (low-impedance source)
                 |        |          |
                 |        |      R_E 1.2 kΩ
                 |        |          |
   GND ----------+--------+----------+
```

1. **Target voltages.** V_B = 3.0 V leaves room for a stabilizing V_E and ~6 V of headroom.
   V_E = V_B − V_BE ≈ 3.0 − 0.7 = 2.3 V.
   The collector can fall to about V_E + 0.2 V ≈ 2.5 V before saturation (base–collector junction forward-biased), and rise to V_CC at cutoff,
   so center it near (9 + 2.3) / 2 ≈ 5.65 V.
2. **R_E** = V_E / I_E = 2.3 V / 2 mA = 1.15 kΩ. Use 1.2 kΩ (I_E ≈ 1.92 mA) or 1.1 kΩ (≈ 2.09 mA); V_BE and resistor tolerances matter more than the difference.
3. **Base divider.** I_B = I_E / (β + 1) ≈ 10–20 µA for β = 100–200.
   Let the divider carry about 10× the worst-case I_B, i.e. 0.2 mA:
   R_2 = 3.0 V / 0.2 mA = 15 kΩ, R_1 = 6.0 V / 0.2 mA = 30 kΩ (both E24).
   The divider's Thevenin resistance R_1 ∥ R_2 = 10 kΩ, so 20 µA of base current pulls V_B down by about 0.2 V (I_E falls to ≈ 1.75 mA with 1.2 kΩ).
   To compensate, use R_1 = 27 kΩ: open-circuit V_B = 9 V · 15 / 42 ≈ 3.21 V, R_th ≈ 9.6 kΩ, so 15–20 µA of base current brings V_B to about 3.0 V.
4. **R_C** = (9 − 5.65) V / 2 mA ≈ 1.68 kΩ. Use 1.8 kΩ: V_C ≈ 9 V − 1.92 mA · 1.8 kΩ ≈ 5.5 V,
   which leaves about 3 V of swing down (to ≈ 2.5 V) and 3.5 V up (to 9 V) without a load.
   With an AC-coupled load R_L the upward swing shrinks to about I_C (R_C ∥ R_L), e.g. ≈ 1.8 V for R_L = 2 kΩ.
5. **C_B.** The base must be an AC ground; any impedance Z_B left there appears at the emitter as Z_B / (β + 1) in series with r_e,
   and lets the base move with the signal.
   Make X_CB at the lowest frequency f_min small compared with the resistance at the base node, R_1 ∥ R_2 ∥ [r_π + (β + 1)(R_sig ∥ R_E)], a few kΩ here.
   With 3 kΩ and f_min = 100 Hz: C_B ≫ 1 / (2π · 100 Hz · 3 kΩ) ≈ 0.53 µF. 10 µF gives X_C ≈ 160 Ω at 100 Hz,
   which reflects to ≈ 1 Ω at the emitter, small against r_e ≈ 13 Ω.
6. **Input coupling capacitor.** It sees only R_sig + (r_e ∥ R_E), e.g. 50 + 13 ≈ 63 Ω, so for 100 Hz it needs ≈ 1 / (2π · 100 Hz · 63 Ω) ≈ 25 µF or more,
   the same issue as the emitter bypass capacitor of a CE stage ([section 4.5](transistor_amplifier_configs.md#45-example-and-c_e-sizing) of the configurations note).

| Part | Calculated | Standard value | Role |
| --- | --- | --- | --- |
| R_1 (to V_CC) | 30 kΩ | 30 kΩ, or 27 kΩ to offset the base current | upper divider resistor |
| R_2 (to GND) | 15 kΩ | 15 kΩ | lower divider resistor, V_B ≈ 3.0 V |
| R_E (to GND) | 1.15 kΩ | 1.2 kΩ (or 1.1 kΩ) | sets I_E ≈ 2 mA |
| R_C (to V_CC) | 1.68 kΩ | 1.8 kΩ | sets V_C ≈ 5.5 V |
| C_B (base to GND) | ≫ 0.53 µF at 100 Hz | 10 µF | base at AC ground |

**Small-signal result.** At I_E ≈ 1.92 mA (r_e ≈ 13.5 Ω): r_in ≈ 13.5 Ω ∥ 1.2 kΩ ≈ 13 Ω;
A_v ≈ +1.8 kΩ / 13.5 Ω ≈ **+130** unloaded, or ≈ +(1.8 kΩ ∥ 2 kΩ) / 13.5 Ω ≈ **+70** with a 2 kΩ load.

## 4. Practical limits of the 2N3904

+ **As a follower driving a load:** h_FE falls at high current (datasheet minimum 30 at 100 mA), and dissipation is V_CE × I_C,
  e.g. 4.5 V × 100 mA = 450 mW, close to the 625 mW rating at 25 °C. Keep the load current below about 50–100 mA;
  beyond that use a PN2222A or BC337, a Darlington, or a push-pull output ([section 6.2](transistor_amplifier_configs.md#62-cc-buffer-in-front-of-a-low-impedance-load) of the configurations note).
+ **In CB and cascode stages:** f_T ≥ 300 MHz makes it usable for HF and low-VHF experiments; the collector may swing up to the V_CEO = 40 V / V_CBO = 60 V limits.
+ **No voltage gain from a follower:** if A_v > 1 is needed, use CE.

## Related notes

+ [transistor_amplifier_configs.md](transistor_amplifier_configs.md): CE/CC/CB and CS/CD/CG theory, gain formulas, bypass capacitor sizing
+ [amplifier_2N7000.md](amplifier_2N7000.md): the same kind of worked design for the MOSFET stages
+ [transistor_BJT_MOSFET.md](transistor_BJT_MOSFET.md): BJT vs. MOSFET, switching a load from a GPIO
+ [PN_junction_BJT.md](PN_junction_BJT.md): PN junction, NPN vs. PNP, BJT operating regions

## Reference

+ [onsemi: 2N3903, 2N3904 datasheet](https://www.onsemi.com/pdf/datasheet/2n3903-d.pdf)
+ [All About Circuits: The Common-Base Amplifier](https://www.allaboutcircuits.com/textbook/semiconductors/chpt-4/common-base-amplifier/)
