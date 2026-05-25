17th May '26

Tags: [[quantum]] [[photonics]]

# 06 — Absorption, Emission and Einstein Coefficients

> **Why this matters:** Einstein's A and B coefficients are the microscopic foundation of laser physics. Spontaneous emission is what makes single photons — the key resource in all quantum photonics. Understanding stimulated emission is the key to understanding lasers and optical amplifiers. Rate equations describe population dynamics in any gain medium.

**Part of:** [[00 - Index]] | **Prev:** [[05 - Coherence and Interference]] | **Next:** [[07 - Laser Physics]]

---

## 0. Foundation First

Light and matter exchange energy only when the field and the material transition fit each other. A two-level atom is the cleanest first model: it has a lower state, a higher state, and an energy gap that selects a resonant photon frequency.

There are three distinct events:
- **absorption:** light lifts the atom upward
- **spontaneous emission:** an excited atom decays without an incoming trigger photon
- **stimulated emission:** an incoming field encourages an excited atom to emit into the same optical mode

**Relatable example:** Absorption is like paying exactly the elevator fare to go up one floor. Spontaneous emission is the passenger eventually coming down on their own. Stimulated emission is a passing crowd making the exit happen into the same flow, which is why amplification can become coherent.

This note is the bridge from "light as a field" to "light made and amplified by materials." Lasers need stimulated emission, and single-photon sources often start from controlled spontaneous emission.

**Common confusion:** Spontaneous does not mean "uncaused." It means there is no classical drive photon selecting the emission event; the quantum electromagnetic environment still matters.

**Foundation checkpoint:** Explain why a two-level system driven only by light cannot maintain a useful population inversion.

---

## 1. Two-Level Atom Model

A simple atom with two energy levels: ground state $|g\rangle$ (energy $E_1$) and excited state $|e\rangle$ (energy $E_2$).

**Resonance frequency:** $\omega_0 = (E_2 - E_1)/\hbar$

Three fundamental processes connect light and atoms:

---

## 2. Einstein's Three Processes (1917)

### 2.1 Absorption

An atom in $|g\rangle$ absorbs a photon of energy $\hbar\omega_0$ and jumps to $|e\rangle$.

**Rate:** $W_{12} = B_{12} \rho(\omega_0)$

where $\rho(\omega_0)$ is the energy density of the radiation field at $\omega_0$.

### 2.2 Spontaneous Emission

An atom in $|e\rangle$ spontaneously emits a photon and decays to $|g\rangle$, **without any triggering photon.**

**Rate:** $W_{21}^{\rm sp} = A_{21}$

The spontaneous emission rate $A_{21}$ (in s⁻¹) is an intrinsic property of the transition. The **spontaneous emission lifetime:**
$$\tau_{\rm sp} = \frac{1}{A_{21}}$$

**Origin of spontaneous emission:** In quantum electrodynamics, the vacuum fluctuations of the electromagnetic field stimulate the decay. This is why spontaneous emission cannot be turned off classically — it is fundamentally quantum mechanical.

**Key for single-photon sources:** The photon emitted is sent into a random direction in a random polarization and at a random time within the lifetime distribution. Engineering the photon to be useful requires cavity QED — see [[26 - Cavity QED]].

### 2.3 Stimulated Emission

An atom in $|e\rangle$ is triggered by an incoming photon to emit a second photon **identical** to the first (same frequency, phase, direction, polarization).

**Rate:** $W_{21}^{\rm st} = B_{21} \rho(\omega_0)$

This is the process amplifies light — the basis of the laser. The emitted photon is **coherent** with the stimulating photon.

---

## 3. Relations Between Einstein Coefficients

At **thermal equilibrium**, the ratio of populations follows Boltzmann statistics:
$$\frac{N_2}{N_1} = \frac{g_2}{g_1}e^{-\hbar\omega_0/k_BT}$$

Also, the field energy density must be the Planck distribution:
$$\rho(\omega) = \frac{\hbar\omega^3}{\pi^2 c^3}\frac{1}{e^{\hbar\omega/k_BT}-1}$$

Requiring that the rate equation $N_1 B_{12}\rho = N_2(A_{21} + B_{21}\rho)$ is consistent with both Boltzmann and Planck gives:

$$\boxed{B_{12} = \frac{g_2}{g_1}B_{21}}$$
$$\boxed{A_{21} = \frac{\hbar\omega_0^3}{\pi^2 c^3}B_{21}}$$

For non-degenerate levels ($g_1 = g_2 = 1$): $B_{12} = B_{21}$.

**Critical insight:** $A_{21}/B_{21} \propto \omega^3$. At high frequencies (visible/IR), spontaneous emission dominates. At low frequencies (microwave), stimulated emission dominates — which is why masers (microwave) came before lasers (optical).

---

## 4. Transition Dipole Matrix Element

The Einstein B coefficient relates to the quantum mechanical **transition dipole moment:**

$$B_{21} = \frac{\pi e^2}{3\varepsilon_0 \hbar^2}|\langle g|\mathbf{r}|e\rangle|^2 = \frac{\pi}{3\varepsilon_0\hbar^2}|\mu_{12}|^2$$

where $\mu_{12} = e\langle g|\mathbf{r}|e\rangle$ is the electric dipole matrix element.

And the spontaneous emission rate:
$$A_{21} = \frac{\omega_0^3 |\mu_{12}|^2}{3\pi\varepsilon_0\hbar c^3}$$

This derivation gives Fermi's Golden Rule for spontaneous emission:
$$A_{21} = \frac{e^2\omega_0^3|\langle g|\mathbf{r}|e\rangle|^2}{3\pi\varepsilon_0\hbar c^3 m_e^2}$$

**Selection rules** determine which transitions are allowed:
- Electric dipole: $\Delta l = \pm 1$, $\Delta m = 0, \pm 1$, $\Delta s = 0$
- Forbidden transitions can proceed via magnetic dipole or electric quadrupole, but much more slowly

---

## 5. Rate Equations

For a two-level system with total population $N = N_1 + N_2$:

$$\frac{dN_2}{dt} = N_1 B_{12}\rho - N_2 B_{21}\rho - N_2 A_{21} = -\frac{dN_1}{dt}$$

**Steady-state population inversion?** For a 2-level system in a radiation field, the maximum achievable is $N_2/N_1 \leq 1$ — you cannot achieve population inversion with just two levels. This is why real lasers use 3- or 4-level schemes.

### 5.1 Three-Level System

Example: Ruby laser.
- Level 1: ground state
- Level 2: metastable upper laser level (long lifetime)
- Level 3: pump band (fast decay to level 2)

Rate equations:
$$\frac{dN_2}{dt} = W_{13}N_1 - \frac{N_2}{\tau_{21}} - \sigma_e \frac{I}{h\nu}(N_2 - N_1)$$

Threshold requires $N_2 > N_1$ — must pump more than half the population.

### 5.2 Four-Level System

Example: Nd:YAG, Er-doped fiber.
- Level 1: ground state
- Level 2: lower laser level (quickly depopulated → nearly empty)
- Level 3: upper laser level
- Level 4: pump band

Since level 2 is nearly empty, inversion $N_3 > N_2 \approx 0$ is achieved immediately at any pump level above threshold. 4-level systems have lower lasing threshold — see [[07 - Laser Physics]].

---

## 6. Homogeneous vs Inhomogeneous Broadening

Real atomic transitions are not perfectly monochromatic:

**Homogeneous broadening:** Every atom has the same broadened lineshape.
- Natural linewidth: $\Delta\nu_N = A_{21}/(2\pi) = 1/(2\pi\tau_{\rm sp})$ (Lorentzian profile)
- Pressure broadening (collisions): additional Lorentzian contribution
- Total Lorentzian FWHM: $\Delta\nu_{\rm hom} = (A_{21} + 2/T_2^*)/(2\pi)$

**Inhomogeneous broadening:** Different atoms have different center frequencies (Gaussian profile).
- Doppler broadening (gas): $\Delta\nu_D = (\nu_0/c)\sqrt{8k_BT\ln 2/m}$
- Crystal field broadening (solid-state): different local environments
- **Spectral diffusion** in quantum dots and defect centers — a major challenge for single-photon indistinguishability

**Combined lineshape:** Voigt profile (convolution of Lorentzian and Gaussian).

For quantum photonics: inhomogeneous broadening must be overcome for indistinguishable photon emission — see [[18 - Single Photon Sources]] and [[22 - Photonic Quantum Memory]].

---

## 7. Cross-Sections and Beer-Lambert Law

**Stimulated emission/absorption cross-section:**
$$\sigma(\nu) = \frac{A_{21}c^2}{8\pi\nu^2 n^2}g(\nu)$$

where $g(\nu)$ is the normalized lineshape function.

**Beer-Lambert law** for absorption:
$$\frac{dI}{dz} = -\sigma N_1 I \quad \Rightarrow \quad I(z) = I_0 e^{-\alpha z}$$

**Absorption coefficient:** $\alpha = \sigma N_1$

**Gain coefficient** (with population inversion $\Delta N = N_2 - N_1 > 0$):
$$g = \sigma \Delta N$$

$$\frac{dI}{dz} = gI$$

---

## References

1. A. Einstein, "Zur Quantentheorie der Strahlung," *Phys. Z.* **18**, 121 (1917)
2. A.E. Siegman, *Lasers*, University Science Books (1986)
3. O. Svelto, *Principles of Lasers*, 5th ed., Springer (2010)
4. M.O. Scully & M.S. Zubairy, *Quantum Optics*, Cambridge (1997)

---

**Prev:** [[05 - Coherence and Interference]] | **Next:** [[07 - Laser Physics]]
