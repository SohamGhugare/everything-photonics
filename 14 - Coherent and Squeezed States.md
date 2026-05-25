17th May '26

Tags: [[quantum]] [[photonics]]

# 14 — Coherent and Squeezed States

> **Why this matters:** Coherent states are the quantum description of laser light — and the classical limit of quantum optics. Squeezed states reduce noise below the vacuum level in one quadrature, enabling measurements with precision beyond the standard quantum limit. Squeezed light is a central resource in continuous-variable (CV) quantum information, gravitational wave detection (LIGO), and CV-QKD.

**Part of:** [[00 - Index]] | **Prev:** [[13a - Ladder Operators Fock States and Coherent States]] | **Next:** [[15 - Photon Statistics and Correlations]]

---

## 0. Foundation First

Once field modes are quantized, not every useful state has a definite photon count. Two especially important families are:
- **coherent states**, which behave most like a classical laser field
- **squeezed states**, which redistribute unavoidable quantum uncertainty

Picture the two quadratures as two perpendicular axes describing a field mode. Vacuum has uncertainty on both axes. A coherent state shifts that uncertainty cloud away from the origin without changing its basic size. A squeezed state presses the cloud narrower on one axis and stretches it on the other.

**Relatable example:** If your measurement cares mostly about one noisy direction, squeezing is like trading slack from the less important direction into precision on the important one. Quantum mechanics does not remove the total constraint; it lets you reshape it.

Coherent states matter because a laser-like field has a mean complex amplitude and noisy photon counts. Squeezed states matter because measurements often care about one quadrature more than its conjugate.

**Common confusion:** "Minimum uncertainty" does not mean "no uncertainty." Coherent states still have shot noise; squeezed states reduce one noise component only by increasing the conjugate one.

**Foundation checkpoint:** Explain how a state can look classical in its mean field yet still produce random photon counts.

---

## 1. Coherent States

**Coherent state** $|\alpha\rangle$ (Glauber 1963): eigenstate of the annihilation operator:
$$\hat{a}|\alpha\rangle = \alpha|\alpha\rangle$$

where $\alpha \in \mathbb{C}$ is the complex amplitude.

**Expansion in Fock states:**
$$|\alpha\rangle = e^{-|\alpha|^2/2}\sum_{n=0}^\infty \frac{\alpha^n}{\sqrt{n!}}|n\rangle$$

**Key properties:**

| Property | Value |
|---------|-------|
| Mean photon number | $\langle \hat{n}\rangle = |\alpha|^2$ |
| Photon number variance | $\langle(\Delta\hat{n})^2\rangle = |\alpha|^2$ |
| Mandel Q | $Q = 0$ (Poissonian) |
| Quadrature fluctuations | $\Delta X_1 = \Delta X_2 = 1/2$ (minimum uncertainty) |
| Non-orthogonal | $|\langle\beta|\alpha\rangle|^2 = e^{-|\alpha-\beta|^2}$ |
| Overcomplete | $\frac{1}{\pi}\int |\alpha\rangle\langle\alpha| d^2\alpha = \hat{I}$ |

**Coherent state in phase space:** The coherent state $|\alpha\rangle$ where $\alpha = |\alpha|e^{i\phi}$ is centered at $(X_1, X_2) = (|\alpha|\cos\phi, |\alpha|\sin\phi)$ with Gaussian uncertainty of width 1/2 — the **vacuum noise ball**.

**Coherent state = displaced vacuum:**
$$|\alpha\rangle = \hat{D}(\alpha)|0\rangle$$

**Displacement operator:**
$$\hat{D}(\alpha) = e^{\alpha\hat{a}^\dagger - \alpha^*\hat{a}}$$

**Laser light = coherent state:** A laser far above threshold in a single mode produces a coherent state. Phase and amplitude fluctuations are both at the vacuum level. This is why laser noise is called "shot noise" — it comes from the Poissonian photon statistics.

---

## 2. Phase Space Representations

### 2.1 Wigner Function

A **quasi-probability distribution** in phase space $(X_1, X_2)$:
$$W(X_1, X_2) = \frac{1}{\pi^2}\int \langle \hat{\rho} e^{2i(X_1\hat{p}-X_2\hat{q})}\rangle d^2\alpha$$

Equivalent to:
$$W(X_1, X_2) = \frac{2}{\pi}\text{Tr}\left[\hat{\rho}\hat{D}(X_1+iX_2)(-1)^{\hat{n}}\hat{D}^\dagger(X_1+iX_2)\right]$$

**Key property:** $W$ can be negative — negative values indicate non-classical states!

| State | $W(X_1,X_2)$ | Classical? |
|-------|-------------|----------|
| Coherent $|\alpha\rangle$ | Positive Gaussian centered at $\alpha$ | Yes |
| Fock $|n\rangle$ | Can be negative | No |
| Squeezed | Positive Gaussian, elongated | Near-classical |
| Cat state | Interference fringes, negative | Highly non-classical |

**Marginal of Wigner function:**
$$\int W(X_1, X_2)dX_2 = \langle X_1|\hat{\rho}|X_1\rangle = P_\theta(X_1) \quad \text{(homodyne probability)}$$

This is directly measured in **homodyne detection** — see [[25 - Continuous Variable Quantum Information]].

### 2.2 P-Function (Glauber-Sudarshan)

Represents $\hat{\rho}$ as a mixture of coherent states:
$$\hat{\rho} = \int P(\alpha)|\alpha\rangle\langle\alpha|d^2\alpha$$

Classical states: $P \geq 0$, non-negative
Non-classical states: $P$ is negative or more singular than a delta function

**Thermal state:** $P(\alpha) = \frac{1}{\pi\bar{n}}e^{-|\alpha|^2/\bar{n}}$ — positive Gaussian.

**Fock state:** $P$ = derivative of delta function — highly singular, non-classical.

### 2.3 Q-Function (Husimi)

$$Q(\alpha) = \frac{1}{\pi}\langle\alpha|\hat{\rho}|\alpha\rangle \geq 0$$

Always positive — useful for visualization, but less information than Wigner function.

---

## 3. Squeezed States

**Squeezed state:** Uncertainty in one quadrature is reduced below vacuum level, at the cost of increased uncertainty in the conjugate quadrature. Still saturates the Heisenberg uncertainty relation.

$$\Delta X_1 = \frac{1}{2}e^{-r}, \quad \Delta X_2 = \frac{1}{2}e^{+r}$$

where $r \geq 0$ is the **squeezing parameter**.

- $X_1$ is "squeezed" (noise reduced by $e^{-r}$)
- $X_2$ is "anti-squeezed" (noise increased by $e^{r}$)
- Product: $\Delta X_1 \cdot \Delta X_2 = 1/4$ (minimum uncertainty) ✓

**Squeezing in dB:**
$$r_{\rm dB} = -20\log_{10}(e^{-r}) = 20r/\ln(10) \approx 8.686r$$

Current record squeezing (2022): **15 dB** achieved in OPO by PTB group.

### 3.1 Squeezing Operator

$$\hat{S}(r) = e^{\frac{r}{2}(\hat{a}^2 - \hat{a}^{\dagger 2})}$$

**Squeezed vacuum:** $|r\rangle = \hat{S}(r)|0\rangle$

Expansion in Fock states:
$$|r\rangle = \frac{1}{\sqrt{\cosh r}}\sum_{n=0}^\infty \frac{(-1)^n\sqrt{(2n)!}}{2^n n!}\tanh^n(r)|2n\rangle$$

Squeezed vacuum contains only **even photon numbers** — in pairs.

**Squeezed coherent state:** $|\alpha, r\rangle = \hat{D}(\alpha)\hat{S}(r)|0\rangle$

A coherent state with squeezed noise — the field has a definite mean amplitude ($\alpha$) with reduced fluctuations in one quadrature.

### 3.2 Generation of Squeezed Light

**Degenerate optical parametric amplifier (OPA):** Pump at $2\omega$ drives parametric interaction in a $\chi^{(2)}$ crystal, squeezing the field at $\omega$.

$$\hat{H}_{\rm sq} = i\hbar\frac{\kappa}{2}(\hat{a}^2 - \hat{a}^{\dagger 2})$$

Below threshold: output is squeezed vacuum.

**Current best sources:**
- OPO with PPKTP/PPLN: 15 dB squeezing at 1064 nm (2022)
- Fiber OPA: ~10 dB at telecom wavelengths
- Integrated SiN microring OPA: ~3–4 dB (on-chip), improving rapidly

---

## 4. Two-Mode Squeezed State

Generated by a non-degenerate OPA (signal and idler at different frequencies):

$$|\psi_{\rm TMSS}\rangle = \sqrt{1-\lambda^2}\sum_{n=0}^\infty \lambda^n |n\rangle_s|n\rangle_i, \quad \lambda = \tanh r$$

**Properties:**
- Einstein-Podolsky-Rosen (EPR) correlations: $\hat{X}_{1,s} - \hat{X}_{1,i} \to 0$ and $\hat{X}_{2,s} + \hat{X}_{2,i} \to 0$ as $r\to\infty$
- This is the **CV analog of a Bell state** — maximally entangled in the limit $r\to\infty$
- Used in CV-QKD, CV quantum teleportation, CV quantum computing

**Inseparability criterion (Duan):**
$$\langle(\Delta(\hat{X}_{1,s}-\hat{X}_{1,i}))^2\rangle + \langle(\Delta(\hat{X}_{2,s}+\hat{X}_{2,i}))^2\rangle < 1$$

→ state is entangled.

---

## 5. Optical Cat States

**Schrödinger cat state:** Superposition of two coherent states:
$$|{\rm cat}\rangle = \mathcal{N}(|\alpha\rangle + e^{i\phi}|-\alpha\rangle)$$

**Even cat:** $\phi = 0$, contains only even photon numbers
**Odd cat:** $\phi = \pi$, contains only odd photon numbers

**Wigner function:** Has distinctive interference fringes between the two "blobs" — signature of non-classicality. Fringes have spacing $1/|\alpha|$ → very fine fringes for large $|\alpha|$ → fragile to loss.

**Generation:** Photon subtraction/addition from squeezed vacuum:
- Subtract 1 photon from squeezed vacuum → odd cat
- Subtract 2 photons → superposition of cats

**Applications in quantum computing:**
- GKP (Gottesman-Kitaev-Preskill) states for error correction
- Magic state generation for universal CV quantum computation
- Sensing: cat states give Heisenberg-limited phase sensing

---

## 6. Standard Quantum Limit and Beyond

**Shot noise limit (SNL) / Standard quantum limit (SQL):** For a coherent state, phase measurement precision:
$$\Delta\phi_{\rm SQL} = \frac{1}{\sqrt{N}}$$

where $N$ = mean photon number.

**Squeezed state improvement:**
$$\Delta\phi_{\rm sq} = \frac{e^{-r}}{\sqrt{N}}$$

Factor $e^{-r}$ improvement in phase sensitivity.

**Heisenberg limit:**
$$\Delta\phi_{\rm HL} = \frac{1}{N}$$

Squeezed states can approach but not reach the Heisenberg limit (NOON states do — see [[24 - Quantum Sensing and Metrology]]).

**LIGO uses 10+ dB squeezing** (injected squeezed vacuum) to improve sensitivity at high frequencies (shot-noise-limited region). This became operational in 2019 (LIGO O3 run), improving the detection rate of gravitational wave events.

---

## References

1. R.J. Glauber, "Coherent and Incoherent States of the Radiation Field," *Phys. Rev.* **131**, 2766 (1963)
2. D.F. Walls, "Squeezed states of light," *Nature* **306**, 141 (1983)
3. H. Vahlbruch et al., "Detection of 15 dB Squeezed States of Light and their Application for the Absolute Calibration of Photoelectric Quantum Efficiency," *Phys. Rev. Lett.* **117**, 110801 (2016)
4. L. McCuller et al., "LIGO's quantum response to squeezed states," *Phys. Rev. D* **104**, 062006 (2021)

---

**Prev:** [[13a - Ladder Operators Fock States and Coherent States]] | **Next:** [[15 - Photon Statistics and Correlations]]
