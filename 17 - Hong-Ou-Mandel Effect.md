17th May '26

Tags: [[quantum]] [[photonics]]

# 17 — Hong-Ou-Mandel Effect

> **Why this matters:** The Hong-Ou-Mandel (HOM) effect is the most fundamental two-photon quantum interference phenomenon. It is the test for photon indistinguishability, the mechanism behind linear optical Bell measurements, and the essential ingredient in quantum teleportation, quantum repeaters, and linear optical quantum computing. A high-visibility HOM dip is the gold-standard proof of a high-quality single-photon source.

**Part of:** [[00 - Index]] | **Prev:** [[16 - Entanglement and Bell States]] | **Next:** [[18 - Single Photon Sources]]

---

## 0. Foundation First

The Hong-Ou-Mandel effect is the first two-photon experiment to internalize. It asks what happens when two photons reach opposite inputs of a balanced beam splitter and there is no physical label by which they can be told apart.

There are two coincidence histories:
- both photons transmit
- both photons reflect

For indistinguishable photons these are probability amplitudes for the same outcome, so they interfere. At a balanced beam splitter the coincidence amplitudes cancel and both photons leave together.

**Relatable example:** If two routes lead to an outcome and no measurement can tell which route occurred, quantum mechanics adds amplitudes before probabilities. HOM is that rule made visible in a coincidence counter.

The dip is useful because distinguishability leaks in through timing, spectrum, polarization, spatial mode, or dephasing. The experiment turns "are these photons really identical for interference?" into a measurable visibility.

**Common confusion:** HOM bunching is not ordinary particles choosing the same exit because they attract. It is destructive interference of the one-photon-per-output amplitudes.

**Foundation checkpoint:** Explain why delaying one photon removes the HOM dip.

---

## 1. The Experiment

**Hong, Ou & Mandel (1987):** Two photons produced by SPDC arrive simultaneously at a 50:50 beam splitter, one photon per input port.

**Classical expectation:** Each photon independently has a 50% chance of transmitting and 50% reflecting → 50% chance of coincident detection.

**Quantum result:** When the photons are **indistinguishable**, both photons always exit together from the **same port** → **zero coincidences**.

This is the **HOM dip** — coincidence rate drops to zero at zero time delay.

---

## 2. Theoretical Derivation

### 2.1 Beam Splitter Unitary

A 50:50 beam splitter with input modes $\hat{a}$ (port 1) and $\hat{b}$ (port 2), output modes $\hat{c}$ and $\hat{d}$:

$$\hat{c}^\dagger = \frac{\hat{a}^\dagger + \hat{b}^\dagger}{\sqrt{2}}, \quad \hat{d}^\dagger = \frac{\hat{a}^\dagger - \hat{b}^\dagger}{\sqrt{2}}$$

or equivalently:
$$\hat{a}^\dagger \to \frac{\hat{c}^\dagger + \hat{d}^\dagger}{\sqrt{2}}, \quad \hat{b}^\dagger \to \frac{\hat{c}^\dagger - \hat{d}^\dagger}{\sqrt{2}}$$

### 2.2 Input State

Two photons entering one per port:
$$|1,1\rangle_{ab} = \hat{a}^\dagger\hat{b}^\dagger|{\rm vac}\rangle$$

### 2.3 Output State

$$\hat{a}^\dagger\hat{b}^\dagger|{\rm vac}\rangle \xrightarrow{\rm BS} \frac{1}{2}(\hat{c}^\dagger + \hat{d}^\dagger)(\hat{c}^\dagger - \hat{d}^\dagger)|{\rm vac}\rangle$$

$$= \frac{1}{2}(\hat{c}^{\dagger 2} - \hat{c}^\dagger\hat{d}^\dagger + \hat{d}^\dagger\hat{c}^\dagger - \hat{d}^{\dagger 2})|{\rm vac}\rangle$$

Since bosons: $[\hat{c}^\dagger, \hat{d}^\dagger] = 0$ → middle two terms cancel:

$$= \frac{1}{2}(\hat{c}^{\dagger 2} - \hat{d}^{\dagger 2})|{\rm vac}\rangle = \frac{|2,0\rangle_{cd} - |0,2\rangle_{cd}}{\sqrt{2}}$$

**Result:** The output is a superposition of "both photons in $c$" and "both photons in $d$" — never one in each! The probability of coincident detection:

$$P_{\rm coinc} = |\langle 1_c 1_d|\psi_{\rm out}\rangle|^2 = 0$$

### 2.4 Physical Interpretation

The amplitude for "both transmit" ($T \cdot T = +1/2$) and the amplitude for "both reflect" (each reflection adds a phase $i$, so $iR \cdot iR = -1/2$) are **equal in magnitude but opposite in sign** — they perfectly cancel. This is a purely quantum, bosonic interference effect.

**For fermions** (or distinguishable particles): the $-$ sign would become $+$, and the two amplitudes would add instead of cancel → always one per output port.

---

## 3. Partial Distinguishability

If the two photons are not perfectly identical — different frequencies, bandwidths, timing, or polarization — the HOM dip is reduced.

**Overlap (indistinguishability):**
$$\mathcal{M} = |\langle\psi_1|\psi_2\rangle|^2$$

**Coincidence probability:**
$$P_{\rm coinc}(\Delta t) = \frac{1}{2}(1 - \mathcal{M} \cdot f(\Delta t))$$

where $f(\Delta t)$ is a function that drops from 1 to 0 as the relative time delay $|\Delta t|$ increases, over the coherence time $\tau_c$.

**HOM visibility:**
$$V_{\rm HOM} = \frac{P_{\rm coinc}(\infty) - P_{\rm coinc}(0)}{P_{\rm coinc}(\infty)} = \mathcal{M}$$

For perfectly indistinguishable photons ($\mathcal{M} = 1$): $V = 1$ (100% dip).

**HOM dip shape:**
- For transform-limited Gaussian pulses: Gaussian dip, width $\propto$ pulse duration
- For exponentially decaying photons (from atoms/QDs): exponential dip on one side
- **Original HBT dip width** (1987): ~$100\ \mu$m path difference ($\sim 300$ fs)

---

## 4. Measuring Photon Indistinguishability

The HOM visibility is the standard measure of **photon indistinguishability** in quantum photonics.

**Sources of distinguishability:**
1. **Frequency mismatch:** Photons from different sources at different frequencies
2. **Bandwidth mismatch:** Different spectral widths (joint spectral amplitude — see [[08 - Nonlinear Optics]])
3. **Timing jitter:** Random emission times in QD sources
4. **Polarization mismatch:** Residual polarization errors
5. **Pure dephasing** in solid-state emitters: reduces coherence time $T_2 < 2T_1$

**Relation to coherence:** For a photon from a two-level emitter:
$$V_{\rm HOM} = \frac{T_2}{2T_1} = \frac{1}{1 + 2T_1/T_2^*}$$

where $T_1$ = radiative lifetime, $T_2$ = total dephasing time, $T_2^* = $ pure dephasing time.

**Transform-limited photon:** $T_2 = 2T_1$ (zero pure dephasing) → $V_{\rm HOM} = 1$.

**State-of-the-art indistinguishabilities:**
- InGaAs QD in cavity (2021, Tomm et al.): $V = 99.5\%$
- InAs QD in photonic crystal (2022): $V = 97\%$ from different QDs
- Trapped ion photons: $V \sim 80\%$ (limited by inhomogeneous broadening)

---

## 5. Bell State Measurement

**Bell state measurement (BSM)** — essential for quantum teleportation and quantum repeaters — is performed using HOM interference at a beam splitter:

The four Bell states evolve differently through a BS:
- $|\Phi^\pm\rangle = (|HH\rangle \pm |VV\rangle)/\sqrt{2}$: **bunching** in both modes → both photons exit same port with same polarization
- $|\Psi^-\rangle = (|HV\rangle - |VH\rangle)/\sqrt{2}$: **antibunching** → one per port, different polarizations → detectable by coincidences after PBS
- $|\Psi^+\rangle = (|HV\rangle + |VH\rangle)/\sqrt{2}$: bunching → both exit same port with different polarizations

**Linear optics BSM:** With a BS + two polarization-sensitive detectors, only $|\Psi^-\rangle$ and $|\Psi^+\rangle$ can be **unambiguously distinguished** — maximum 50% Bell state discrimination efficiency with linear optics.

**KLM enhancement** (see [[20 - Linear Optical Quantum Computing]]): With ancilla photons and post-selection, near-unit BSM efficiency is achievable in principle.

---

## 6. HOM in Integrated Photonics

**On-chip HOM experiments** (Silverstone et al., Bristol, 2014):
- Two photon-pair sources in silicon waveguides
- On-chip 50:50 directional coupler
- **Visibility:** $>93\%$ for silicon FWM sources
- Proves feasibility of large-scale photonic quantum computing

**Challenges for on-chip HOM:**
1. **Loss:** Waveguide absorption and coupling loss reduces coincidence rate
2. **Spectral mismatch:** FWM spectrum must match between sources
3. **Phase stability:** Path length differences cause phase drift → needs active stabilization or common-path design

**Frequency mismatch solutions:**
- Quantum frequency conversion (QFC): Convert photon wavelength using nonlinear optics while preserving quantum state
- Spectral filtering (reduces brightness but improves overlap)
- Cavity enhancement of single photon sources for spectral narrowing

---

## 7. HOM Dip Width and Coherence

**Single-frequency photons** (Lorentzian spectrum, width $\delta\omega$):
$$P_{\rm coinc}(\Delta t) = \frac{1}{2}(1 - e^{-\delta\omega|\Delta t|})$$

**Pulsed photons** (Gaussian pulse, duration $\sigma_t$):
$$P_{\rm coinc}(\Delta t) = \frac{1}{2}\left(1 - e^{-\Delta t^2/(2\sigma_t^2)}\right)$$

The HOM dip width gives the **coherence length/time** of the photons.

**Applications of HOM timing:**
- Sub-picosecond timing in quantum repeaters
- Clock synchronization between quantum nodes
- Measuring the coherence time of QD photons

---

## References

1. C.K. Hong, Z.Y. Ou & L. Mandel, "Measurement of subpicosecond time intervals between two photons by interference," *PRL* **59**, 2044 (1987) — **Original HOM paper**
2. J.W. Silverstone et al., "On-chip quantum interference between silicon photon-pair sources," *Nat. Photon.* **8**, 104 (2014)
3. A. Brańczyk, "Hong-Ou-Mandel Interference," arXiv:1711.00080 (2017) — excellent review
4. N. Tomm et al., "A bright and fast source of coherent single photons," *Nat. Nanotechnol.* **16**, 399 (2021)
5. Tutorial: "Two-photon interference and the Hong-Ou-Mandel effect," *Photoniques* (2024)

---

**Prev:** [[16 - Entanglement and Bell States]] | **Next:** [[18 - Single Photon Sources]]
