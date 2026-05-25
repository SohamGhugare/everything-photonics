17th May '26

Tags: [[photonics]]

# 09 — Optical Fibers and Waveguides

> **Why this matters:** Optical fiber is the transmission medium for quantum communication — connecting quantum nodes over long distances. Understanding fiber modes, dispersion, and loss is essential for designing quantum networks. Single-mode fibers are the interconnect for essentially all quantum optical experiments. Specialty fibers (PCF, PMF) enable nonlinear photon-pair sources and polarization-maintaining channels.

**Part of:** [[00 - Index]] | **Prev:** [[08 - Nonlinear Optics]] | **Next:** [[10 - Integrated Photonics and PICs]]

---

## 0. Foundation First

Fibers and waveguides are **roads for optical modes**. They do not merely "trap rays"; they shape which transverse field patterns can propagate and how those patterns change with distance.

Start with four practical questions:
- what keeps light confined?
- how many modes can the guide carry?
- how much power is lost per distance?
- do different colors or polarizations arrive at different times?

**Relatable example:** A hallway constrains how sound patterns fit across it. A narrow enough optical guide supports only one clean transverse pattern, which is why single-mode fiber is so useful for interference and quantum transmission.

For quantum photonics, loss is harsher than in ordinary communications. A classical link can amplify a weak signal; an unknown quantum state cannot simply be copied and boosted.

**Common confusion:** "Single-mode" does not mean "one photon." It means one allowed spatial propagation mode over the wavelength range of interest.

**Foundation checkpoint:** Explain why single-mode fiber helps two photons interfere more cleanly than a guide carrying many uncontrolled spatial modes.

---

## 1. Total Internal Reflection and Guidance

A **step-index optical fiber** consists of:
- **Core:** refractive index $n_1$, radius $a$
- **Cladding:** refractive index $n_2 < n_1$, outer radius $b$

Light is guided by **total internal reflection** at the core-cladding interface.

**Critical angle:**
$$\theta_c = \arcsin(n_2/n_1)$$

**Numerical aperture (NA):**
$$\text{NA} = n_0 \sin\theta_{\rm max} = \sqrt{n_1^2 - n_2^2}$$

where $n_0$ is the external medium (usually air = 1) and $\theta_{\rm max}$ is the maximum acceptance angle.

---

## 2. Fiber Modes

The wave equation in a cylindrical fiber yields guided modes. The normalized frequency:

$$V = \frac{2\pi a}{\lambda}\sqrt{n_1^2 - n_2^2} = \frac{2\pi a}{\lambda}\text{NA}$$

**Single-mode condition:** $V < 2.405$ → only the HE₁₁ (LP₀₁) mode propagates.

For SMF-28 (standard telecom fiber):
- Core diameter: 8.2 μm, NA = 0.14
- Single-mode cutoff: $\lambda < 1260$ nm
- At 1550 nm: single mode, mode field diameter (MFD) ≈ 10.4 μm

**Multimode fiber:** $V \gg 2.405$ — hundreds to thousands of modes. Used for short-distance high-power applications, not quantum communication.

### 2.1 LP Mode Approximation

For weakly guiding fibers ($n_1 \approx n_2$), modes are approximately linearly polarized (LP):
- LP₀₁ (HE₁₁): fundamental mode, Gaussian-like
- LP₁₁ (TE₀₁, TM₀₁, HE₂₁): first higher-order group
- LP₀₂, LP₂₁, ... : higher-order modes

**Mode propagation constant:**
$$\beta_{lm} = k_0 n_{\rm eff,lm}, \quad n_1 > n_{\rm eff} > n_2$$

---

## 3. Attenuation

**Attenuation coefficient $\alpha$** (dB/km):
$$P(z) = P_0 \cdot 10^{-\alpha z/10}$$

**Sources of fiber loss:**
1. **Rayleigh scattering:** $\alpha_R \propto 1/\lambda^4$ (dominant at short wavelengths) — frozen-in density fluctuations
2. **Infrared absorption:** Molecular vibrations of Si-O bonds (dominant at $\lambda > 1.7$ μm)
3. **OH absorption:** Water peaks at 1.39 μm and 1.24 μm (ultra-low-OH fibers reduce this)
4. **Impurity absorption:** Metal ions, reduced by ultra-pure silica
5. **Rayleigh scattering limit** sets minimum loss around 1550 nm

**Minimum loss:** SMF-28 achieves **0.1421 dB/km at 1550 nm** (Corning, 2023 — approaching theoretical silica limit of ~0.15 dB/km).

**Transmission bands:**
- O-band (1260–1360 nm): 0.3–0.4 dB/km, zero dispersion at ~1310 nm
- C-band (1530–1565 nm): 0.2 dB/km — **lowest loss, main QKD band**
- L-band (1565–1625 nm): 0.2 dB/km

---

## 4. Fiber Dispersion

### 4.1 Group Velocity Dispersion (GVD)

The propagation constant expanded as a Taylor series around $\omega_0$:
$$\beta(\omega) = \beta_0 + \beta_1(\omega-\omega_0) + \frac{\beta_2}{2}(\omega-\omega_0)^2 + \frac{\beta_3}{6}(\omega-\omega_0)^3 + \ldots$$

- $\beta_1 = 1/v_g$: inverse group velocity
- $\beta_2 = \partial^2\beta/\partial\omega^2$: GVD (group velocity dispersion)
- $\beta_3$: third-order dispersion (TOD)

**Dispersion parameter $D$** (used in practice):
$$D = -\frac{2\pi c}{\lambda^2}\beta_2 \quad \text{[ps/(nm·km)]}$$

For SMF-28:
- $D = 0$ at $\lambda_{\rm ZD} \approx 1317$ nm (zero dispersion wavelength)
- $D \approx +17$ ps/(nm·km) at 1550 nm (anomalous dispersion)

**Pulse broadening:**
$$\Delta\tau = |D| \cdot \Delta\lambda \cdot L$$

Example: 0.1 nm wide pulse through 10 km of SMF-28 at 1550 nm: $\Delta\tau = 17 \cdot 0.1 \cdot 10 = 17$ ps.

### 4.2 Polarization Mode Dispersion (PMD)

Real fibers have slight birefringence due to:
- Geometric imperfections
- Mechanical stress
- Bends and twists

**Fast and slow polarization axes** propagate at slightly different speeds. **DGD (differential group delay)** causes **PMD** — the output polarization state becomes wavelength-dependent:

$$\text{PMD} = D_{\rm PMD}\sqrt{L} \quad \text{[ps/\sqrt{km}]}$$

For SMF-28: $D_{\rm PMD} \approx 0.1$ ps/√km.

**Impact on QKD:** PMD causes the polarization state to change in an unpredictable wavelength-dependent way over long fibers. Must be actively compensated in polarization-encoded QKD.

### 4.3 Dispersion Management

**Dispersion-shifted fiber (DSF):** $\lambda_{\rm ZD}$ shifted to 1550 nm. But FWM crosstalk is severe at $\lambda_{\rm ZD}$ — bad for WDM.

**Nonzero dispersion-shifted fiber (NZDSF):** $\lambda_{\rm ZD}$ slightly outside 1550 nm — reduces FWM while maintaining low dispersion.

**Dispersion-compensating fiber (DCF):** $D < 0$ (large negative) — placed in transmission spans to cancel accumulated dispersion.

---

## 5. Fiber Birefringence and Polarization-Maintaining Fiber

**Polarization-maintaining fiber (PMF):** Intentionally large birefringence prevents polarization mode coupling.

Types:
- **Panda fiber:** Stress rods on either side of core
- **Bow-tie fiber:** Different stress geometry
- **Elliptical-core fiber:** Geometric birefringence

**Beat length:** $L_B = \lambda/B$ where $B = |n_{\rm slow} - n_{\rm fast}|$.
For PMF: $B \approx 10^{-4}$, $L_B \approx$ 1–5 mm at 1550 nm.

**Use in quantum photonics:**
- PMF connects SPDC sources to experiments without polarization drift
- Fiber polarization beam splitters (PBS) made from PMF
- Sagnac loop sources use PMF for phase-stable operation

---

## 6. Specialty Fibers

### 6.1 Photonic Crystal Fiber (PCF)

Array of air holes running the length of the fiber. Two types:

**Index-guiding PCF:** Solid core, air holes lower effective cladding index.
- Very small core → high nonlinearity ($\gamma \approx 10$–100 W⁻¹km⁻¹ vs 1.3 W⁻¹km⁻¹ for SMF)
- Engineered dispersion: zero dispersion at visible wavelengths
- **Applications:** Supercontinuum generation, FWM photon-pair sources in visible/NIR

**Photonic bandgap fiber (hollow-core PCF):** Guidance by photonic bandgap.
- Light guided in **air core** → near-zero nonlinearity, very low latency
- Ultra-low loss possible in principle
- Applications: high-power delivery, gas-phase nonlinear optics, low-latency quantum networks

### 6.2 Few-Mode Fiber (FMF)

Supports 2–10 spatial modes. Used for:
- Orbital angular momentum (OAM) encoding
- Space-division multiplexing

**OAM states** as qudit basis for higher-dimensional quantum information encoding.

### 6.3 Multi-Core Fiber (MCF)

Multiple fiber cores in one cladding. Allows parallel transmission of multiple quantum channels in one physical fiber.

---

## 7. Fiber Coupling

**Coupling efficiency** from free-space Gaussian beam to SMF:
$$\eta = \frac{4}{\left(\frac{w_\text{beam}}{w_\text{fiber}} + \frac{w_\text{fiber}}{w_\text{beam}}\right)^2}$$

At optimal mode-matching: $\eta = 1$ (theoretical). Practical values: 70–90% with good optics.

**Fiber-to-fiber splice loss:** < 0.01 dB for fusion splicing.

---

## 8. Fiber Quantum Transmission Records

| Year | Distance | Protocol | Group |
|------|---------|---------|-------|
| 2007 | 200 km | DV-QKD | Toshiba |
| 2018 | 421 km | TF-QKD | Cambridge/Toshiba |
| 2021 | 605 km | TF-QKD | USTC |
| 2023 | 1000 km | TF-QKD | NTT/Toshiba |

The 1000 km record uses **twin-field QKD** which can beat the repeaterless bound — see [[19 - Quantum Key Distribution]].

---

## References

1. G.P. Agrawal, *Nonlinear Fiber Optics*, 6th ed., Academic Press (2019)
2. J.M. Senior, *Optical Fiber Communications*, 3rd ed., Pearson (2009)
3. P.St.J. Russell, "Photonic Crystal Fibers," *Science* **299**, 358 (2003)
4. B. Korzh et al., "Provably secure and practical quantum key distribution over 307 km optical fibre," *Nat. Photon.* **9**, 163 (2015)

---

**Prev:** [[08 - Nonlinear Optics]] | **Next:** [[10 - Integrated Photonics and PICs]]
