# Transistors at high frequency: BJT vs. MOSFET, Miller effect, switching speed, parasitics

At low frequency a transistor stage is described by its DC bias and small-signal parameters (g_m, r_π, r_o; see [transistor_amplifier_configs.md](transistor_amplifier_configs.md#3-small-signal-parameters)).
As the signal frequency rises, two things take over in both BJTs and MOSFETs: **internal capacitances**, whose reactance falls with frequency, and the **finite time carriers need to cross the device**.
They change voltage and current gain, phase shift, input and output impedance, the drive current needed, and stability.

This note covers the small-signal side (f_T, the Miller effect, estimating the upper cutoff frequency) and the large-signal side (BJT storage time vs. MOSFET gate charge in fast switching, and the package and layout inductance that causes ringing and overshoot).
All small-signal formulas assume the BJT in the forward-active region and the MOSFET in saturation.

## 1. Why behavior changes with frequency

1. **Capacitive reactance falls.** Every internal capacitance passes more AC current as frequency rises, because X_C = 1 / (2πfC). Paths that block low-frequency signals (depletion layers, gate oxide overlap, drain-body junctions) start shunting signal current to ground or coupling the output back to the input.
2. **Charge must be moved.** Changing a junction or gate voltage means moving charge, ΔQ = C·ΔV. A higher frequency leaves less time per cycle, so swinging the same voltage needs more current, and building up or clearing stored charge takes a larger fraction of each cycle.
3. **Carriers take time to cross the device.** Drift and diffusion across a BJT base or a MOSFET channel take a transit time τ_t. When the signal period approaches τ_t, the output current lags the input and the device stops amplifying.
4. **Feedback through a bridging capacitance.** A capacitance between input and output (C_μ in a BJT, C_gd in a MOSFET) feeds the output swing back to the input. In an inverting stage it multiplies the effective input capacitance (**Miller effect**, section 3).
5. **Package and board parasitics.** Lead and bond-wire inductance, trace capacitance, and series resistances form RC and RLC networks with the device capacitances, which add poles, resonant peaks and impedance mismatch (section 5).

What this does to a stage:

| Effect | What happens |
| --- | --- |
| **Gain roll-off** | Above each pole, capacitances divert signal current and gain falls at −20 dB/decade per pole |
| **Phase shift, stability** | Each pole adds up to 90° of phase lag. In a feedback loop enough lag turns negative feedback into positive feedback and the circuit oscillates |
| **Input / output impedance** | Input impedance falls with frequency, so the previous stage must supply more current; output loading changes too |
| **Drive current, switching loss** | Charging and discharging the capacitances every cycle costs current and power, which grows with frequency |
| **Transit-time limit** | Near f_T (section 2.1) the device has no current gain left, regardless of the circuit around it |

## 2. High-frequency models: BJT vs. MOSFET

Both devices get the same treatment: add capacitances to the low-frequency small-signal model.

```text
MOSFET (CS view)                         BJT hybrid-π (CE view)

 G ──┬────── C_gd ──────┬── D           B ── r_x ──┬────── C_μ ──────┬── C
     │                  │                          │                 │
   C_gs     g_m·v_gs ↓  r_o  C_db                r_π ∥ C_π   g_m·v_π ↓   r_o  C_cs
     │                  │                          │                 │
 S ──┴──────────────────┴── S           E ─────────┴─────────────────┴── E
```

C_db (drain-body) and C_cs (collector-substrate) appear from the output to AC ground. r_x is the base spreading resistance, often ignored in hand analysis.

| Aspect | BJT | MOSFET |
| --- | --- | --- |
| **Capacitances** | Depletion capacitances C_je, C_jc (= C_μ), plus **diffusion capacitance** from minority carriers stored in the forward-biased base-emitter junction; C_π = C_je + diffusion part | C_gs (mostly the channel: ≈ ⅔·W·L·C_ox in saturation), C_gd (gate-drain overlap and fringe), C_db (drain-body junction) |
| **Dependence on bias** | Diffusion capacitance ∝ I_C, and so is g_m = I_C / V_T | Capacitances depend mainly on geometry and operating region; g_m ∝ √I_D (square law), ∝ I_D in weak inversion, nearly constant in velocity saturation |
| **Input current** | Base current flows even at DC. With frequency the input impedance falls further and β rolls off | Essentially no DC gate current, but an AC charging current i_g = C_in · dv_gs/dt that grows with frequency |
| **Speed limit** | Minority-carrier transit across the base (base width), reflected in f_T | Carrier transit along the channel (length L, mobility), gate RC charging, and C_gd feedback, reflected in f_T and f_max |

### 2.1 Transit frequency f_T

f_T is the frequency at which the short-circuit current gain (i_out / i_in with the output shorted to AC ground) falls to 1.

$$f_T^{BJT} = \frac{g_m}{2\pi\,(C_\pi + C_\mu)} \qquad\qquad f_T^{MOS} \approx \frac{g_m}{2\pi\,(C_{gs} + C_{gd})}$$

+ **BJT:** the current gain falls as β(f) ≈ β_0 / (1 + j·f/f_β), with f_β = f_T / β_0. A 2N3904 with f_T = 300 MHz and β_0 = 100 already loses 3 dB of β at 3 MHz.
  f_T rises with I_C at low current (g_m ∝ I_C while the depletion capacitances stay fixed), levels off once the diffusion capacitance (also ∝ I_C) dominates, and falls at high current (Kirk effect), so datasheets give it at a stated I_C and V_CE.
+ **MOSFET:** in the square-law model f_T ∝ μ·V_OV / L², so short channels and high overdrive make fast devices. Deep-submicron CMOS reaches f_T of hundreds of GHz.
+ **f_max** is the frequency at which the power gain falls to 1. It also depends on the gate (base) resistance and C_gd (C_μ), and is the more useful figure for RF power gain.

f_T is a device limit. A real stage reaches far less, because source resistance and the Miller effect set a much lower pole (section 3).

## 3. Miller effect in CE / CS stages

In a common-emitter or common-source stage the bridging capacitance (C_μ or C_gd) sits between input and output, and the stage gain A_v is **negative**.
When the input rises, the output falls, so the voltage across the bridging capacitance changes (1 − A_v) times faster than the input alone.
The input has to supply that extra current, so the capacitance looks (1 − A_v) times larger from the input.

### 3.1 Derivation (common source)

Take A_v = v_ds / v_gs = −g_m·R_eq, with R_eq = r_o ∥ R_D ∥ R_L.

1. When v_gs rises by Δv_gs, the drain moves by Δv_ds = A_v·Δv_gs (downward, since A_v < 0). The voltage across C_gd changes by
   $$\Delta v_{gd} = \Delta v_{gs} - \Delta v_{ds} = (1 - A_v)\,\Delta v_{gs}$$
2. The current into C_gd from the gate side is
   $$i_{gd} = j\omega C_{gd}\,(v_{gs} - v_{ds}) = j\omega C_{gd}\,(1 - A_v)\,v_{gs}$$
3. Miller's theorem replaces the bridging capacitance C_M (C_gd or C_μ) by two capacitances to ground:
   $$C_{M,in} = C_M\,(1 - A_v) \qquad\qquad C_{M,out} = C_M\left(1 - \frac{1}{A_v}\right) \approx C_M \quad (|A_v| \gg 1)$$

The same math applies to C_μ in a CE stage. Since |A_v| is often 10 to 100 or more, C_M,in is usually the largest capacitance at the input.

### 3.2 Estimating the upper cutoff frequency f_H

**Miller approximation (quick).** Treat the input and output nodes as two separate RC poles.

| | Common source (MOSFET) | Common emitter (BJT) |
| --- | --- | --- |
| Input capacitance C_in | C_gs + C_gd·(1 + g_m R_eq) | C_π + C_μ·(1 + g_m R_eq) |
| Resistance at the input R_in | R_sig ∥ R_G | R_sig ∥ R_B ∥ r_π (r_x ignored) |
| Output capacitance C_out | C_db + C_gd·(1 − 1/A_v) | C_cs + C_μ·(1 − 1/A_v) |
| Resistance at the output R_out | r_o ∥ R_D ∥ R_L | r_o ∥ R_C ∥ R_L |

$$f_{p,in} = \frac{1}{2\pi R_{in} C_{in}} \qquad f_{p,out} = \frac{1}{2\pi R_{out} C_{out}} \qquad f_H \approx \frac{1}{\sqrt{1/f_{p,in}^2 + 1/f_{p,out}^2}}$$

If f_p,in is far below f_p,out (a factor of 4 or more), f_H ≈ f_p,in. The root-sum-square form is a rough combination when the two are close.

**Limitation.** The Miller approximation uses the midband gain and ignores that C_gd also loads the output node, so it **overestimates** f_H when the output time constant is not negligible.

**Open-circuit time constants (OCTC), more reliable.** Sum the RC time constants of each capacitance, each with the resistance it sees while the other capacitances are open:

$$\frac{1}{2\pi f_H} \approx \sum \tau = R_{in} C_{gs} + C_{gd}\left[R_{in}(1 + g_m R_{eq}) + R_{eq}\right] + R_{eq} C_{db}$$

(for a CE stage, replace C_gs, C_gd, C_db by C_π, C_μ, C_cs). For a single-stage amplifier this sum equals the s¹ coefficient of the exact transfer-function denominator, so it is a good, slightly conservative estimate.

### 3.3 Worked example (common source)

+ R_sig = 1 kΩ with a large R_G, so R_in ≈ 1 kΩ
+ R_eq = 5 kΩ, g_m = 4 mS
+ C_gs = 2 pF, C_gd = 0.5 pF, C_db = 0.5 pF

**Midband gain:** A_v = −g_m R_eq = −(4 mS)(5 kΩ) = **−20**.

**Miller approximation:**

+ C_M,in = 0.5 pF · (1 + 20) = 10.5 pF, so C_in = 2 + 10.5 = **12.5 pF** and f_p,in = 1 / (2π · 1 kΩ · 12.5 pF) ≈ **12.7 MHz**.
+ C_out = 0.5 pF + 0.5 pF · (1 + 1/20) ≈ 1.03 pF, so f_p,out = 1 / (2π · 5 kΩ · 1.03 pF) ≈ **31 MHz**.
+ The ratio is only about 2.5, so the poles interact: the root-sum-square gives ≈ **11.8 MHz**.

**OCTC:** τ = 1 kΩ·2 pF + 0.5 pF·(1 kΩ·21 + 5 kΩ) + 5 kΩ·0.5 pF = 2 + 13 + 2.5 = 17.5 ns, so f_H ≈ 1 / (2π · 17.5 ns) ≈ **9.1 MHz**.

**Exact (two-pole) result:** the poles are at about 9.5 MHz and 240 MHz (plus a right-half-plane zero at g_m / (2π C_gd) ≈ 1.3 GHz), so f_H ≈ **9.4 MHz**.
The Miller approximation is about 30 % optimistic here because the output time constant R_eq·(C_gd + C_db) = 5 ns is not small compared with the input one. OCTC is within 4 %.

Doubling R_sig or |A_v| roughly halves f_H, since the C_gd·R_in·(1 + g_m R_eq) term dominates.
A high-impedance source example: [amplifier_2N7000.md](amplifier_2N7000.md) (150 pF Miller input capacitance, 16 kHz bandwidth from a 100 kΩ source).

### 3.4 Avoiding the Miller effect

+ **Cascode** (CB on top of CE, CG on top of CS): the lower device sees a gain of only about −1 at its output, so its C_μ / C_gd is multiplied by about 2.
+ **CB / CG stage:** the grounded base (gate) separates input from output, so no capacitance bridges an inverting gain.
+ **CC / CD follower first:** a follower has gain just below +1, so (1 − A_v) is small, and it drives the gain stage from a low impedance.
+ **Neutralization** (RF): a feedback capacitor cancels C_gd / C_μ, usually in narrowband or differential stages.
+ Lower the source resistance driving the stage, or accept less gain per stage.

The configurations themselves are in [transistor_amplifier_configs.md](transistor_amplifier_configs.md#2-how-each-configuration-works-and-where-it-is-used).

## 4. Switching speed: BJT storage time vs. MOSFET gate charge

In switching circuits (DC-DC converters, motor and LED drivers, gate drivers) the limit is set by large-signal charge: **stored minority carriers** in a saturated BJT, and **gate charge** in a MOSFET.

### 4.1 BJT storage time t_s

An NPN saturates when the base current exceeds what the circuit-limited collector current needs, I_B(on) > I_C(sat) / β_F (forced β < β_F; [BJT_basics.md](BJT_basics.md#43-base-resistor-forced-β) uses forced β ≈ 10–20).

1. **Both junctions forward-biased.** The base-collector junction is forward-biased too, so the collector also injects electrons into the base.
2. **Excess charge builds up.** V_CE(sat) is clamped low and I_C is set by the load, so the extra base current only adds excess minority charge in the base.
3. **Why I_C waits.** When the base drive is reversed, the excess charge must first be pulled out by the reverse base current and lost by recombination. I_C stays at its saturated value during this **storage time t_s**, and only falls (fall time t_f) once the charge has dropped to the edge of the active region.
4. **What sets t_s.** More overdrive (I_B(on) well above I_C(sat) / β_F) and longer minority-carrier lifetime store more charge and lengthen t_s. A stronger reverse base current |I_B(off)| removes it faster.
   An **anti-saturation (Baker) clamp** keeps the transistor out of deep saturation. The simplest form is a Schottky diode from base (anode) to collector (cathode), as in Schottky TTL; it cuts t_s sharply.

The whole switching cycle of a saturated NPN switch, with the intervals that datasheets specify (the 2N3904 datasheet lists t_d, t_r, t_s and t_f):

| Interval | What happens |
| --- | --- |
| **Delay t_d** | The base current charges C_je (and C_μ) until V_BE reaches about 0.6–0.7 V. I_C has not started yet |
| **Rise t_r** | The base-emitter junction injects carriers, I_C rises in the active region and V_CE falls. The falling collector pulls current through C_μ out of the base drive (Miller feedback), which slows the V_BE rise, like the MOSFET plateau |
| **Saturated on-state** | V_CE has reached V_CE(sat) ≈ 0.1–0.3 V, the base-collector junction is forward-biased, and the extra base current builds the excess charge described above |
| **Storage t_s** | The base drive is removed or reversed; I_C and V_CE stay almost unchanged until the excess charge is gone |
| **Fall t_f** | Back in the active region, I_C falls to zero and V_CE rises toward the supply (C_μ again loads the base drive) |

### 4.2 MOSFET gate charge Q_g

A MOSFET is a majority-carrier device and has no minority-carrier storage. Its switching speed is set by how fast the driver moves the **gate charge**.
The gate-charge curve (V_GS vs. Q_g, in every power MOSFET datasheet) for turn-on into a clamped inductive load (hard switching, the usual datasheet test) has four parts:

| Interval | What happens |
| --- | --- |
| **0 → Q_g(th)** | The gate current charges C_gs and C_gd until V_GS reaches V_GS(th). I_D ≈ 0 |
| **Q_g(th) → Q_gs** | V_GS rises from V_GS(th) to the plateau voltage; I_D ramps up to the load current while V_DS stays near the supply voltage |
| **Q_gs → Q_gs + Q_gd (Miller plateau)** | I_D carries the full load current, V_GS stays flat, and the gate current flows almost entirely into C_gd while V_DS falls from the supply voltage to near zero |
| **Q_gs + Q_gd → Q_g** | V_DS has finished; V_GS rises to the full drive voltage (for example 10 V or 12 V) and R_DS(on) falls to its specified value |

Turn-off runs the same curve backwards: V_GS falls to the plateau, V_DS rises from near zero to the supply while C_gd charges, then I_D falls once the freewheeling diode takes over the load current, and finally V_GS falls below V_GS(th) to zero.

With a **resistive load** the intervals are not separate: V_DS falls as soon as I_D starts rising (V_DS = V_DD − I_D·R_load), so V_GS rises through a sloped, less distinct plateau.

Datasheets give the capacitances as measured at the terminals, at a stated V_DS: input C_iss = C_gs + C_gd, output C_oss = C_ds + C_gd, and reverse transfer C_rss = C_gd.
All three fall strongly as V_DS rises, because C_gd and C_ds are depletion capacitances (C_ds is mostly the drain-body junction that also forms the body diode). C_oss stores energy that is lost at every hard turn-on and sets the ringing frequency with the loop inductance (section 5).

Useful estimates with a gate driver current I_G (≈ (V_drive − V_plateau) / R_G during the plateau):

+ V_DS transition time: t ≈ Q_gd / I_G. Most of the switching loss happens during the current rise and the plateau.
+ Gate drive power: P_G = Q_g · V_drive · f_sw (energy Q_g · V_drive per cycle, dissipated in the driver and gate resistance).

### 4.3 Comparison

| Aspect | BJT storage time t_s | MOSFET gate charge Q_g |
| --- | --- | --- |
| **Physical bottleneck** | Removing excess minority carriers stored in a saturated base | Charging and discharging C_gs and C_gd through the driver and gate resistance |
| **Waveform signature** | I_C stays flat for t_s after the base drive reverses, then falls during t_f | V_GS rises to V_GS(th), flattens on the Miller plateau while V_DS slews, then rises to full drive |
| **Speed knobs** | Overdrive (forced β), carrier lifetime, reverse base current, Baker clamp | Driver current, Q_g and Q_gd of the part, external gate resistor R_G |
| **Effect on switching loss** | Delays turn-off and lengthens the current-voltage overlap when driven hard into saturation | Sets the transition time t_sw and the gate drive energy Q_g · V_drive per cycle |

A MOSFET channel stores no minority charge, but its **body diode** does: in a half bridge, when the body diode of one device has been conducting, the other device's turn-on must first remove the diode's reverse-recovery charge Q_rr, which adds current spike and loss.

## 5. Parasitic inductance and fast switching

The capacitances above live mostly inside the silicon. **Inductance** comes mostly from the bond wires, lead frame and pins of the package and from the current loops on the PCB.
It opposes changes of current, v = L·di/dt, and di/dt in a power stage is large: 20 A switched in 20 ns is 1 A/ns, so every nanohenry drops 1 V.

### 5.1 Where the inductance sits

| Inductance | Where | Effect |
| --- | --- | --- |
| **Common source / common emitter L_s, L_e** | Source (emitter) lead and trace shared by the drive loop and the power loop | During a current transition L_s·di_D/dt opposes the drive voltage: at 1 A/ns, 2 nH takes 2 V away from V_GS, which slows switching and can cause oscillation |
| **Gate / base L_g, L_b** | Driver output, trace and gate (base) lead | Forms a series LC with C_iss (C_π); fast edges make it ring. R_G damps it |
| **Drain / collector and power-loop L_d, L_loop** | Drain (collector) lead, traces, decoupling capacitor and the other switch in the loop | At turn-off the falling current induces V_spike = L_loop·di/dt on top of the supply, which can exceed V_DSS (V_CEO). 10 nH at 1 A/ns adds 10 V |

The loop inductance and the device output capacitance form a resonant circuit, so the overshoot rings at f = 1 / (2π√(L_loop·C_oss)); 10 nH with 500 pF rings at about 71 MHz (resonance is covered in [reactance_filters_resonance.md](reactance_filters_resonance.md)). This ringing is a common source of EMI.

### 5.2 dv/dt coupling and false turn-on

When the drain of a switched-off MOSFET is slewed quickly, for example the low-side device in a half bridge while the high-side device turns on, C_gd injects a current i = C_gd·dv_DS/dt into the gate node.
That current flows through the gate resistance back to the driver and raises V_GS by about R_G(total)·C_gd·dv/dt (at most C_gd / (C_gd + C_gs) of the drain swing).
With C_gd = 50 pF and 10 V/ns the current is 0.5 A; through 5 Ω that is 2.5 V, above the threshold of many power MOSFETs (V_GS(th) also falls as the die heats up).
The device turns on briefly while the other one conducts (shoot-through). The same coupling through C_μ affects BJTs.

### 5.3 Effects and mitigations

| Effect | Mechanism | Mitigation |
| --- | --- | --- |
| **Slow edges, switching loss** | Charging and discharging C_gs, C_gd (C_π, C_μ) takes time and current | A gate (base) driver with enough peak current; choose R_G (R_B) to trade speed against ringing and EMI |
| **Overshoot and ringing** | Fast di/dt through the loop inductance, resonating with C_oss | Minimize the power-loop area; place the decoupling capacitor close; use an RC snubber or RCD clamp; slow di/dt with R_G |
| **False turn-on** | High dv/dt across the drain (collector) couples through C_gd (C_μ) | Low gate impedance in the off state (separate turn-off path), an active Miller clamp, or a negative turn-off voltage |
| **Drive degradation** | Common L_s (L_e) induces a voltage that opposes the drive during current transitions | A **Kelvin source** pin (or Kelvin emitter on IGBT and power modules) so the drive returns separately from the power current |

## 6. Choosing a device for high-frequency work

| Dimension | BJT (incl. SiGe HBT) | MOSFET |
| --- | --- | --- |
| **Control** | Current-controlled: continuous base current | Voltage-controlled: gate charge only when switching |
| **g_m per bias current** | g_m = I_C / V_T ≈ 40 mS/mA, independent of device size | Lower at any bias: at most ≈ 1 / (n·V_T) in weak inversion, 2 / V_OV in strong inversion; depends on W/L |
| **Turn-off in switching** | Limited by storage time when saturated | Fast; set by Q_g and the driver |
| **Conduction loss** | ≈ V_CE(sat) · I_C + base drive power | I_D² · R_DS(on); lower at low voltage and moderate to high current ([crossover](transistor_BJT_MOSFET.md#22-on-state-loss-r_dson-vs-v_cesat)) |
| **Typical role** | Low-noise RF front ends (LNAs), high-gain analog stages, SiGe RF ICs | Power switching, high-speed digital, integrated RF/CMOS, RF power (LDMOS; GaN HEMTs are a related FET technology) |

**Linear RF amplifiers** (LNAs, mixers, gain blocks) balance g_m, noise figure, linearity and impedance matching:

+ **Gain per current:** a BJT gives high g_m at modest current. Scaled CMOS makes up for lower g_m with very high f_T.
+ **Noise and linearity:** BJTs and SiGe HBTs have much lower 1/f (flicker) noise, which matters for oscillators and low-frequency outputs of mixers. MOSFETs need care with channel thermal noise and with the curvature of their I–V characteristic.
+ **Input matching:** a BJT has a finite input resistance r_π plus Miller-multiplied C_μ. A MOSFET draws no DC gate current but still has Miller feedback through C_gd. Both use cascodes or neutralization at high frequency and conjugate matching networks.

**Fast switching** (DC-DC converters, gate-driven power stages, drivers): MOSFETs dominate because they have no storage time, need no steady drive current, and have very low R_DS(on) at low voltage. Discrete BJTs remain for cheap, low-frequency, small-load switching.

## Related notes

+ [transistor_amplifier_configs.md](transistor_amplifier_configs.md): CE/CC/CB and CS/CD/CG stages, small-signal parameters, midband gain
+ [transistor_BJT_MOSFET.md](transistor_BJT_MOSFET.md): BJT vs. MOSFET as switches, R_DS(on) vs. V_CE(sat), GPIO load switching
+ [amplifier_2N7000.md](amplifier_2N7000.md): worked MOSFET stages, including the Miller-limited bandwidth of a CS stage
+ [amplifier_2N3904.md](amplifier_2N3904.md): worked BJT stages, CB and cascode with a 300 MHz f_T part
+ [BJT_basics.md](BJT_basics.md): BJT operating regions, saturation
+ [MOSFET_basics.md](MOSFET_basics.md): MOSFET operating regions, R_DS(on), threshold voltage
+ [reactance_filters_resonance.md](reactance_filters_resonance.md): reactance, RC poles, LC resonance

## Reference

+ A. S. Sedra, K. C. Smith: *Microelectronic Circuits* (frequency response of single-stage amplifiers, Miller effect, open-circuit time constants)
+ B. Razavi: *Design of Analog CMOS Integrated Circuits* (frequency response, cascode, MOSFET high-frequency model)
+ [TI: Fundamentals of MOSFET and IGBT Gate Driver Circuits (SLUA618)](https://www.ti.com/lit/pdf/slua618) (gate charge, gate drive, dv/dt-induced turn-on, layout)
