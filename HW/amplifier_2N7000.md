# 2N7000 amplifier stages: CS / CD / CG worked design on 12 V

How the three configurations work, and where the formulas come from: [transistor_amplifier_configs.md](transistor_amplifier_configs.md).
The BJT counterpart of this note: [amplifier_2N3904.md](amplifier_2N3904.md).

The 2N7000 is a small N-channel enhancement MOSFET in TO-92: V_DSS = 60 V, V_GSS = ±20 V continuous, I_D = 200 mA continuous.
It is made for switching, but it is cheap and easy to breadboard, so it is handy for trying the three MOSFET stages.
The gate is ESD-sensitive.

## 1. Device values at about 2 mA

| Parameter | Datasheet (onsemi) | Consequence at a few mA |
| --- | --- | --- |
| **V_GS(th)** at I_D = 1 mA | 0.8 V min, 2.1 V typ, 3.0 V max | the bias must tolerate a 2.2 V spread |
| **g_fs** at I_D = 200 mA | 100 mS min, 320 mS typ | g_m ∝ √I_D gives about 10 mS (min) to 32 mS (typ) at 2 mA |
| **C_iss / C_rss** at V_DS = 25 V | 20 pF / 4 pF typ | C_rss = C_gd is multiplied by the Miller effect in a CS stage; it is larger at lower V_DS |

+ The examples use **g_m = 15 mS** for CS and CG (about 2 mA) and **12 mS** for CD (about 1.3 mA), cautious values inside that range.
  Don't rely on an exact gain without feedback.
+ V_GS at 1–3 mA is close to V_GS(th), because the threshold is itself specified at 1 mA. This gives a simple bias estimate:

$$I_D \approx \frac{V_G - V_{GS(th)}}{R_S}$$

+ The source is tied to the body inside the package, so there is no body effect (g_mb = 0). The same connection forms the body diode from source to drain.

## 2. Bias: allow for the threshold spread

The gate draws no DC current, so the divider sets V_G = V_DD · R_2 / (R_1 + R_2) directly.
R_S then has to absorb the V_GS(th) spread, which needs V_G well above 3 V and a large enough R_S.
With R_1 = 470 kΩ and R_D = 2.2 kΩ (no R_D in the CD stage):

| Stage | R_2, V_G | R_S | V_GS(th) = 0.8 V | V_GS(th) = 2.1 V | V_GS(th) = 3.0 V |
| --- | --- | --- | --- | --- | --- |
| CS, low V_G (avoid) | 150 kΩ, 2.90 V | 470 Ω | ≈ 4.5 mA, edge of triode | 1.7 mA, V_D = 8.2 V | **off** |
| **CS** | 330 kΩ, 4.95 V | 1.5 kΩ | 2.8 mA, V_D = 5.9 V | 1.9 mA, V_D = 7.8 V | 1.3 mA, V_D = 9.1 V |
| **CD** | 330 kΩ, 4.95 V | 2.2 kΩ | 1.9 mA, V_S = 4.2 V | 1.3 mA, V_S = 2.9 V | 0.9 mA, V_S = 2.0 V |
| **CG** | 220 kΩ, 3.83 V | 1 kΩ | 3.0 mA, V_D = 5.3 V | 1.7 mA, V_D = 8.2 V | 0.8 mA, V_D = 10.2 V |

The low-V_G design works with one transistor and fails with the next, unless R_2 is trimmed for each part.
The CG values are usable across the spread, but 330 kΩ with R_S = 1.5 kΩ is the more stable choice there too.

## 3. Circuits

CS and CG share the same DC circuit; they differ in where the signal enters and which terminal is bypassed.

```text
            Common source                Common drain                Common gate

 +12 V ---+----------+          +12 V ---+----------+       +12 V ---+----------+
          |          |                   |          |                |          |
         R_1        R_D                 R_1         |               R_1        R_D
          |          |                   |          |                |          |
          |          +--C_out-- out      |          |                |          +--C_out-- out
          |          D                   |          D                |          D
 in-C_in--+--------G Q1         in-C_in--+--------G Q1               +---+----G Q1
          |          S                   |          S                |   |      S
          |          |                   |          +--C_out-- out   |   |      +--C_in-- in
          |          +---+               |          |                |   |      |
         R_2        R_S C_S             R_2        R_S              R_2 C_G    R_S
          |          |   |               |          |                |   |      |
 GND -----+----------+---+      GND -----+----------+       GND -----+---+------+
```

## 4. The three stages side by side

R_D = 2.2 kΩ; R_S = 1.5 kΩ (CS), 2.2 kΩ (CD), 1 kΩ (CG); bias dividers from section 2; r_o ignored.

| Quantity | CS (R_S bypassed) | CD (source follower) | CG |
| --- | --- | --- | --- |
| **Voltage gain, no load** | −g_m R_D ≈ **−33** | g_m R_S / (1 + g_m R_S) ≈ **0.964** | +g_m R_D ≈ **+33** |
| **Voltage gain, R_L = 10 kΩ** | ≈ −27 | ≈ 0.956 | ≈ +27 |
| **Input resistance, stage** | R_1 ∥ R_2 ≈ 194 kΩ | R_1 ∥ R_2 ≈ 194 kΩ | R_S ∥ 1/g_m ≈ 63 Ω |
| **Output resistance** | ≈ R_D = 2.2 kΩ | R_S ∥ 1/g_m ≈ 80 Ω | ≈ R_D = 2.2 kΩ |
| **Phase** | 180° | 0° | 0° |

+ **CS with R_S unbypassed:** the gain falls to −33 / (1 + 15 mS · 1.5 kΩ) ≈ −1.4. Leaving only 100 Ω of R_S unbypassed gives −33 / 2.5 ≈ −13,
  with better linearity and less dependence on g_m ([section 4.4](transistor_amplifier_configs.md#44-unbypassed-partly-bypassed-and-fully-bypassed-r_e) of the configurations note). The input resistance stays R_1 ∥ R_2 at low frequency.
+ **High-impedance sources:** the divider, not the gate, sets the input resistance. For a source above about 20 kΩ use megohm resistors,
  or feed the gate from the divider through a separate 1–10 MΩ resistor.
+ **CG source loading:** the gain from a 50 Ω generator is 33 · 63 / 113 ≈ +18. From a 1 kΩ source only about 6 % of the signal reaches the source terminal.
+ **CD load current:** a low R_out does not mean a large output swing. On negative half-cycles the stage sinks at most its bias current,
  so with I_D = 1.3 mA the output clips at about 2.3 V peak into 10 kΩ and only about 0.12 V peak into 100 Ω. Raise the bias current for heavier loads.

## 5. Capacitors

A capacitor's corner frequency depends on the resistance it actually sees, which is low at the source terminal:

| Capacitor | Resistance seen | Value and corner frequency |
| --- | --- | --- |
| C_in (CS, CD) | R_sig + R_1 ∥ R_2 ≈ 194 kΩ | 100 nF → 8 Hz |
| C_out (all) | R_out + R_L ≈ 10–12 kΩ (R_L = 10 kΩ) | 1 µF → 13–16 Hz |
| C_S (CS) | R_S ∥ 1/g_m ≈ 64 Ω, **not** R_S | 47 µF → 53 Hz; 150 µF → 17 Hz |
| C_in (CG) | R_sig + R_S ∥ 1/g_m ≈ 113 Ω (R_sig = 50 Ω) | 1 µF → **1.4 kHz**; 15 µF → 94 Hz; 47 µF → 30 Hz |
| C_G (CG) | R_1 ∥ R_2 ≈ 150 kΩ | 100 nF → 11 Hz; 10 µF → 0.1 Hz |

+ A higher g_m raises the C_S corner: with g_m = 32 mS, 150 µF gives about 35 Hz.
+ C_G = 10 µF charges through 150 kΩ, so the CG bias takes several seconds to settle after power-on. For RF, add a small ceramic capacitor in parallel, close to the gate.

**High-frequency limit.** With C_gs ≈ 16 pF and C_gd ≈ 4 pF, the CS input capacitance is about 16 + 4 · (1 + 33) ≈ **150 pF**.
From a 100 kΩ source (in parallel with the 194 kΩ divider: 66 kΩ) the bandwidth is only about **16 kHz**.
The CD stage has no Miller multiplication: about 4 + 16 · (1 − 0.96) ≈ 5 pF, or roughly 500 kHz from the same source (wiring capacitance lowers this).
For a high-impedance source with wide bandwidth, put a follower first or use a cascode.

## 6. Breadboard checks

+ **Pinout:** usually 1 = source, 2 = gate, 3 = drain (flat face toward you, leads down), but check the datasheet of your part.
+ **DC first:** with no signal, measure V_S and compute I_D = V_S / R_S, then compare V_D with section 2. For linear operation V_DS must stay well above V_GS − V_GS(th).
  If V_D sits at 12 V the transistor is off; if V_D ≈ V_S it is in triode.
+ **Input level:** keep the bypassed CS and the CG input below about 30 mV peak-to-peak (≈ 1 V peak-to-peak at the output). Distortion grows with v_gs / V_OV, and V_OV is only 0.1–0.3 V here.
+ **Oscillation:** a follower driving a cable or capacitive load can ring. Put 100–220 Ω directly at the gate pin.
+ **As a switch:** R_DS(on) is specified at V_GS = 4.5 V and 10 V, and V_GS(th) can be 3.0 V, so a 3.3 V GPIO may not turn it on properly.
  Use a logic-level part instead ([transistor_BJT_MOSFET.md](transistor_BJT_MOSFET.md#3-low-side-switch-for-a-gpio-12-v-load-33-v--5-v-pwm)).

## Related notes

+ [transistor_amplifier_configs.md](transistor_amplifier_configs.md): CE/CC/CB and CS/CD/CG theory, gain formulas, Miller effect
+ [transistor_high_frequency.md](transistor_high_frequency.md): Miller effect derivation, estimating the upper cutoff frequency
+ [amplifier_2N3904.md](amplifier_2N3904.md): the same kind of worked design for the BJT stages
+ [MOSFET_basics.md](MOSFET_basics.md): MOSFET operating regions, threshold voltage, R_DS(on)
+ [transistor_BJT_MOSFET.md](transistor_BJT_MOSFET.md): BJT vs. MOSFET, switching a load from a GPIO

## Reference

+ [onsemi: 2N7000, 2N7002, NDS7002A datasheet](https://www.onsemi.com/pub/Collateral/NDS7002A-D.PDF)
