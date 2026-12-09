# Convolution Theorem (Laplace and Fourier)

## 1. Convolution

The convolution of two functions $f$ and $g$ is:

$$(f * g)(t) = \int_{-\infty}^{\infty} f(t - \tau)\,g(\tau)\,d\tau = \int_{-\infty}^{\infty} f(\tau)\,g(t - \tau)\,d\tau$$

For causal functions ($f(t) = g(t) = 0$ for $t < 0$), the integrand is zero outside $0 \le \tau \le t$, so the integral reduces to:

$$(f * g)(t) = \int_0^t f(t - \tau)\,g(\tau)\,d\tau = \int_0^t f(\tau)\,g(t - \tau)\,d\tau$$

Convolution is symmetric: $(f * g)(t) = (g * f)(t)$ whenever the integrals converge.

## 2. Laplace convolution theorem

Convolution in the time domain becomes ordinary multiplication in the Laplace ($s$) domain. For causal $f$ and $g$:

$$\mathcal{L}\{(f * g)(t)\} = \mathcal{L}\{f(t)\}\,\mathcal{L}\{g(t)\} = F(s)\,G(s)$$

Computing a convolution directly requires flipping, shifting, multiplying, and integrating over a sliding window. In the $s$-domain this reduces to multiplying two algebraic expressions $F(s)G(s)$ and applying $\mathcal{L}^{-1}$ to get back to the time domain.

| Operation | Time domain ($t$) | Laplace domain ($s$) |
| --- | --- | --- |
| Convolution | $(f * g)(t) = \int_0^t f(t-\tau)g(\tau)\,d\tau$ | $F(s)\,G(s)$ |
| Multiplication | $f(t)\,g(t)$ | $\frac{1}{2\pi i}\int_{c-i\infty}^{c+i\infty} F(\nu)\,G(s-\nu)\,d\nu$ (complex convolution) |
| LTI system output | $y(t) = (h * x)(t)$ | $Y(s) = H(s)\,X(s)$ |

## 3. Proof sketch

Start from the definition of the Laplace transform of $f * g$:

$$\mathcal{L}\{(f * g)(t)\} = \int_0^\infty e^{-st}\left[\int_0^t f(t - \tau)\,g(\tau)\,d\tau\right]dt$$

Swap the order of integration over the region $0 \le \tau \le t < \infty$:

$$\int_0^\infty g(\tau)\left[\int_\tau^\infty e^{-st} f(t - \tau)\,dt\right]d\tau$$

Substitute $u = t - \tau$ ($du = dt$, $u$ runs from $0$ to $\infty$) and split $e^{-st} = e^{-s\tau}e^{-su}$:

$$\int_0^\infty g(\tau)\,e^{-s\tau}\left[\int_0^\infty e^{-su} f(u)\,du\right]d\tau = \left(\int_0^\infty e^{-s\tau} g(\tau)\,d\tau\right) F(s) = G(s)\,F(s)$$

The swap is justified (Fubini) for $s$ where both Laplace integrals converge absolutely, i.e. in the intersection of the regions of convergence of $F(s)$ and $G(s)$.

## 4. Practical uses

+ **LTI systems:** a system with impulse response $h(t)$ and input $x(t)$ has output $y(t) = (h * x)(t)$, which transforms to $Y(s) = H(s)X(s)$, where $H(s)$ is the transfer function.
+ **Inverse Laplace transforms:** write a product such as $\frac{1}{(s+a)(s+b)}$ as $F(s)G(s)$ with $F(s) = \frac{1}{s+a}$, $G(s) = \frac{1}{s+b}$. Then $\mathcal{L}^{-1}\{F(s)G(s)\} = (e^{-at} * e^{-bt})(t) = \frac{e^{-at} - e^{-bt}}{b - a}$ for $a \ne b$, an alternative to partial fractions.
+ **Differential and integral equations:** convolutions appear in Volterra integral equations and Green's function solutions. Transforming to the $s$-domain turns these integral equations into algebraic ones.

## 5. Input vs. kernel: the roles of f and g

Mathematically $f$ and $g$ are interchangeable. The difference is the role each one plays when modelling a process:

+ **Input / signal / source** (often $x(t)$ in engineering, $g(\tau)$ in the integral): what enters the system or varies over time/space.
+ **Impulse response / kernel / filter / weight** (often $h(t)$ in engineering, $f(t-\tau)$ in the integral): how the system responds to a sharp impulse and spreads it over time.

Reading the integral $\int f(t - \tau)\,g(\tau)\,d\tau$ with these roles:

+ $g(\tau)$ is the strength of the input event at past time $\tau$.
+ $f(t - \tau)$ is how much an event of age $t - \tau$ still affects the output at the current time $t$.
+ Integrating over $\tau$ sums all past contributions $f(t - \tau)\,g(\tau)$ up to the present.

| Context | Input / signal / source | Impulse response / kernel | Result $f * g$ |
| --- | --- | --- | --- |
| Signal / circuit | Input voltage or signal $x(t)$ | System impulse response $h(t)$ | Output response $y(t)$ |
| Moving average / smoothing | Raw data series (daily sales, sensor readings) | Smoothing window (Gaussian or rectangular weights) | Smoothed / filtered series |
| Differential / integral equations | Forcing term / source function | Green's function or kernel | Particular solution |
| Probability (sum of independent random variables) | Density of $X$ | Density of $Y$ | Density of $X + Y$ |

The probability row is the exception: there both functions are densities, and neither is naturally "the system".

### Why the formula looks asymmetric

In $\int f(t - \tau)\,g(\tau)\,d\tau$:

1. $g(\tau)$ is evaluated directly, read forward in $\tau$.
2. $f(t - \tau)$, as a function of $\tau$, is $f$ flipped ($\tau \to -\tau$, so later values of $f$ line up with earlier values of $g$) and shifted by $t$ to the current time.

Flipping and shifting $g$ instead, $\int g(t - \tau)\,f(\tau)\,d\tau$, gives the same result. In practice, flip whichever function is easier to shift, or the one that plays the kernel role.

## 6. Laplace vs. Fourier convolution theorem

Both transforms turn time-domain convolution into multiplication. They differ in domain support (causal/two-sided vs. two-sided), convergence conditions (ROC vs. existence on the imaginary axis), and kernel ($e^{-st}$ vs. $e^{-i\omega t}$).

| Feature | Laplace | Fourier |
| --- | --- | --- |
| Time convolution | $\int_{-\infty}^{\infty} f(t-\tau)g(\tau)\,d\tau$ (bilateral), $\int_0^t$ for causal signals | $\int_{-\infty}^{\infty} f(t-\tau)g(\tau)\,d\tau$ |
| Transform kernel | $e^{-st}$, $s = \sigma + i\omega \in \mathbb{C}$ | $e^{-i\omega t}$, $\omega \in \mathbb{R}$ (or $e^{-i2\pi \xi t}$) |
| Transform identity | $\mathcal{L}\{f * g\} = F(s)\,G(s)$ | $\mathcal{F}\{f * g\} = F(\omega)\,G(\omega)$ for $F(\omega) = \int f(t)e^{-i\omega t}dt$; with the unitary convention ($\frac{1}{\sqrt{2\pi}}$ in front) it becomes $\sqrt{2\pi}\,F\,G$ |
| Convergence | $s \in \text{ROC}_f \cap \text{ROC}_g$ (see section 7) | $f, g \in L^1(\mathbb{R})$, or $L^2$ / tempered distributions |
| Dual (product) | $f(t)g(t) \leftrightarrow \frac{1}{2\pi i}\int_{c-i\infty}^{c+i\infty} F(\nu)\,G(s-\nu)\,d\nu$ | $f(t)g(t) \leftrightarrow \frac{1}{2\pi}(F * G)(\omega)$ for $F(\omega) = \int f(t)e^{-i\omega t}dt$ |

When to use which:

+ **Laplace:** causal systems, initial conditions, or growing signals ($e^{at}$ with $a > 0$), where stability and convergence depend on where the poles sit relative to the imaginary axis.
+ **Fourier:** steady-state frequency spectra, filtering, or $L^1$/$L^2$ signals that already behave well on $\text{Re}(s) = 0$.

## 7. Regions of convergence and existence

### 7.1 Laplace ROC

For the bilateral Laplace transform $F(s) = \int_{-\infty}^{\infty} f(t)e^{-st}\,dt$, the region of convergence (ROC) is a vertical strip $\sigma_1 < \text{Re}(s) < \sigma_2$ (possibly a half-plane) in the complex $s$-plane.

+ **Intersection rule:** the ROC of $f * g$, whose transform is $F(s)G(s)$, contains at least $\text{ROC}_f \cap \text{ROC}_g$.
+ **Pole-zero cancellation:** if zeros of one factor cancel poles of the other, the actual ROC of $f * g$ can be larger than $\text{ROC}_f \cap \text{ROC}_g$. If the intersection is empty, $F(s)G(s)$ does not represent a convergent bilateral Laplace integral on a common strip.
+ **Causal case** ($f(t) = g(t) = 0$ for $t < 0$): each ROC is a right half-plane, $\text{Re}(s) > \sigma_a$ and $\text{Re}(s) > \sigma_b$, so the intersection is $\text{Re}(s) > \max(\sigma_a, \sigma_b)$.

### 7.2 Fourier existence

The Fourier transform evaluates on the imaginary axis $s = i\omega$ ($\sigma = 0$), so there is no 2-D ROC. Existence depends on integrability and function spaces:

+ **Bridge to Laplace:** the Fourier transform exists as an ordinary function when the Laplace ROC includes the imaginary axis ($\sigma_1 < 0 < \sigma_2$). For example, $f(t) = e^{at}u(t)$ with $a > 0$ has ROC $\text{Re}(s) > a$; it is not in $L^1(\mathbb{R})$ and has no classical Fourier transform.
+ **$L^1(\mathbb{R})$ and Young's inequality:** if $f, g \in L^1(\mathbb{R})$, then $f * g \in L^1(\mathbb{R})$ with $\Vert f * g\Vert_1 \le \Vert f\Vert_1 \Vert g\Vert_1$, and $\mathcal{F}\{f * g\}(\omega) = F(\omega)G(\omega)$ for every $\omega$.
+ **$L^2(\mathbb{R})$:** if $f, g \in L^2(\mathbb{R})$, then $f * g$ is bounded and continuous, and $\mathcal{F}\{f * g\} = F \cdot G$ holds in the sense of tempered distributions.
+ **Tempered distributions ($\mathcal{S}'(\mathbb{R})$):** extend the Fourier transform to signals such as constants, the unit step and sinusoids, whose classical integrals do not converge. The convolution theorem holds there when one factor is suitably well-behaved (e.g. one of them is a Schwartz function or has compact support).

## Related notes

None yet in this repository.

## Reference

+ [NIST DLMF §1.14 Integral Transforms](https://dlmf.nist.gov/1.14)
+ [Convolution theorem (Wikipedia)](https://en.wikipedia.org/wiki/Convolution_theorem)
+ [Laplace transform (Wikipedia)](https://en.wikipedia.org/wiki/Laplace_transform)
