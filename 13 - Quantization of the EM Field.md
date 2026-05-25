17th May '26

Tags: [[quantum]] [[photonics]]

# 13 — Quantization of the Electromagnetic Field

> **Why this matters:** This is the gateway to quantum optics. The quantum EM field introduces Fock states (definite photon number), vacuum fluctuations, and the creation/annihilation operator algebra. Everything in quantum photonics — single photons, entanglement, squeezing, quantum noise — follows directly from this quantization. This is the mathematical language of all quantum optical experiments.

**Part of:** [[00 - Index]] | **Prev:** [[12 - Photonic Crystals]] | **Next:** [[13a - Ladder Operators Fock States and Coherent States]]

---

## 0. Foundation First

Classical optics treats a mode as an oscillating field amplitude. Quantum optics keeps the mode but asks a sharper question: what are the allowed quantum states of that field mode?

The starting move is not "turn a wave into a tiny bead." It is:
1. decompose the field into modes
2. notice that each mode has harmonic-oscillator energy
3. quantize that oscillator

**Relatable example:** A guitar string has many standing-wave modes. Quantization says an optical mode is not excited by an arbitrary energy amount when photon number is the measurement question; its excitations come in steps of $\hbar\omega$.

This introduces three foundational languages:
- Fock states for definite photon number
- quadratures for field-like amplitude and phase noise
- mode operators for creating, removing, and transforming excitations

The detailed ladder-operator intuition is expanded in [[13a - Ladder Operators Fock States and Coherent States]].

**Common confusion:** Quantizing the field does not discard interference. It explains interference at the level of probability amplitudes for field modes and detection events.

**Foundation checkpoint:** Explain why "one photon" must always be read as "one excitation in a specified mode."

---

## 1. From Classical to Quantum Field

The classical electromagnetic field energy for a mode of frequency $\omega$:
$$H = \frac{\varepsilon_0}{2}\int(E^2 + c^2 B^2)d^3r$$

Expanding the field in normal modes and substituting the canonical variables $q$ and $p$ (quadrature variables):
$$H = \frac{1}{2}(p^2 + \omega^2 q^2)$$

This is a **harmonic oscillator Hamiltonian** for each mode!

**Quantization recipe:** Promote $q$ and $p$ to operators satisfying $[q, p] = i\hbar$.

Define **creation and annihilation operators:**
$$\hat{a} = \sqrt{\frac{\omega}{2\hbar}}\left(\hat{q} + \frac{i}{\omega}\hat{p}\right), \quad \hat{a}^\dagger = \sqrt{\frac{\omega}{2\hbar}}\left(\hat{q} - \frac{i}{\omega}\hat{p}\right)$$

**Commutation relation:**
$$[\hat{a}, \hat{a}^\dagger] = 1$$

**Hamiltonian:**
$$\hat{H} = \hbar\omega\left(\hat{a}^\dagger\hat{a} + \frac{1}{2}\right) = \hbar\omega\left(\hat{n} + \frac{1}{2}\right)$$

where $\hat{n} = \hat{a}^\dagger\hat{a}$ is the **photon number operator**.

---

## 2. Fock States (Number States)

**Fock state** $|n\rangle$: eigenstate of $\hat{n}$ with exactly $n$ photons.

$$\hat{n}|n\rangle = n|n\rangle, \quad n = 0, 1, 2, \ldots$$

**Energy:** $E_n = \hbar\omega(n + 1/2)$

**Vacuum state** $|0\rangle$: zero photons, but nonzero energy $E_0 = \hbar\omega/2$ — the **zero-point energy**.

**Ladder operators:**
$$\hat{a}|n\rangle = \sqrt{n}\,|n-1\rangle \quad \text{(annihilation)}$$
$$\hat{a}^\dagger|n\rangle = \sqrt{n+1}\,|n+1\rangle \quad \text{(creation)}$$

$$|n\rangle = \frac{(\hat{a}^\dagger)^n}{\sqrt{n!}}|0\rangle$$

**Key properties of Fock states:**
- Complete basis: $\sum_{n=0}^\infty |n\rangle\langle n| = \hat{I}$
- Orthonormal: $\langle m|n\rangle = \delta_{mn}$
- **Non-classical:** $\langle n|\hat{a}|n\rangle = 0$ — no coherent amplitude
- Photon number statistics: sub-Poissonian for $n = 1$ (ideal single photon)

**Single-photon state** $|1\rangle$ is the fundamental resource in quantum photonics — see [[18 - Single Photon Sources]].

---

## 3. Quantized Electric Field

The electric field operator for a single mode in a cavity of volume $V$:
$$\hat{\mathbf{E}}(\mathbf{r},t) = i\sqrt{\frac{\hbar\omega}{2\varepsilon_0 V}}\hat{\boldsymbol{\varepsilon}}\left(\hat{a}e^{i(\mathbf{k}\cdot\mathbf{r}-\omega t)} - \hat{a}^\dagger e^{-i(\mathbf{k}\cdot\mathbf{r}-\omega t)}\right)$$

In full 3D (multimode):
$$\hat{\mathbf{E}}^{(+)}(\mathbf{r},t) = i\sum_{\mathbf{k},\lambda}\sqrt{\frac{\hbar\omega_k}{2\varepsilon_0 V}}\hat{\boldsymbol{\varepsilon}}_\lambda \hat{a}_{\mathbf{k}\lambda}\,e^{i(\mathbf{k}\cdot\mathbf{r}-\omega_k t)}$$

**Vacuum fluctuations:** In the vacuum state $|0\rangle$:
$$\langle 0|\hat{\mathbf{E}}|0\rangle = 0$$
$$\langle 0|\hat{\mathbf{E}}^2|0\rangle = \sum_{\mathbf{k},\lambda}\frac{\hbar\omega_k}{2\varepsilon_0 V} \neq 0$$

The vacuum has **nonzero field fluctuations** — this drives spontaneous emission and gives rise to quantum noise in measurements.

---

## 4. Quadrature Operators

Two conjugate observables of the field (analogous to position and momentum):

$$\hat{X}_1 = \frac{\hat{a} + \hat{a}^\dagger}{2} = \sqrt{\frac{\omega}{2\hbar}}\hat{q}$$
$$\hat{X}_2 = \frac{\hat{a} - \hat{a}^\dagger}{2i} = \frac{1}{2}\sqrt{\frac{2}{\hbar\omega}}\hat{p}$$

**Commutation:**
$$[\hat{X}_1, \hat{X}_2] = \frac{i}{2}$$

**Heisenberg uncertainty relation:**
$$\Delta X_1 \cdot \Delta X_2 \geq \frac{1}{4}$$

**Vacuum fluctuations:**
$$\Delta X_1^{\rm vac} = \Delta X_2^{\rm vac} = \frac{1}{2}$$

The vacuum is a **minimum uncertainty state** — it saturates the Heisenberg bound.

---

## 5. Multimode Fields

For a quantum optical experiment with multiple modes (e.g., signal, idler, local oscillator):

$$\hat{H} = \sum_k \hbar\omega_k\left(\hat{a}_k^\dagger\hat{a}_k + \frac{1}{2}\right)$$

**Mode operators commute for different modes:**
$$[\hat{a}_j, \hat{a}_k^\dagger] = \delta_{jk}, \quad [\hat{a}_j, \hat{a}_k] = 0$$

**Multi-photon Fock states:**
$$|n_1, n_2, \ldots, n_k\rangle = \frac{(\hat{a}_1^\dagger)^{n_1}}{\sqrt{n_1!}}\cdots\frac{(\hat{a}_k^\dagger)^{n_k}}{\sqrt{n_k!}}|{\rm vac}\rangle$$

**Two-mode squeezed state** (output of OPA/SPDC):
$$|\psi\rangle = \sqrt{1-|\lambda|^2}\sum_{n=0}^\infty \lambda^n |n\rangle_s|n\rangle_i$$

where $\lambda = \tanh r$ ($r$ = squeezing parameter). This state is entangled — signal and idler always contain the same photon number.

---

## 6. Density Matrix and Quantum States of Light

Not all states can be described by a pure state $|\psi\rangle$. The **density operator:**
$$\hat{\rho} = \sum_{ij} \rho_{ij}|i\rangle\langle j|$$

**Properties:**
- $\text{Tr}(\hat{\rho}) = 1$ (normalization)
- $\hat{\rho} \geq 0$ (positive semidefinite)
- Pure state: $\hat{\rho}^2 = \hat{\rho}$, $\text{Tr}(\hat{\rho}^2) = 1$
- Mixed state: $\text{Tr}(\hat{\rho}^2) < 1$

**Photon number distribution:**
$$P(n) = \langle n|\hat{\rho}|n\rangle$$

For different states:
- Fock $|n\rangle$: $P(m) = \delta_{mn}$ (one specific $n$)
- Coherent $|\alpha\rangle$: $P(n) = e^{-|\alpha|^2}|\alpha|^{2n}/n!$ (Poissonian)
- Thermal: $P(n) = \bar{n}^n/(1+\bar{n})^{n+1}$ (Bose-Einstein / super-Poissonian)

---

## 7. Beam Splitter Unitary (Quantum)

A **beam splitter** of transmissivity $T$ and reflectivity $R = 1-T$:

$$\hat{a}_3 = \sqrt{T}\hat{a}_1 + i\sqrt{R}\hat{a}_2$$
$$\hat{a}_4 = i\sqrt{R}\hat{a}_1 + \sqrt{T}\hat{a}_2$$

The $i$ phases come from the unitary constraint (energy conservation). The BS unitary:
$$U_{\rm BS} = \begin{pmatrix}\sqrt{T} & i\sqrt{R} \\ i\sqrt{R} & \sqrt{T}\end{pmatrix}$$

**Key property:** A beam splitter **creates superposition** of single photons across two modes — this is the basis of all linear optical quantum computing (see [[20 - Linear Optical Quantum Computing]]).

**One photon input:**
$$\hat{a}_1^\dagger|{\rm vac}\rangle \xrightarrow{U_{\rm BS}} (\sqrt{T}\hat{a}_3^\dagger + i\sqrt{R}\hat{a}_4^\dagger)|{\rm vac}\rangle$$

For 50:50 BS: $|\psi\rangle = \frac{1}{\sqrt{2}}(i|1\rangle_3|0\rangle_4 + |0\rangle_3|1\rangle_4)$ — a **single-photon superposition** (spatial qubit).

---

## 8. Normal Ordering and Photon Detection

**Photo-detection probability** is related to **normally ordered** field operators:

$$P_{\rm det} \propto \langle \hat{a}^\dagger \hat{a}\rangle = \langle \hat{n}\rangle$$

This is the key reason photon detectors measure photon number (not field amplitude) — they absorb photons.

**Normally ordered:** $\hat{a}^\dagger$ operators placed left of $\hat{a}$ operators.

**Glauber-Mandel photodetection theory:**
$$P(n, t, T) = \langle :(\eta I T)^n e^{-\eta I T}/n! :\rangle$$

where $::$ denotes normal ordering, $\eta$ = detector efficiency, $I$ = intensity operator, $T$ = counting window.

---

## References

1. M.O. Scully & M.S. Zubairy, *Quantum Optics*, Cambridge (1997) — Chapters 1–3
2. C. Gerry & P. Knight, *Introductory Quantum Optics*, Cambridge (2005)
3. G.J. Milburn & D.F. Walls, *Quantum Optics*, 2nd ed., Springer (2008)
4. R.J. Glauber, "The Quantum Theory of Optical Coherence," *Phys. Rev.* **130**, 2529 (1963) — Nobel Prize work

---

**Prev:** [[12 - Photonic Crystals]] | **Next:** [[13a - Ladder Operators Fock States and Coherent States]]
