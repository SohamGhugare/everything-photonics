17th May '26

Tags: [[quantum]] [[photonics]]

# 16 — Entanglement and Bell States

> **Why this matters:** Entanglement is the central resource of quantum information. Photonic entanglement — polarization, time-energy, path — is the foundation of quantum teleportation, QKD, quantum repeaters, and measurement-based quantum computing. Bell inequalities are the test for genuine quantum correlations. Understanding how to generate, characterize, and use photonic entanglement is the core of quantum photonics.

**Part of:** [[00 - Index]] | **Prev:** [[15 - Photon Statistics and Correlations]] | **Next:** [[17 - Hong-Ou-Mandel Effect]]

---

## 0. Foundation First

Entanglement is not ordinary correlation with quantum vocabulary. It appears when the joint state is well defined but the parts cannot each be assigned their own independent pure state.

**Relatable example:** A classical pair of envelopes can hide "red" in one and "blue" in the other before you open them. An entangled photonic pair can instead be prepared so that polarization outcomes are not prewritten for all measurement bases, yet their correlations follow a precise joint state.

Bell states are the clean two-qubit examples. They teach three ideas at once:
- the pair must be described jointly
- local measurements give random outcomes
- correlations depend on chosen measurement bases

Photons make entanglement practical because polarization, path, time bins, and frequency bins can all carry useful degrees of freedom.

**Common confusion:** Entanglement does not send controllable information faster than light. The useful correlations are revealed only when measurement records are compared or used with a classical channel.

**Foundation checkpoint:** Explain the difference between $(|H\rangle+|V\rangle)_A(|H\rangle+|V\rangle)_B/2$ and $(|HH\rangle+|VV\rangle)/\sqrt{2}$.

---

## 1. Entanglement — Definition

A bipartite state $|\psi_{AB}\rangle \in \mathcal{H}_A \otimes \mathcal{H}_B$ is **entangled** if it cannot be written as a product state:

$$|\psi_{AB}\rangle \neq |\phi_A\rangle \otimes |\chi_B\rangle$$

For mixed states: $\hat{\rho}_{AB}$ is entangled if it cannot be written as:
$$\hat{\rho}_{AB} \neq \sum_i p_i \hat{\rho}_A^{(i)} \otimes \hat{\rho}_B^{(i)}$$

**Schmidt decomposition:** Any pure bipartite state can be written:
$$|\psi_{AB}\rangle = \sum_{k=1}^K \lambda_k |u_k\rangle_A |v_k\rangle_B, \quad \lambda_k \geq 0, \sum_k \lambda_k^2 = 1$$

- **Schmidt rank** $K = 1$: separable (product state)
- $K > 1$: entangled
- **Maximally entangled** ($K$ terms with equal $\lambda_k = 1/\sqrt{K}$): maximum entanglement

---

## 2. Bell States (Photonic Qubits)

The four **Bell states** are the maximally entangled two-qubit states:

$$|\Phi^+\rangle = \frac{|HH\rangle + |VV\rangle}{\sqrt{2}}$$
$$|\Phi^-\rangle = \frac{|HH\rangle - |VV\rangle}{\sqrt{2}}$$
$$|\Psi^+\rangle = \frac{|HV\rangle + |VH\rangle}{\sqrt{2}}$$
$$|\Psi^-\rangle = \frac{|HV\rangle - |VH\rangle}{\sqrt{2}}$$

where $H$ = horizontal, $V$ = vertical polarization.

**Properties:**
- Orthonormal basis for $\mathbb{C}^2 \otimes \mathbb{C}^2$ (Bell basis)
- Each is a maximally entangled state: reduced density matrix $\hat{\rho}_A = I/2$ (maximally mixed)
- Related by local unitaries: $|\Phi^-\rangle = (\hat{\sigma}_z \otimes I)|\Phi^+\rangle$, $|\Psi^\pm\rangle = (\hat{\sigma}_x \otimes I)|\Phi^\pm\rangle$
- Used in quantum teleportation and superdense coding

---

## 3. EPR Paradox

**Einstein, Podolsky & Rosen (1935):** Consider a two-particle state:
$$|\psi\rangle = \int dx \, \phi(x) |x\rangle_A |x\rangle_B$$

Measuring position of $A$ instantly determines position of $B$, regardless of separation. EPR argued: if quantum mechanics is complete, then either:
1. There is "spooky action at a distance" (nonlocality), or
2. There are hidden variables that predetermine the outcomes

They preferred option 2 — **local hidden variable theory (LHV)**.

Bohm's reformulation (1951) in spin terms: $|\Psi^-\rangle = (|01\rangle - |10\rangle)/\sqrt{2}$.

---

## 4. Bell's Theorem and CHSH Inequality

**Bell (1964):** Derived that any local hidden variable theory must satisfy an inequality that quantum mechanics can violate.

**CHSH inequality (Clauser, Horne, Shimony, Holt 1969):**

Define correlation:
$$E(a,b) = P(++|a,b) + P(--|a,b) - P(+-|a,b) - P(-+|a,b)$$

where $a, b$ are measurement settings (angles).

**CHSH parameter:**
$$S = E(a,b) - E(a,b') + E(a',b) + E(a',b')$$

**Classical LHV bound:**
$$|S| \leq 2$$

**Quantum mechanical maximum (Tsirelson bound):**
$$|S| \leq 2\sqrt{2} \approx 2.828$$

**Quantum prediction for $|\Phi^+\rangle$:** $E(a,b) = \cos[2(a-b)]$

**Optimal angles:** $a = 0°$, $a' = 45°$, $b = 22.5°$, $b' = 67.5°$
→ $S_{\rm QM} = 2\sqrt{2}$ (maximum possible)

---

## 5. Bell Test Experiments — History

| Year | Group | System | $S$ value | Loopholes |
|------|-------|--------|---------|---------|
| 1972 | Freedman & Clauser | Ca atomic cascade | $S > 2$ | Detection, locality |
| 1982 | Aspect et al. | Ca atomic cascade, fast switching | $S = 2.697 \pm 0.015$ | Detection |
| 1998 | Weihs et al. (Innsbruck) | Photons, fast random switching | Closed locality | Detection |
| 2001 | Rowe et al. | Trapped Be⁺ ions | Closed detection | Locality |
| **2015** | **Hensen et al. (Delft)** | **NV centers (1.3 km)** | **S = 2.42** | **Both closed** |
| 2015 | Giustina et al. (Vienna) | Photons | Both closed | — |
| 2015 | Shalm et al. (NIST) | Photons | Both closed | — |
| 2022 | Nobel Prize | Clauser, Aspect, Zeilinger | | |

**Loopholes:**
- **Detection loophole:** Low efficiency detectors mean only a fraction of pairs detected — assumed detected sample is representative
- **Locality loophole:** Measurement settings and outcomes could be communicated within light travel time between detectors
- **Freedom-of-choice loophole:** The random number generators could be correlated with the hidden variables

---

## 6. Photonic Entanglement: Types and Generation

### 6.1 Polarization Entanglement (Type-II SPDC)

Most common in quantum optics labs:

**Source:** Type-II phase-matched SPDC (BBO, PPKTP, PPLN waveguide)
- Pump photon → signal ($H$) + idler ($V$) or signal ($V$) + idler ($H$)
- At degeneracy and intersection of two emission cones: $|\Psi^-\rangle = (|HV\rangle - |VH\rangle)/\sqrt{2}$

**Sagnac loop source (most common today):**
- PPKTP crystal in a Sagnac interferometer
- CW pump at 405 nm, degenerate output at 810 nm (or 775 nm → 1550 nm)
- State: $|\Phi^+\rangle$ or $|\Psi^+\rangle$ depending on configuration
- Brightness: $\sim 10^6$ pairs/s/mW
- State fidelity $F > 99.5\%$ with narrowband filters

**Brightness–fidelity tradeoff:** Broadband collection increases rate but requires temporal filtering for high indistinguishability.

### 6.2 Time-Bin Entanglement

Two temporal modes (early $|e\rangle$ and late $|l\rangle$):

$$|\psi\rangle = \frac{|e_s e_i\rangle + e^{i\phi}|l_s l_i\rangle}{\sqrt{2}}$$

**Generation:** Short pulsed pump through unbalanced interferometer → pump creates early and late pulses → SPDC of each → time-bin entangled pairs.

**Advantages for fiber transmission:**
- Robust against polarization fluctuations in fiber (both photons in same fiber)
- Suitable for long-distance QKD and quantum repeaters
- Can be demultiplexed from telecom DWDM grids

### 6.3 Time-Energy (Franson) Entanglement

Energy conservation in SPDC: $\omega_p = \omega_s + \omega_i$ → signal and idler frequencies are perfectly anti-correlated:
$$|\psi\rangle \propto \int d\omega \, f(\omega)|_{\omega_s = \omega_0 + \omega}|_{\omega_i = \omega_0 - \omega}$$

**Franson interferometer:** Two-photon interference in two Mach-Zehnder interferometers — only coincidences where both photons take the long or both take the short path interfere. Demonstrates energy-time entanglement.

### 6.4 Orbital Angular Momentum (OAM) Entanglement

SPDC conserves OAM: pump OAM $= 0$ → signal OAM $= m$, idler OAM $= -m$.

$$|\psi\rangle = \sum_m c_m |m\rangle_s |-m\rangle_i$$

Allows high-dimensional entanglement (qudits), improving channel capacity and noise tolerance.

### 6.5 Path Entanglement

Two photons in a superposition of spatial paths:
$$|\psi\rangle = \frac{|a\rangle_1|b\rangle_2 + |b\rangle_1|a\rangle_2}{\sqrt{2}}$$

Generated by: beam splitter acting on two-photon Fock state, or post-selection from SPDC.

---

## 7. Entanglement Characterization

### 7.1 Quantum State Tomography (QST)

Reconstruct the density matrix $\hat{\rho}$ by measuring in multiple bases.

For two-qubit polarization state: need $4^2 - 1 = 15$ independent measurements (16 settings minus normalization).

**Basis settings:** $\{H, V, D, R\} \times \{H, V, D, R\}$ gives 16 projection measurements.

**Maximum likelihood estimation (MLE):** Find $\hat{\rho}$ that maximizes the likelihood of the observed measurement outcomes, subject to $\hat{\rho} \geq 0$, $\text{Tr}(\hat{\rho}) = 1$.

### 7.2 Entanglement Measures

**Concurrence** $C \in [0,1]$ for two-qubit states:
$$C = \max(0, \lambda_1 - \lambda_2 - \lambda_3 - \lambda_4)$$

where $\lambda_i$ are the square roots of eigenvalues of $\hat{\rho}(\hat{\sigma}_y \otimes \hat{\sigma}_y)\hat{\rho}^*(\hat{\sigma}_y \otimes \hat{\sigma}_y)$ in decreasing order.

$C = 0$: separable, $C = 1$: maximally entangled.

**Entanglement of formation:**
$$E_F = h\left(\frac{1+\sqrt{1-C^2}}{2}\right)$$

where $h(x) = -x\log_2 x - (1-x)\log_2(1-x)$.

**Negativity:** $\mathcal{N} = (||\hat{\rho}^{T_A}||_1 - 1)/2$ — based on partial transposition.

**PPT criterion (Peres-Horodecki):** If $\hat{\rho}$ is separable, then $\hat{\rho}^{T_A} \geq 0$ (partial transpose is positive). Violation ($\hat{\rho}^{T_A}$ has negative eigenvalues) proves entanglement.

---

## 8. Entanglement Applications

### 8.1 Quantum Teleportation

**Bennett et al. (1993)** protocol: Transmit an unknown quantum state $|\psi\rangle = \alpha|0\rangle + \beta|1\rangle$ from Alice to Bob using a shared Bell pair + 2 classical bits:

1. Alice prepares $|\psi\rangle$, shares $|\Phi^+\rangle_{AB}$ with Bob
2. Alice performs Bell measurement on $|\psi\rangle \otimes |\text{her half}\rangle_{AB}$
3. Alice sends 2 classical bits to Bob
4. Bob applies one of $\{I, \sigma_x, \sigma_y, \sigma_z\}$ based on Alice's message
5. Bob's qubit is now in state $|\psi\rangle$

**Key:** No information travels faster than light (classical channel needed). Original state is destroyed at Alice (no-cloning). The quantum state — not matter — is teleported.

**First demonstration:** Bouwmeester et al. (Zeilinger group), *Nature* **390**, 575 (1997).

### 8.2 Superdense Coding

With a shared Bell pair, Alice can send **2 classical bits** to Bob using only **1 qubit** (1 photon):

| Alice wants to send | Alice applies | Bob receives |
|--------------------|--------------|--------------|
| 00 | $I$ | $|\Phi^+\rangle$ |
| 01 | $\sigma_x$ | $|\Psi^+\rangle$ |
| 10 | $\sigma_z$ | $|\Phi^-\rangle$ |
| 11 | $i\sigma_y$ | $|\Psi^-\rangle$ |

Bob performs a Bell measurement to distinguish the four orthogonal states.

### 8.3 Device-Independent QKD (DIQKD)

Security based entirely on observing Bell inequality violation — no assumptions about device implementation:
$$S > 2 \Rightarrow \text{secure}$$

**Practical challenge:** Requires high-efficiency detectors (loophole-free) and very high pair rate.

**2022 milestone:** First practical DIQKD demonstrations (Nadlinger et al., *Nature*; Zhang et al., *Nature*) using trapped ions over ~1 km fiber.

---

## References

1. A. Einstein, B. Podolsky & N. Rosen, "Can quantum-mechanical description of physical reality be considered complete?" *Phys. Rev.* **47**, 777 (1935)
2. J.S. Bell, "On the Einstein-Podolsky-Rosen paradox," *Physics* **1**, 195 (1964)
3. J.F. Clauser et al., "Proposed experiment to test local hidden-variable theories," *PRL* **23**, 880 (1969)
4. A. Aspect et al., "Experimental tests of Bell's inequalities using time-varying analyzers," *PRL* **49**, 1804 (1982)
5. B. Hensen et al., "Loophole-free Bell inequality violation using electron spins separated by 1.3 km," *Nature* **526**, 682 (2015)
6. C.H. Bennett et al., "Teleporting an unknown quantum state via dual classical and Einstein-Podolsky-Rosen channels," *PRL* **70**, 1895 (1993)
7. Nadlinger et al., "Experimental quantum key distribution certified by Bell's theorem," *Nature* **607**, 682 (2022)

---

**Prev:** [[15 - Photon Statistics and Correlations]] | **Next:** [[17 - Hong-Ou-Mandel Effect]]
