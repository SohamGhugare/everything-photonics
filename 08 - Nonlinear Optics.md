17th May '26

Tags: [[quantum]] [[photonics]]

# 08 — Nonlinear Optics

> **Why this matters:** Nonlinear optics is the engine of quantum photonics. Spontaneous parametric down-conversion (SPDC) is the most widely used source of entangled photon pairs and heralded single photons. Optical parametric amplifiers (OPAs) generate squeezed light. Four-wave mixing (FWM) generates photon pairs in fiber and silicon photonics. These are the primary tools for creating quantum optical states.

**Part of:** [[00 - Index]] | **Prev:** [[07 - Laser Physics]] | **Next:** [[09 - Optical Fibers and Waveguides]]

---

## 0. Foundation First

Linear optics assumes the material response scales proportionally with field strength. Nonlinear optics begins when a strong field drives the material hard enough that its polarization mixes field amplitudes together.

The intuition is **frequency mixing**:
- two equal frequencies can combine into a second harmonic
- one pump photon can split into a signal-idler pair in down-conversion
- two pump photons can seed a signal-idler pair in four-wave mixing

**Relatable example:** A perfectly linear spring returns only the frequency you drive into it. A nonlinear spring generates harmonics and mixed tones. A nonlinear optical medium does the same kind of mixing with electromagnetic fields.

For quantum photonics, the important leap is that "mixing" can create quantum resources:
- SPDC produces correlated photon pairs
- parametric amplification produces squeezing
- integrated four-wave mixing produces pairs where $\chi^{(2)}$ is unavailable

**Common confusion:** Energy conservation alone is not enough. Phase matching decides whether microscopic contributions add coherently along the device or cancel out.

**Foundation checkpoint:** Explain why down-converted signal and idler photons are born correlated even before writing their joint state.

---

## 1. Nonlinear Polarization

In linear optics: $\mathbf{P} = \varepsilon_0 \chi^{(1)} \mathbf{E}$

In a **nonlinear medium**, the polarization has higher-order terms:

$$\mathbf{P} = \varepsilon_0\left[\chi^{(1)}\mathbf{E} + \chi^{(2)}\mathbf{E}\mathbf{E} + \chi^{(3)}\mathbf{E}\mathbf{E}\mathbf{E} + \ldots\right]$$

- $\chi^{(1)}$: linear susceptibility (refractive index, absorption)
- $\chi^{(2)}$: second-order — requires non-centrosymmetric crystal (SHG, PDC, OPA)
- $\chi^{(3)}$: third-order — present in all materials (Kerr effect, FWM, Raman)

**Key point:** $\chi^{(2)} = 0$ for centrosymmetric materials (silicon, glass). This is why **χ⁽²⁾ processes** require special crystals (BBO, KTP, LiNbO₃, PPLN). Silicon uses $\chi^{(3)}$ processes instead.

---

## 2. Second Harmonic Generation (SHG)

**Process:** $\omega + \omega \rightarrow 2\omega$

Two photons of frequency $\omega$ combine to produce one photon at $2\omega$.

**Phase matching condition:**
$$\Delta k = k_{2\omega} - 2k_\omega = \frac{2\omega}{c}[n(2\omega) - n(\omega)] = 0$$

Since materials normally have normal dispersion ($n(2\omega) > n(\omega)$), phase matching requires:
- **Birefringent phase matching:** use extraordinary/ordinary refractive indices
- **Quasi-phase matching (QPM):** periodically poled crystal, domain period $\Lambda = 2\pi/\Delta k$

**Conversion efficiency** (for a plane wave, $L$ = crystal length):
$$\eta_{\rm SHG} = \frac{P_{2\omega}}{P_\omega} \propto \frac{(d_{\rm eff} L)^2 P_\omega}{A_{\rm eff}} \text{sinc}^2(\Delta kL/2)$$

**Key materials for SHG:**
- **BBO** ($\beta$-BaB₂O₄): 189 nm – 3.5 μm, $d_{\rm eff} \sim 2$ pm/V
- **PPLN** (periodically poled LiNbO₃): very high $d_{\rm eff} \sim 14$ pm/V, QPM at 1064→532 nm, 1550→775 nm
- **KTP** (KTiOPO₄): 350 nm – 4.5 μm

---

## 3. Spontaneous Parametric Down-Conversion (SPDC)

**The most important process in quantum photonics.**

**Process:** A pump photon at $\omega_p$ spontaneously splits into two lower-energy photons:
$$\omega_p = \omega_s + \omega_i \quad \text{(signal + idler)}$$
$$\mathbf{k}_p = \mathbf{k}_s + \mathbf{k}_i \quad \text{(phase matching / momentum conservation)}$$

The signal and idler are created **simultaneously** and are **quantum entangled** in multiple degrees of freedom: time-energy, polarization, momentum.

### 3.1 Types of Phase Matching

**Type-I:** Signal and idler have the same polarization (both ordinary or both extraordinary)
- $e \rightarrow o + o$ or $o \rightarrow e + e$

**Type-II:** Signal and idler have orthogonal polarizations
- $e \rightarrow o + e$ or $o \rightarrow e + o$
- Directly produces **polarization-entangled pairs** at the crystal output

### 3.2 SPDC State (Low Gain)

In the low-gain regime (most quantum optics experiments), the output state is approximately:

$$|\psi\rangle \approx |{\rm vac}\rangle + \eta \int d\omega_s d\omega_i \, f(\omega_s, \omega_i) \hat{a}_s^\dagger(\omega_s)\hat{a}_i^\dagger(\omega_i)|{\rm vac}\rangle + O(\eta^2)$$

where $f(\omega_s, \omega_i)$ is the **joint spectral amplitude (JSA)**.

**Entanglement in frequency:** The JSA is generally correlated — knowing signal frequency determines idler frequency (energy conservation). This spectral correlation reduces single-photon purity.

**Spectrally pure photons:** For heralded single photons with high indistinguishability, the JSA must be **factorable**: $f(\omega_s, \omega_i) = \phi_s(\omega_s)\phi_i(\omega_i)$. Achieved by:
- Group velocity matching conditions
- Appropriate pump bandwidth
- Crystal geometry selection

### 3.3 Key SPDC Sources for Quantum Photonics

**Bulk crystal sources:**
- BBO (Type-II) at 405 nm pump → 810 nm pairs: used in polarization entanglement, Bell tests
- PPLN at 775 nm pump → 1550 nm pairs: telecom-wavelength pairs

**Waveguide sources:**
- PPLN waveguide: brightness $10^8$–$10^9$ pairs/(s·mW·GHz)
- KTP waveguide: telecom-band pairs
- **Periodically poled KTP (PPKTP):** Very popular for high-brightness polarization-entangled sources

**Comparison:**
| Source | Brightness | Purity | Collection |
|--------|-----------|--------|-----------|
| Bulk crystal | Low | Moderate | Free space |
| Waveguide | High | Can be spectrally pure | Fiber-coupled |
| Integrated chip | Very high | Engineering challenge | On-chip |

**Record brightness** (2023): ~10⁹ pairs/(s·mW) in PPLN waveguide with spectral purity >0.99.

---

## 4. Optical Parametric Amplification (OPA)

**Process:** Pump amplifies signal, simultaneously generating idler:
$$\omega_p = \omega_s + \omega_i$$

At high gain, both signal and idler are amplified coherently. An OPA in a cavity = **OPO (Optical Parametric Oscillator)**.

**Below threshold (OPA):** Generates **squeezed vacuum** — see [[14 - Coherent and Squeezed States]].

**Above threshold (OPO):** Outputs coherent signal + idler beams.

**Parametric gain:**
$$G = \cosh^2(g_0 L), \quad g_0 = \sqrt{\kappa^2 - (\Delta k/2)^2}$$

where $\kappa \propto \chi^{(2)}E_p$.

**Squeezed light generation:** OPA with pump at $2\omega$ squeezes the vacuum at $\omega$:

$$\hat{X}_1 = e^{-r}X_1^{(0)}, \quad \hat{X}_2 = e^{+r}X_2^{(0)}$$

Squeezing parameter $r$: achievable values up to $r \approx 1.7$ (15 dB below vacuum noise) in experiments as of 2023.

---

## 5. Four-Wave Mixing (FWM)

**Third-order process:** Two pump photons combine to generate signal and idler:
$$\omega_s + \omega_i = 2\omega_p \quad \text{(degenerate FWM)}$$
$$\omega_1 + \omega_2 = \omega_3 + \omega_4 \quad \text{(non-degenerate FWM)}$$

**Phase matching:** $\Delta k = k_3 + k_4 - k_1 - k_2 = 0$

FWM is **the quantum photon-pair generation mechanism in silicon photonics and optical fiber**, since these materials have $\chi^{(2)} = 0$ but $\chi^{(3)} \neq 0$.

### 5.1 FWM in Optical Fiber

- **Photonic crystal fiber (PCF):** Engineered dispersion for phase matching across broad bandwidths
- **Standard SMF:** Spontaneous FWM generates telecom-band photon pairs
- **Photon pair rates:** ~$10^6$/s/mW at telecom wavelengths in PCF sources

### 5.2 FWM in Silicon Photonics

- **Microring resonators:** FWM enhanced by high Q-factor
- **Photonic wire waveguides:** Phase matching via waveguide dispersion engineering
- Key advantage: **CMOS compatibility** — integrable with electronics

See [[11 - Silicon Photonics]] for integrated FWM sources.

---

## 6. Kerr Effect and Optical Solitons

**Kerr effect ($\chi^{(3)}$):** Intensity-dependent refractive index:
$$n = n_0 + n_2 I$$

where $n_2$ is the nonlinear refractive index coefficient (m²/W).

For silica fiber: $n_2 \approx 2.6 \times 10^{-20}$ m²/W.

**Self-phase modulation (SPM):** A pulse modulates its own phase as it propagates, causing spectral broadening.

**Cross-phase modulation (XPM):** One beam modulates the phase of another.

**Nonlinear phase shift:**
$$\phi_{\rm NL} = \gamma P L_{\rm eff}, \quad \gamma = \frac{n_2 \omega}{c A_{\rm eff}}$$

**Optical solitons:** In anomalous dispersion regime, SPM balances GVD → pulse propagates without distortion:

$$i\frac{\partial A}{\partial z} = \frac{\beta_2}{2}\frac{\partial^2 A}{\partial t^2} - \gamma|A|^2 A$$

(Nonlinear Schrödinger Equation — NLSE)

Soliton condition: $N^2 = \gamma P_0 T_0^2/|\beta_2| = 1$ for fundamental soliton.

---

## 7. Quasi-Phase Matching and PPLN

**Periodic poling:** Alternating ferroelectric domains in LiNbO₃ (period $\Lambda$) reverses the sign of $\chi^{(2)}$ every half period, compensating phase mismatch:

$$\Delta k_{\rm QPM} = k_p - k_s - k_i - \frac{2\pi}{\Lambda} = 0$$

**Advantages over birefringent PM:**
- Can access highest $d_{33}$ coefficient (not accessible in birefringent PM)
- Flexible wavelength selection via $\Lambda$ choice
- Temperature tuning for fine adjustment

**PPLN performance:**
- $d_{\rm eff} \approx 14–17$ pm/V (vs ~2 pm/V for birefringent BBO)
- QPM period $\Lambda \approx 18–20$ μm for 1064→532 nm, $\Lambda \approx 19$ μm for 775→1550 nm

---

## 8. Stimulated Raman Scattering

An incident photon ($\omega_p$) excites a molecular vibration and re-emits at lower frequency (Stokes: $\omega_S = \omega_p - \Omega_v$) or higher frequency (anti-Stokes: $\omega_{aS} = \omega_p + \Omega_v$).

**Problem for quantum photonics:** Raman scattering in optical fibers generates noise photons that contaminate quantum signals, especially when pump and signal are in the same fiber. Solutions:
- Separate pump and signal in different fibers
- Cooling fiber to reduce thermal Raman photons
- Choosing wavelengths in Raman-quiet windows

---

## References

1. R.W. Boyd, *Nonlinear Optics*, 4th ed., Academic Press (2020)
2. P.G. Kwiat et al., "New High-Intensity Source of Polarization-Entangled Photon Pairs," *Phys. Rev. Lett.* **75**, 4337 (1995)
3. M. Fiorentino et al., "Fiber-source of polarization-entangled photon pairs," *Opt. Express* **13**, 5572 (2005)
4. V. Ansari et al., "Heralded generation of high-purity ultrashort single photons in programmable temporal-spectral modes," *Optica* **5**, 1229 (2018)
5. F. Lenzini et al., "Integrated photonics on a 2 μm platform for parametric frequency conversion," *APL Photonics* **3**, 080  (2018)

---

**Prev:** [[07 - Laser Physics]] | **Next:** [[09 - Optical Fibers and Waveguides]]
