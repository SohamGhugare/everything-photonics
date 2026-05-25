17th May '26

Tags: [[quantum]] [[photonics]]

# 25 — Continuous Variable Quantum Information

> **Why this matters:** CV quantum information uses the continuous quadratures of the electromagnetic field (amplitude and phase) rather than discrete qubits. CV approaches achieve room-temperature operation, high-bandwidth processing, and deterministic entanglement generation. Xanadu's photonic quantum computers use CV (GKP codes). CV-QKD is commercially deployed. Understanding CV QI alongside the qubit picture gives a complete view of photonic quantum information.

**Part of:** [[00 - Index]] | **Prev:** [[24 - Quantum Sensing and Metrology]] | **Next:** [[26 - Cavity QED]]

---

## 0. Foundation First

Discrete-variable photonics often asks "which photon-number or qubit outcome occurred?" Continuous-variable photonics asks about field quadratures whose measurement outcomes vary continuously.

The intuition comes from the harmonic oscillator:
- one mode has two conjugate quadratures, like position and momentum
- coherent states are displaced vacuum-noise clouds
- squeezing reshapes those clouds
- homodyne detection reads a chosen quadrature using a phase reference

**Relatable example:** Photon counting is like counting coins in a jar. Homodyne measurement is closer to reading the position of a noisy pointer whose orientation depends on the phase reference you choose.

CV methods are powerful because Gaussian states, squeezers, beam splitters, and homodyne detectors fit optical hardware naturally. Universal computation still needs a non-Gaussian ingredient.

**Common confusion:** Continuous variables do not mean "classical variables." Quadratures are quantum observables with noncommuting noise constraints.

**Foundation checkpoint:** Explain why changing the local-oscillator phase changes which quadrature a homodyne detector measures.

---

## 1. CV vs. Qubit (DV) Comparison

| Feature | Discrete Variable (DV) | Continuous Variable (CV) |
|---------|----------------------|------------------------|
| Qubit basis | $\{|0\rangle, |1\rangle\}$ Fock states | Quadratures $\hat{x}, \hat{p}$ |
| Gates | Clifford + T | Gaussian + non-Gaussian |
| Entanglement | Bell pairs from SPDC | Two-mode squeezed vacuum from OPA |
| Measurement | Single-photon detection | Homodyne/heterodyne |
| Error model | Loss = erasure | Loss = Gaussian noise |
| Temperature | Often cryogenic detectors | Room temperature |
| Key protocols | BB84, KLM, MBQC | GG02 CV-QKD, GBS, GKP |

---

## 2. Quadrature Operators (CV Language)

The CV framework uses quadrature operators:

$$\hat{x} = \frac{\hat{a} + \hat{a}^\dagger}{\sqrt{2}}, \quad \hat{p} = \frac{\hat{a} - \hat{a}^\dagger}{i\sqrt{2}}$$

**Commutation:** $[\hat{x}, \hat{p}] = i$

**Uncertainty:** $\Delta x \cdot \Delta p \geq 1/2$

For vacuum (or coherent state): $\Delta x = \Delta p = 1/\sqrt{2}$ (shot noise units).

**Multimode system** with modes $k$: symplectic vector $\hat{\mathbf{r}} = (\hat{x}_1, \hat{p}_1, \hat{x}_2, \hat{p}_2, \ldots)^T$.

**Covariance matrix:**
$$\sigma_{ij} = \frac{1}{2}\langle\{\hat{r}_i - \langle\hat{r}_i\rangle, \hat{r}_j - \langle\hat{r}_j\rangle\}\rangle$$

A Gaussian state is completely characterized by its **displacement vector** $\mathbf{d} = \langle\hat{\mathbf{r}}\rangle$ and covariance matrix $\sigma$.

---

## 3. Gaussian States and Operations

### 3.1 Key Gaussian States

| State | Covariance matrix $\sigma$ |
|-------|--------------------------|
| Vacuum $|0\rangle$ | $I/2$ |
| Coherent $|\alpha\rangle$ | $I/2$ (displaced vacuum) |
| Squeezed vacuum $|r\rangle$ | $\text{diag}(e^{-2r}/2, e^{2r}/2)$ |
| Thermal $\bar{n}$ | $(\bar{n}+1/2)I$ |
| Two-mode squeezed (TMSV) | $\begin{pmatrix}V I & \sqrt{V^2-1}\sigma_z \\ \sqrt{V^2-1}\sigma_z & VI\end{pmatrix}$ |

where $V = \cosh 2r$.

### 3.2 Gaussian Operations (Gates)

All Gaussian operations are **symplectic transformations** on the covariance matrix:

$$\sigma \to S\sigma S^T + N$$

where $S$ is a symplectic matrix ($S\Omega S^T = \Omega$, $\Omega = \bigoplus_k \begin{pmatrix}0&1\\-1&0\end{pmatrix}$) and $N$ is noise.

**Key Gaussian gates:**

| Gate | Action | Physical |
|------|--------|---------|
| Displacement $\hat{D}(\alpha)$ | Shift $\mathbf{d} \to \mathbf{d} + \sqrt{2}\,\text{Re}[\alpha]$ | Drive field |
| Phase rotation $e^{i\phi\hat{n}}$ | Rotate $(x,p)$ by $\phi$ | Free evolution |
| Squeezing $\hat{S}(r)$ | $(x,p) \to (e^{-r}x, e^{r}p)$ | OPA below threshold |
| Beam splitter $\hat{U}_{\rm BS}(\theta)$ | Symplectic rotation between modes | Beam splitter |
| Two-mode squeezing | TMSV generation | OPA (non-degenerate) |

**Gaussian universality:** All Gaussian operations form the group $\text{Sp}(2n,\mathbb{R}) \ltimes \mathbb{R}^{2n}$. Gaussian operations alone **cannot** achieve universal quantum computing — they can be efficiently simulated classically (Bartlett-Sanders theorem).

**Non-Gaussian operations needed for universality:**
- Cubic phase gate $e^{is\hat{x}^3}$
- Photon-number-resolving measurement
- Photon addition/subtraction
- GKP state preparation

---

## 4. Homodyne and Heterodyne Detection

### 4.1 Homodyne Detection

**Setup:** Mix signal mode with a strong local oscillator (LO) at the same frequency on a 50:50 BS. Detect difference of photocurrents.

**Measurement:** Projects signal onto a quadrature eigenstate. Measures:

$$\hat{x}_\theta = \cos\theta\,\hat{x} + \sin\theta\,\hat{p} = \frac{e^{-i\theta}\hat{a} + e^{i\theta}\hat{a}^\dagger}{\sqrt{2}}$$

By varying the LO phase $\theta$, any quadrature can be measured.

**Shot noise:** $\Delta x_\theta^{\rm vac} = 1/\sqrt{2}$ — homodyne noise floor.

**Efficiency:** High-efficiency homodyne detection requires:
- Balanced detection (common-mode rejection of LO noise)
- Mode-matching between signal and LO: $\eta_{\rm overlap} \geq 99\%$
- High-quantum-efficiency photodiodes: $\eta_{\rm PD} \geq 99\%$ (achievable with Si/InGaAs at telecom)

### 4.2 Heterodyne Detection

**Setup:** Simultaneous measurement of both quadratures. Achieved by splitting the signal on a BS and measuring $\hat{x}$ and $\hat{p}$ on each output.

**Cost:** Adds one unit of vacuum noise ($+1/2$ to each quadrature) — the Heisenberg back-action.

**Measurement:** Projects onto coherent state $|\alpha\rangle$ → Husimi Q-function.

$$p(\alpha) = Q(\alpha) = \frac{1}{\pi}\langle\alpha|\hat{\rho}|\alpha\rangle$$

### 4.3 Quantum State Tomography (Wigner Function)

By performing homodyne measurements at many angles $\theta$, reconstruct the Wigner function via inverse Radon transform (optical tomography).

$$W(x,p) = \frac{1}{\pi}\int_{-\infty}^{\infty} \mathcal{R}_\theta(x')e^{2ix'(\cos\theta\, p - \sin\theta\, x)}dx'd\theta$$

where $\mathcal{R}_\theta(x')$ is the measured quadrature distribution at angle $\theta$.

---

## 5. CV Quantum Key Distribution (GG02)

**Grosshans & Grangier (2002):** First practical CV-QKD protocol.

### 5.1 Protocol

1. **State preparation:** Alice draws $(\alpha_x, \alpha_p) \sim \mathcal{N}(0, V_A)$ (Gaussian). Prepares coherent state $|\alpha_x + i\alpha_p\rangle$. Sends to Bob.
2. **Measurement:** Bob homodyne (measures one quadrature, sifting) or heterodyne (measures both, no sifting needed).
3. **Classical postprocessing:** Reverse reconciliation (Bob's data is reference), error correction, privacy amplification.

**Secure against collective Gaussian attacks** (optimality of Gaussian attacks proven).

### 5.2 Key Rate (Reverse Reconciliation)

$$K = \beta I(A:B) - \chi(B:E)$$

**Alice-Bob mutual information** (heterodyne):
$$I(A:B) = \log_2\left(1 + \frac{T V_A}{1 + T\xi_{\rm exc}}\right)$$

**Holevo bound for Eve:**
$$\chi(B:E) = g(V_B) - g(V_{B|E})$$

where $g(x) = (x+1)\log_2(x+1) - x\log_2 x$ (symplectic entropy function).

**Channel parameters (transmitted via classical channel):**
- $T$: transmittance of quantum channel
- $\xi_{\rm exc}$: excess noise (anything beyond vacuum)

**Excess noise thresholds:** $\xi_{\rm exc} < 0.1$ vacuum units typically required for security at 100 km.

### 5.3 Practical CV-QKD Performance (2024–2025)

| Distance | Key rate | Platform | Group |
|---------|---------|---------|-------|
| 50 km | ~Mbps | Coherent states + heterodyne | NIST, TU Delft |
| 100 km | ~10 kbps | Coherent states + heterodyne | Multiple |
| 200 km | ~100 bps | Optimized reconciliation | USTC, 2024 |

**Advantage over DV-QKD:** CV-QKD uses **standard telecom components** — no single-photon detectors, no cryogenics. Room-temperature operation with InGaAs balanced detectors.

---

## 6. CV Quantum Computing

### 6.1 Gaussian Boson Sampling Revisited

As covered in [[21 - Boson Sampling]], GBS is a CV quantum computational task. The output distribution of a Gaussian state evolved through a linear optical network is related to matrix hafnians — classically hard.

### 6.2 GKP Error Correction

**Gottesman-Kitaev-Preskill (GKP) code** encodes a logical qubit into a single oscillator mode:

$$|\bar{0}\rangle = \sum_{s \in \mathbb{Z}} |x = 2s\sqrt{\pi}\rangle, \quad |\bar{1}\rangle = \sum_{s \in \mathbb{Z}} |x = (2s+1)\sqrt{\pi}\rangle$$

(normalized by a Gaussian envelope for physical states)

**Error correction:** Shift errors in $x$ or $p$ by amounts $< \sqrt{\pi}/2$ can be detected and corrected.

**Physical generation:** Approximate GKP states via photon number resolving (PNR) measurement on squeezed states + real-time feedforward.

**Xanadu approach:** Generate approximate GKP states using squeezed vacuum + PNR detection → universal single-qubit gates with linear optics + homodyne → CZ gates → fault-tolerant computation.

**Xanadu Aurora (2025):** 12 GKP logical qubits across 35 interconnected Si photonic chips.

### 6.3 CV Cluster States

**Menicucci et al. (2006):** Large CV cluster states for measurement-based QC.

CV version of Raussendorf-Briegel: single-mode measurements on a CV cluster state → computation.

**Generation:** Squeezed states + beam splitters → CV cluster state. Fujii group demonstrated $10^6$-mode CV cluster state using time-multiplexed OPO (2019).

---

## 7. CV Teleportation

**Braunstein-Kimble (1998):** First CV quantum teleportation protocol.

1. Alice and Bob share a two-mode squeezed state (TMSV)
2. Alice performs heterodyne detection on (unknown state $|\psi\rangle$, her half of TMSV)
3. Alice sends measurement outcomes $(x, p)$ to Bob classically
4. Bob applies displacement $\hat{D}(\sqrt{2}(x+ip))$ to his mode

**Fidelity** (for coherent state input):
$$F = \frac{1}{1+e^{-2r}}$$

At $r = 1.73$ (15 dB squeezing): $F \approx 0.97$.

**Classical limit:** $F \leq 1/2$ for classical (no-quantum-resource) teleportation.

**Demonstrated:** Furusawa et al., *Science* (1998) — first CV teleportation.

---

## References

1. F. Grosshans & P. Grangier, "Continuous variable quantum cryptography using coherent states," *PRL* **88**, 057902 (2002)
2. S.L. Braunstein & P. van Loock, "Quantum information with continuous variables," *Rev. Mod. Phys.* **77**, 513 (2005) — comprehensive review
3. N.C. Menicucci et al., "Universal quantum computation with continuous-variable cluster states," *PRL* **97**, 110501 (2006)
4. S. Takeda & A. Furusawa, "Toward large-scale fault-tolerant universal photonic quantum computing," *APL Photonics* **4**, 060902 (2019)
5. A. Lvovsky & M. Raymer, "Continuous-variable optical quantum-state tomography," *Rev. Mod. Phys.* **81**, 299 (2009)
6. Review: "Continuous-variable quantum key distribution," *Applied Physics Reviews* **11**, 011318 (2024)

---

**Prev:** [[24 - Quantum Sensing and Metrology]] | **Next:** [[26 - Cavity QED]]
