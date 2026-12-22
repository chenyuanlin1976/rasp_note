# Transistor amplifier configurations: CE / CC / CB and CS / CD / CG

A transistor has three signal terminals: base, collector, emitter for a **BJT**; gate, drain, source for a **MOSFET** (plus the body/substrate).
An amplifier stage needs an input, an output, and a terminal held at AC ground (the "common" terminal), so there are three basic configurations for each device.
The MOSFET stages are the counterparts of the BJT stages:

+ **Common emitter (CE)** ↔ **common source (CS)**: the gain stage
+ **Common collector (CC, emitter follower)** ↔ **common drain (CD, source follower)**: the buffer
+ **Common base (CB)** ↔ **common gate (CG)**: the current buffer / high-frequency stage

Using a transistor as a switch (GPIO-driven loads, PWM) is covered in [transistor_BJT_MOSFET.md](transistor_BJT_MOSFET.md).
Section 8 works through all three BJT stages with a 2N3904 at 2 mA, including a complete DC bias design.
All formulas here are small-signal (linear) approximations around a DC bias point:
the BJT in the forward-active region, the MOSFET in saturation, using the square-law model.

## 1. Side-by-side comparison

| Feature | CE / CS | CC / CD (follower) | CB / CG |
| --- | --- | --- | --- |
| **Input terminal** | Base / gate | Base / gate | Emitter / source |
| **Output terminal** | Collector / drain | Emitter / source | Collector / drain |
| **Common (AC ground)** | Emitter / source | Collector / drain | Base / gate |
| **Voltage gain** | High, inverting | Slightly below 1, non-inverting | High, non-inverting |
| **Current gain** | High (β for a BJT; very high at low frequency for a MOSFET) | High (β + 1 for a BJT; very high at low frequency for a MOSFET) | Slightly below 1 (α for a BJT) |
| **Power gain** | Highest | Moderate (from current gain) | Moderate (from voltage gain) |
| **Input impedance** | BJT: medium (r_π, or r_π + (β + 1) R_E with degeneration); MOSFET: very high (capacitive) | BJT: high (r_π + (β + 1)(R_E ∥ R_L)); MOSFET: very high | Low (≈ 1/g_m ≈ r_e, tens of Ω) |
| **Output impedance** | Medium–high (≈ R_C or R_D in parallel with r_o) | Low (≈ 1/g_m; BJT: r_e + R_sig / (β + 1), section 6.2) | High (≈ R_C or R_D) |
| **Phase shift** | 180° | 0° | 0° |

**Rule of thumb**

+ Need voltage (and current) gain in an ordinary stage: **CE / CS**.
+ Need to buffer a signal or drive a low-impedance load: **CC / CD**.
+ Need high-frequency operation or a low-impedance (current) input: **CB / CG**.

### 1.1 Operating region

As linear amplifiers, all three BJT configurations bias the transistor in the **forward-active region** (base–emitter forward-biased, base–collector reverse-biased),
and the CS, CD, and CG MOSFET stages in **saturation** (n-channel: V_GS > V_TH and V_DS ≥ V_GS − V_TH), the MOSFET counterpart of the active region.
The configuration name only says which terminal is common; it does not fix the region.
A stage leaves its amplifying region in these cases:

+ **Switching:** a CE (or CS) stage driven hard is a switch rather than an amplifier.
  Off is cutoff for both devices; on is saturation for a BJT but the triode region for a MOSFET
  (see [transistor_BJT_MOSFET.md](transistor_BJT_MOSFET.md#21-operating-regions-and-the-naming-trap)).
+ **Clipping:** a too-large input or a poorly chosen bias point flattens the waveform.
  At the low end of the output swing a BJT enters saturation (V_CE → V_CE,sat) and a MOSFET enters triode (V_DS < V_GS − V_TH); at the other end the device cuts off.
  Biasing the collector (drain) near the middle of its available swing gives the largest undistorted output.
  The class A follower in section 6.2 clips because its bias current is too small for the load.
+ **Reverse-active (BJT):** base–emitter reverse-biased and base–collector forward-biased. Emitter and collector swap roles and β is very low, so amplifiers don't use it.

Region definitions and how to check the region from the bias circuit: BJT in [PN_junction_BJT.md](PN_junction_BJT.md#3-bjt-operating-regions),
MOSFET in [transistor_BJT_MOSFET.md](transistor_BJT_MOSFET.md#21-operating-regions-and-the-naming-trap).

## 2. How each configuration works and where it is used

### 2.1 Common emitter / common source

The emitter (source) is at AC ground, the input drives the base (gate), and the output is taken at the collector (drain).
A small change in V_BE (or V_GS) causes a large change in collector (drain) current, which develops a large, inverted voltage across the collector (drain) resistor.
A MOSFET gate draws essentially no DC current.

+ **Uses:** general-purpose voltage gain, audio preamps, sensor front-ends (the CS stage suits high-impedance sources),
  gain stages in analog ICs, and inverters in digital logic.
+ **Trade-off:** the capacitance between input and output (C_μ for a BJT, C_gd for a MOSFET) is multiplied by the stage gain at the input
  (the **Miller effect**), which limits bandwidth.

### 2.2 Common collector / common drain (emitter / source follower)

The collector (drain) is tied to the supply rail, which is AC ground; the input drives the base (gate) and the output is taken at the emitter (source).
The output follows the input, shifted down by one V_BE (≈ 0.7 V for a silicon NPN) or one V_GS (= V_TH + V_OV, not just V_TH).
Voltage gain is just below 1; input impedance is high and output impedance is low.

+ **Uses:** buffers and impedance transformers, so that a high-impedance stage can drive a low-resistance load, a cable, or a capacitive trace
  without losing signal amplitude; DC level shifters (the V_BE or V_GS offset is the shift);
  reference buffers that add current capability to a divider or Zener reference without loading it.
+ **MOSFET body effect:** if the source is not tied to the body, the source swings relative to the body, which raises V_TH.
  This limits the source-follower gain to about g_m / (g_m + g_mb), typically 0.8–0.9, even with an ideal load.

### 2.3 Common base / common gate

The base (gate) is held at a fixed DC voltage and bypassed to AC ground; the input drives the emitter (source) and the output is taken at the collector (drain).
The input current passes almost unchanged to the output (current gain ≈ α ≈ 1 for a BJT, 1 for a MOSFET),
the input impedance is low (≈ 1/g_m), and the output impedance is high, so the stage works as a **current buffer** with high voltage gain.

+ **Uses:** RF and high-frequency amplifiers, input matching to low-impedance lines (such as 50 Ω), current buffers
  (photodiode inputs), and the upper device of a **cascode** (CB on top of CE, or CG on top of CS), which removes the Miller multiplication of the lower device.
  Also a level shifter: with the base at a fixed voltage, the collector can swing far above the emitter (within V_CBO), passing a signal current from a low-voltage node to a high-voltage one.
+ **Not for high-impedance voltage sources:** the low input resistance divides the signal down (section 8.1); use a CE or CS stage, or buffer first.
+ **Why it is fast:** the input is at the emitter (source), and the grounded base (gate) separates input from output,
  so the collector-base (drain-gate) capacitance is not multiplied by the gain.
+ **MOSFET body effect:** the body transconductance adds to g_m, so the input resistance is ≈ 1 / (g_m + g_mb).

## 3. Small-signal parameters

| Parameter | MOSFET (saturation) | BJT (forward-active) |
| --- | --- | --- |
| **Transconductance g_m** | $\mu_n C_{ox}\frac{W}{L}V_{OV} = \frac{2I_D}{V_{OV}} = \sqrt{2\mu_n C_{ox}\frac{W}{L}I_D}$ | $\frac{I_C}{V_T}$ |
| **Input resistance (gate / base)** | ∞ (neglecting gate leakage and bias resistors R_G) | $r_\pi = \frac{\beta}{g_m} = \frac{V_T}{I_B}$ |
| **Output resistance r_o** | $\frac{1}{\lambda I_D}$ | $\frac{V_A}{I_C}$ |
| **Intrinsic gain g_m r_o** | $\frac{2}{\lambda V_{OV}}$ | $\frac{V_A}{V_T}$ |

Here V_OV = V_GS − V_TH is the overdrive voltage, V_T = kT/q ≈ 25–26 mV at room temperature is the thermal voltage,
λ is the channel-length-modulation coefficient, and V_A is the Early voltage (1/λ plays the same role as V_A).

### 3.1 BJT: g_m set by bias current only

Collector current is exponential in V_BE, so g_m depends only on I_C and V_T. Geometry does not appear in the first-order formula.
Raising I_C raises g_m linearly but lowers both r_π = β / g_m and r_o = V_A / I_C.

### 3.2 MOSFET: g_m set by current and geometry

+ At a **fixed I_D**, a wider device (larger W/L) lowers V_OV and raises g_m (as the square root of W/L), at the cost of more gate capacitance.
+ At a **fixed V_OV**, g_m = 2I_D / V_OV grows linearly with I_D (scale W/L with the current).
+ The square law stops working at very small V_OV: in weak inversion g_m / I_D levels off at about 1 / (n·V_T), with n ≈ 1.2–1.5.
  So a MOSFET always gives less g_m per mA than a BJT (whose g_m / I_C = 1 / V_T ≈ 40 /V).

## 4. Voltage gain formulas (CE / CS)

### 4.1 Without degeneration

With the emitter (source) at AC ground, the input appears directly across v_be (v_gs):
the small-signal current i_c ≈ g_m v_be (i_d ≈ g_m v_gs) flows into the total resistance at the output node.

$$A_v = \frac{v_{out}}{v_{in}} = -g_m\,(R_C \parallel r_o \parallel R_L) \qquad \text{or} \qquad -g_m\,(R_D \parallel r_o \parallel R_L)$$

**Source resistance.** If the signal source has series resistance R_sig, the BJT input forms a divider, v_be = v_sig · r_π / (r_π + R_sig) (parallel bias resistors lower it further).
An ideal MOSFET gate draws no current, so there is no divider unless the gate bias resistors R_G are small.

### 4.2 With degeneration (unbypassed R_E or R_S)

A resistor in series with the emitter (source) gives negative current feedback:
lower gain, but better linearity, more predictable gain, and wider bandwidth. For a BJT it also raises the input resistance to r_π + (β + 1) R_E.
Neglecting r_o, with R_eff = R_C ∥ R_L (or R_D ∥ R_L):

+ **BJT:**

$$A_v = -\frac{\alpha R_{eff}}{r_e + R_E} \approx -\frac{R_{eff}}{\frac{1}{g_m} + R_E}, \qquad r_e = \frac{\alpha}{g_m} \approx \frac{1}{g_m}$$

+ **MOSFET** (source tied to body, so no body effect):

$$A_v = -\frac{g_m R_{eff}}{1 + g_m R_S}$$

  If the source is not tied to the body, the body effect adds g_mb to the denominator: $A_v = -\frac{g_m R_{eff}}{1 + (g_m + g_{mb}) R_S}$.

When g_m R_E ≫ 1 (or g_m R_S ≫ 1), both reduce to A_v ≈ −R_eff / R_E: the gain is set by a resistor ratio, not by the transistor.

### 4.3 Emitter resistor R_E and bypass capacitor C_E

A CE stage biased with a base divider has a conflict: a large R_E stabilizes the DC operating point, but the same R_E in the signal path cuts the AC gain (section 4.2).
A bypass capacitor C_E across R_E separates the two jobs.

+ **R_E stabilizes the bias (DC negative feedback).** I_C varies with temperature (V_BE falls about 2 mV/°C) and from part to part (β spread).
  If I_C rises, V_E ≈ I_E R_E rises; with the base held at a fixed voltage by a stiff divider, V_BE = V_B − V_E falls and pulls I_C back down.
  Without R_E the operating point can drift toward saturation (clipping) and, in power stages, into thermal runaway.
+ **R_E unbypassed degenerates the AC gain.** Signal current through R_E produces an emitter voltage that opposes the input,
  so |A_v| ≈ R_C / (r_e + R_E) ≈ R_C / R_E: low but linear, predictable, and with a high input resistance (section 4.2).
+ **C_E restores the gain.** A capacitor is open at DC, so the bias still sees all of R_E, and close to a short at signal frequencies,
  so the emitter sits at AC ground and |A_v| ≈ g_m (R_C ∥ R_L) (section 4.1).
  The condition is not just X_C ≪ R_E: X_C must be small compared with the resistance looking *into* the emitter, r_e + R_sig′ / (β + 1),
  which is only tens of ohms (section 4.5).

The MOSFET CS stage uses the same scheme with a source resistor R_S and a source bypass capacitor.

### 4.4 Unbypassed, partly bypassed, and fully bypassed R_E

In a **partly bypassed** (swamped) stage, R_E is split into R_E1 + R_E2 in series and only R_E2 is bypassed.
DC still sees R_E1 + R_E2 (same bias stability), while AC sees only R_E1, so R_E1 sets the gain and R_E2 just completes the bias drop.

| Metric | No C_E (R_E unbypassed) | Partly bypassed (C_E across R_E2) | Fully bypassed (C_E across R_E) |
| --- | --- | --- | --- |
| **DC bias stability** | set by R_E | set by R_E1 + R_E2 | set by R_E |
| **AC emitter resistance** | r_e + R_E | r_e + R_E1 | r_e only |
| **Midband \|A_v\|** (R_eff = R_C ∥ R_L) | R_eff / (r_e + R_E), lowest | R_eff / (r_e + R_E1), moderate | g_m R_eff = R_eff / r_e, highest |
| **Gain set by** | resistor ratio | resistor ratio (if R_E1 ≫ r_e) | g_m = I_C / V_T: follows I_C and temperature (V_T ∝ T) |
| **Linearity** | best: distortion reduced by about 1 + g_m R_E | good: reduced by about 1 + g_m R_E1 | worst: the full exponential V_BE–I_C curve, so larger inputs distort sooner |
| **Input resistance at the base** | (β + 1)(r_e + R_E) | (β + 1)(r_e + R_E1) | r_π = (β + 1) r_e ≈ β r_e |
| **Low-frequency response** | no C_E pole; low end set by the coupling capacitors only | C_E pole; smaller C_E for the same cutoff | C_E pole; largest C_E for the same cutoff |

The base bias divider is in parallel with these input resistances, so the input resistance of the whole stage is lower.

**When to use which**

+ **No C_E:** linearity, a resistor-set gain, high input impedance, fewer parts (no electrolytic that ages), when the gain needed per stage is small.
+ **Partly bypassed:** the usual compromise: a controlled gain of R_eff / R_E1, low distortion, and still the full R_E for bias stability.
+ **Fully bypassed:** maximum gain from one transistor for small signals (millivolts at the base), when gain drift and distortion are acceptable or corrected by overall feedback.

### 4.5 Example and C_E sizing

NPN at I_C = 1 mA (g_m = 40 mS, r_e ≈ 25 Ω), β = 100, R_C = 5 kΩ, no load, total R_E = 1 kΩ (R_E1 = 100 Ω + R_E2 = 900 Ω when partly bypassed):

| | No C_E | Partly bypassed | Fully bypassed |
| --- | --- | --- | --- |
| \|A_v\| | 5 kΩ / 1025 Ω ≈ **4.9** | 5 kΩ / 125 Ω = **40** | 40 mS · 5 kΩ = **200** |
| R_in at the base | 101 · 1025 Ω ≈ **104 kΩ** | 101 · 125 Ω ≈ **12.6 kΩ** | 101 · 25 Ω ≈ **2.5 kΩ** |

**Sizing C_E.** C_E sees the resistance it bypasses in parallel with the resistance looking into the emitter,
where R_sig′ = R_sig ∥ R_B is the source resistance in parallel with the base divider:

$$R_{seen} = R_{E2} \parallel \left(R_{E1} + r_e + \frac{R_{sig}'}{\beta + 1}\right), \qquad f_L \approx \frac{1}{2\pi C_E R_{seen}}$$

(R_E1 = 0 and R_E2 = R_E when fully bypassed). With R_sig′ = 1 kΩ and f_L = 20 Hz:

+ **Fully bypassed:** R_seen = 1 kΩ ∥ (25 + 9.9) Ω ≈ 33.7 Ω, so C_E ≈ 1 / (2π · 20 Hz · 33.7 Ω) ≈ **240 µF**.
+ **Partly bypassed:** R_seen = 900 Ω ∥ (100 + 25 + 9.9) Ω ≈ 117 Ω, so C_E ≈ **68 µF**.

Because R_seen is so small, C_E is usually the largest capacitor in the stage and sets the low-frequency cutoff, not the coupling capacitors.
Below f_L the gain falls toward the unbypassed value; a zero at 1 / (2π C_E R_E2) stops the fall there.

## 5. Worked comparison: CS vs. CE at the same 1 mA

Both stages use the same bias current, resistors, and source:

+ I_D = I_C = 1 mA, R_D = R_C = 5 kΩ, R_L = 10 kΩ, R_sig = 1 kΩ
+ NMOS: μ_n C_ox (W/L) = 4 mA/V², λ = 0.02 V⁻¹ (equivalent to V_A = 50 V)
+ NPN: β = 100, V_T = 25 mV, V_A = 50 V
+ Bias networks are ignored (large R_G; the BJT base bias resistors are assumed much larger than r_π).

### 5.1 Common source (MOSFET)

$$g_m = \sqrt{2 \cdot 4\ \text{mA/V}^2 \cdot 1\ \text{mA}} = \sqrt{8}\ \text{mA/V} \approx 2.83\ \text{mS}, \qquad V_{OV} = \frac{2I_D}{g_m} \approx 0.71\ \text{V}$$

$$r_o = \frac{1}{\lambda I_D} = \frac{1}{0.02 \cdot 1\ \text{mA}} = 50\ \text{k}\Omega$$

$$R_{out,eff} = 5\ \text{k}\Omega \parallel 50\ \text{k}\Omega \parallel 10\ \text{k}\Omega = \frac{1}{0.2 + 0.02 + 0.1}\ \text{k}\Omega = 3.125\ \text{k}\Omega$$

The gate draws no current, so v_gs = v_sig:

$$A_{v,CS} = -g_m R_{out,eff} = -2.83\ \text{mS} \cdot 3.125\ \text{k}\Omega \approx -8.84\ \text{V/V}$$

### 5.2 Common emitter (BJT)

$$g_m = \frac{1\ \text{mA}}{25\ \text{mV}} = 40\ \text{mS}, \qquad r_\pi = \frac{100}{40\ \text{mS}} = 2.5\ \text{k}\Omega, \qquad r_o = \frac{50\ \text{V}}{1\ \text{mA}} = 50\ \text{k}\Omega$$

R_out,eff is the same 3.125 kΩ. The input divider passes only part of the signal:

$$\frac{v_{be}}{v_{sig}} = \frac{2.5}{2.5 + 1} \approx 0.714, \qquad A_{v,CE} = 0.714 \cdot (-40\ \text{mS} \cdot 3.125\ \text{k}\Omega) = 0.714 \cdot (-125) \approx -89.3\ \text{V/V}$$

### 5.3 Result

| Metric (1 mA bias) | CS (MOSFET) | CE (BJT) | Takeaway |
| --- | --- | --- | --- |
| g_m | 2.83 mS | 40 mS | BJT gives ~14× more g_m per mA |
| Input resistance | ≈ ∞ | 2.5 kΩ | MOSFET does not load R_sig |
| v_in / v_sig | 1.00 | 0.714 | BJT loses ~29 % of the signal at R_sig = 1 kΩ |
| R_out,eff | 3.125 kΩ | 3.125 kΩ | same |
| Overall gain v_out / v_sig | **−8.84 V/V** | **−89.3 V/V** | BJT ~10× higher here |

+ **High-impedance source:** with R_sig = 100 kΩ (e.g. a sensor), the BJT divider drops to 2.5 / 102.5 ≈ 0.024 and its gain to about −3.05 V/V,
  while the MOSFET stays at −8.84 V/V.
+ **The MOSFET's V_OV of 0.71 V is large.** Designs that want gain bias at V_OV ≈ 0.1–0.3 V with a wider device:
  at V_OV = 0.2 V, g_m = 2 · 1 mA / 0.2 V = 10 mS and the gain rises to about −31 V/V, still well below the BJT.

## 6. Quick examples for each configuration

The numbers ignore r_o unless stated.

### 6.1 CE: audio preamplifier stage

NPN with the emitter resistor fully bypassed to AC ground (section 4.3), input at the base, R_C = 4 kΩ, R_L = 4 kΩ.
At I_C = 2 mA: g_m = 2 mA / 25 mV = 80 mS, R_C ∥ R_L = 2 kΩ, so A_v = −80 mS · 2 kΩ = **−160 V/V** (inverted).

### 6.2 CC: buffer in front of a low-impedance load

A stage with 1 kΩ source resistance drives a 32 Ω load (headphone) through an NPN emitter follower biased at I_C = 2.5 mA (g_m = 100 mS, r_e ≈ 10 Ω), β = 100.

+ The output resistance is r_e plus the source resistance divided by β + 1 (in **series**, not in parallel):
  R_out ≈ 10 Ω + 1 kΩ / 101 ≈ 20 Ω.
+ The load keeps 32 / (32 + 20) ≈ **62 %** of the signal. Without the follower it would keep 32 / 1032 ≈ 3 %.
+ **Large-signal check:** 2 V peak at the source gives ≈ 1.2 V peak at the load, i.e. ≈ 39 mA peak load current,
  far above the 2.5 mA bias. A single-ended (class A) NPN follower can source that current but cannot sink more than its bias current,
  so it clips on the negative half-cycles. Real headphone and speaker drivers use a push-pull (class AB) follower, or bias the follower above the peak load current.

### 6.3 CB: RF front-end / current buffer

NPN with the base bypassed to ground, input into the emitter, output at the collector into R_C ∥ R_L = 1 kΩ, I_C = 1 mA (g_m = 40 mS).

+ Input resistance: r_in ≈ 1/g_m = **25 Ω**, suited to a low-impedance line or a current input (photodiode, lower device of a cascode).
+ Gain from emitter to collector: A_v ≈ +g_m (R_C ∥ R_L) = **+40 V/V** (non-inverting).
+ From a 50 Ω source, the input divider 25 / (25 + 50) = 1/3 reduces the overall gain to about +13 V/V.

### 6.4 CS: high-impedance sensor / IC gain stage

N-channel MOSFET with the source at AC ground, R_D ∥ R_L = 5 kΩ, g_m = 4 mS:
A_v = −4 mS · 5 kΩ = **−20 V/V**, while the gate draws no DC current from a piezo or capacitive sensor.

### 6.5 CD: buffer for a capacitive load / level shifter

N-channel MOSFET with the drain at V_DD, output at the source, g_m = 5 mS.

+ Output resistance: R_out ≈ 1/g_m = **200 Ω** (in parallel with R_S).
+ Gain: A_v = g_m R_S / (1 + g_m R_S); with R_S = 2 kΩ that is 10 / 11 ≈ **0.91** (non-inverting).
  The body effect lowers it further (section 2.2).

### 6.6 CG: 50 Ω RF input match / cascode top device

N-channel MOSFET with the gate at AC ground, input at the source, output at the drain into R_D ∥ R_L = 1 kΩ (ignoring r_o and body effect).

+ To match a 50 Ω line: g_m = 1 / 50 Ω = **20 mS**, giving r_in ≈ 50 Ω.
+ Gain from source to drain: A_v ≈ +g_m (R_D ∥ R_L) = **+20 V/V**.
  Because the input is matched, half of the source's open-circuit voltage reaches the source terminal, so v_out / v_sig ≈ +10 V/V.

### 6.7 Summary of roles

| Pair (BJT / FET) | Typical role | Key advantage |
| --- | --- | --- |
| CE / CS | Main voltage gain stage (preamps, analog IC gain) | High voltage gain from one transistor |
| CC / CD | Buffer, impedance transformer, cable or load driver | High input impedance, low output impedance, no inversion |
| CB / CG | RF stage, cascode top device, current buffer | Low input impedance, no Miller multiplication |

## 7. BJT vs. MOSFET in amplifiers

+ **Input current:** a MOSFET gate draws negligible DC current, so CS and CD stages have much higher input impedance than CE and CC stages.
  For a BJT, β sets r_π = β / g_m and therefore how much the stage loads its source.
+ **Transconductance:** both gains are g_m times a resistance, but a BJT gives g_m = I_C / V_T (40 mS per mA),
  while a MOSFET gives 2I_D / V_OV (typically a few mS per mA) and depends on device size (section 3).
+ **Body effect:** in CD and CG stages the source moves relative to the body, which raises V_TH (adds g_mb); BJTs have no equivalent.
+ **Integration:** MOSFETs dominate integrated circuits (CMOS), where high input impedance and easy scaling matter more than g_m per mA;
  discrete low-noise and high-g_m stages often still use BJTs.

## 8. Worked design: 2N3904 at I_E = 2 mA

The 2N3904 is a general-purpose small-signal NPN: f_T ≥ 300 MHz, V_CEO = 40 V, V_CBO = 60 V, I_C ≤ 200 mA (absolute maximum),
P_D = 625 mW at 25 °C in TO-92 (derate 5 mW/°C above), h_FE ≈ 100–300 at 10 mA.
Its use as a switch is in [transistor_BJT_MOSFET.md](transistor_BJT_MOSFET.md#31-example-2n3904-switching-a-20-ma-led).

Common assumptions: I_E = 2 mA, V_T ≈ 26 mV (kT/q is 25.7 mV at 25 °C; 26 mV is the usual round value), β = 150, so α = 150 / 151 ≈ 0.993.

+ r_e = V_T / I_E ≈ 26 mV / 2 mA = **13 Ω**, g_m ≈ 1 / r_e ≈ 77 mS
+ r_π = (β + 1) r_e ≈ 151 · 13 Ω ≈ **1.96 kΩ**

### 8.1 The three stages side by side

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

+ **CE with R_E unbypassed:** a 1 kΩ R_E drops the gain to −1.2 kΩ / 1013 Ω ≈ −1.2 and raises the transistor input resistance to 151 · 1013 Ω ≈ 153 kΩ (section 4.4).
+ **CB source loading:** from a 1 kΩ source only 12.8 / 1012.8 ≈ 1.3 % of the signal reaches the emitter. CB needs a low-impedance (50 Ω line) or current source.
  R_E barely matters: any R_E ≥ 200 Ω leaves the input near 13 Ω.
+ **CE / CB output loading:** with R_C = 1.8 kΩ, a 10 kΩ load keeps 85 % of the unloaded gain, a 500 Ω load only 22 %.
+ **CC bias divider:** the 10 kΩ divider, not the 102.7 kΩ of the transistor, sets the stage input resistance. Larger divider resistors or bootstrapping raise it.

**CC output resistance.** The resistance at the base, R_B,thev = R_sig ∥ R_1 ∥ R_2, divided by β + 1, adds in **series** with r_e (section 6.2):

+ R_B,thev = 50 Ω: 13 Ω + 50 Ω / 151 ≈ 13 + 0.33 ≈ **13.3 Ω**
+ R_B,thev = 2 kΩ: 13 Ω + 2 kΩ / 151 ≈ 13 + 13.2 ≈ **26 Ω**
+ R_E = 1 kΩ in parallel changes this very little (26.2 Ω ∥ 1 kΩ ≈ 25.5 Ω).

So r_e = 13 Ω is the floor at 2 mA; for a lower output resistance, raise the bias current.

### 8.2 Common-base bias design on a 9 V supply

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
   the same issue as the emitter bypass capacitor of a CE stage (section 4.5).

| Part | Calculated | Standard value | Role |
| --- | --- | --- | --- |
| R_1 (to V_CC) | 30 kΩ | 30 kΩ, or 27 kΩ to offset the base current | upper divider resistor |
| R_2 (to GND) | 15 kΩ | 15 kΩ | lower divider resistor, V_B ≈ 3.0 V |
| R_E (to GND) | 1.15 kΩ | 1.2 kΩ (or 1.1 kΩ) | sets I_E ≈ 2 mA |
| R_C (to V_CC) | 1.68 kΩ | 1.8 kΩ | sets V_C ≈ 5.5 V |
| C_B (base to GND) | ≫ 0.53 µF at 100 Hz | 10 µF | base at AC ground |

**Small-signal result.** At I_E ≈ 1.92 mA (r_e ≈ 13.5 Ω): r_in ≈ 13.5 Ω ∥ 1.2 kΩ ≈ 13 Ω;
A_v ≈ +1.8 kΩ / 13.5 Ω ≈ **+130** unloaded, or ≈ +(1.8 kΩ ∥ 2 kΩ) / 13.5 Ω ≈ **+70** with a 2 kΩ load.

### 8.3 Practical limits of the 2N3904

+ **As a follower driving a load:** h_FE falls at high current (datasheet minimum 30 at 100 mA), and dissipation is V_CE × I_C,
  e.g. 4.5 V × 100 mA = 450 mW, close to the 625 mW rating at 25 °C. Keep the load current below about 50–100 mA;
  beyond that use a PN2222A or BC337, a Darlington, or a push-pull output (section 6.2).
+ **In CB and cascode stages:** f_T ≥ 300 MHz makes it usable for HF and low-VHF experiments; the collector may swing up to the V_CEO = 40 V / V_CBO = 60 V limits.
+ **No voltage gain from a follower:** if A_v > 1 is needed, use CE.

## Related notes

+ [transistor_BJT_MOSFET.md](transistor_BJT_MOSFET.md): BJT vs. MOSFET, switching a load from a GPIO
+ [PN_junction_BJT.md](PN_junction_BJT.md): PN junction, NPN vs. PNP, BJT operating regions
+ [electronic_components.md](electronic_components.md): diodes, BJT, MOSFET, relay basics
+ [voltage_mismatch.md](voltage_mismatch.md): MOSFET level shifters between 3.3 V and 5 V logic

## Reference

+ [All About Circuits: The Common-Emitter Amplifier](https://www.allaboutcircuits.com/textbook/semiconductors/chpt-4/common-emitter-amplifier/)
+ [All About Circuits: The Common-Collector Amplifier](https://www.allaboutcircuits.com/textbook/semiconductors/chpt-4/common-collector-amplifier/)
+ [All About Circuits: The Common-Base Amplifier](https://www.allaboutcircuits.com/textbook/semiconductors/chpt-4/common-base-amplifier/)
+ [onsemi: 2N3903, 2N3904 datasheet](https://www.onsemi.com/pdf/datasheet/2n3903-d.pdf)
+ A. S. Sedra, K. C. Smith: *Microelectronic Circuits* (chapters on BJT and MOSFET single-stage amplifiers)
+ B. Razavi: *Design of Analog CMOS Integrated Circuits* (single-stage amplifiers, cascode)
