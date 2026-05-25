17th May '26

Tags: [[quantum]] [[photonics]]

# 21 — Boson Sampling

> **Why this matters:** Boson sampling is the first photonic quantum computational task shown to be classically intractable. It is not universal QC but demonstrates quantum advantage with near-term photonic hardware. Gaussian boson sampling (GBS) has direct applications in chemistry (vibronic spectra), optimization, and graph problems. Understanding boson sampling is central to understanding why photonic quantum processors are being built now.

**Part of:** [[00 - Index]] | **Prev:** [[20 - Linear Optical Quantum Computing]] | **Next:** [[22 - Photonic Quantum Memory]]

---

## 0. Foundation First

Boson sampling is a deliberately narrow photonic task: inject photons into a linear interferometer and sample the output count patterns.

It is useful as a foundation because it isolates one hard ingredient:
- many optical paths interfere
- photons are indistinguishable bosons
- output probabilities combine many amplitudes at once

**Relatable example:** With one photon, you can track amplitudes through a maze of beam splitters. With many indistinguishable photons, many multi-photon histories lead to the same output pattern and must be added before squaring. That combinatorial growth is the point.

Boson sampling is not a general-purpose quantum computer. It is a benchmark family showing why high-quality sources, interferometers, low loss, and photon-number measurements become computationally interesting together.

**Common confusion:** "Sampling" does not mean we compute every output probability first. The device physically produces samples from a distribution whose exact classical calculation becomes hard.

**Foundation checkpoint:** Explain why distinguishable labeled photons would remove the central many-boson interference advantage.

---

## 1. The Boson Sampling Problem

**Setup:** $n$ single photons injected into the first $n$ input ports of an $m$-mode linear interferometer ($m \gg n$) described by a unitary matrix $U \in U(m)$. Measure photon number at output ports.

**Output probability for pattern $\mathbf{s} = (s_1, \ldots, s_m)$:**

$$p(\mathbf{s}) = \frac{|\text{Perm}(U_{S,T})|^2}{s_1! \cdots s_m!}$$

where $U_{S,T}$ is the $n \times n$ submatrix of $U$ formed by selecting rows (output modes) and columns (input modes) according to the photon occupation pattern.

**The Permanent** of an $n \times n$ matrix $A$:
$$\text{Perm}(A) = \sum_{\sigma \in S_n} \prod_{i=1}^n A_{i,\sigma(i)}$$

(Same as determinant but all signs positive.)

**Computational hardness:** Computing the permanent of a complex matrix is **#P-hard** (Valiant, 1979) — believed to require exponential time classically.

---

## 2. Aaronson-Arkhipov Theorem (2011)

**Main result:** If a classical computer could **efficiently sample** from the output distribution of boson sampling (even approximately), then:
1. The polynomial hierarchy collapses to the third level (would be a major collapse in complexity theory)
2. This would imply $P^{\#P} = BPP^{NP}$

**Assumed conjectures for the proof:**
1. **Permanent-of-Gaussians conjecture:** The permanent of a matrix with i.i.d. Gaussian entries is hard to approximate
2. **Anti-concentration conjecture:** The output distribution is not too concentrated on any specific outcome

Under these conjectures (widely believed to be true), efficient classical simulation of boson sampling is impossible.

**Physical insight:** Bosons bunch — the permanent captures this many-body bosonic interference. Fermions (with Pauli exclusion) would have a determinant, which is efficiently computable via Gaussian elimination.

---

## 3. Gaussian Boson Sampling (GBS)

**Hamilton et al. (2017):** Replace single-photon Fock state inputs with **squeezed vacuum states**.

$$\text{Input: } \hat{S}(r_1)|0\rangle \otimes \cdots \otimes \hat{S}(r_m)|0\rangle$$

The interferometer transforms these into a multimode Gaussian state. The output probabilities are:

$$p(\mathbf{s}) \propto |\text{Haf}(A_S)|^2$$

where $\text{Haf}$ is the **Hafnian** of the submatrix $A_S$.

**Hafnian** of a $2n \times 2n$ matrix $A$:
$$\text{Haf}(A) = \sum_{\mu \in {\rm PMP}_{2n}} \prod_{(i,j) \in \mu} A_{ij}$$

where PMP = set of perfect matchings (partition of $\{1,\ldots,2n\}$ into $n$ pairs).

The Hafnian is also **#P-hard** to compute — classical simulation is intractable.

**Advantages over Fock-state BS:**
- Squeezed states easier to generate with high purity
- Experimentally more practical at scale
- Related to **molecular vibronic spectra** (see below)
- Enables Gaussian boson sampling algorithms

---

## 4. Experimental Progress

### 4.1 Early Demonstrations (2013)

Four simultaneous groups demonstrated boson sampling with 2–3 photons in waveguide chips:
- Broome et al. (Brisbane)
- Spring et al. (Bristol/Oxford)
- Crespi et al. (Milan) — integrated femtosecond-laser-written waveguides
- Tillmann et al. (Vienna)

All confirmed the boson sampling probability distribution using permanents — proof of principle, not quantum advantage.

### 4.2 Jiuzhang 1.0 (USTC, 2020)

Zhong et al., *Science* **370**, 1460 (2020).

- **53 detected photons** (max), 20-photon average out of 76 input squeezed modes
- 100-mode linear interferometer (bulk optics)
- Gaussian boson sampling
- **Sampling rate:** $3 \times 10^9$ samples/second
- **Classical comparison:** $\sim 600$ years on Summit supercomputer for same task
- **Claim:** First demonstration of quantum computational advantage with photons

### 4.3 Jiuzhang 2.0 (USTC, 2021)

Zhong et al., *PRL* **127**, 180502 (2021).

- **113 detected photons** (max), 144 modes
- Improved optical losses

### 4.4 Borealis (Xanadu, 2022)

Madsen et al., *Nature* **606**, 75 (2022).

- **216 squeezed modes**, fiber loop + time-bin multiplexing
- **Programmable** (different unitaries accessible)
- 125 detected photons average
- Sampling in 36 μs vs. ~9000 years classically (estimated)
- **First programmable boson sampler** demonstrating advantage

### 4.5 Jiuzhang 3.0 (USTC, 2023)

Deng et al., *PRL* **130**, 190401 (2023).

- **255 detected photons** max, 144 modes
- Factor $10^{15}$ speedup over classical

### 4.6 Jiuzhang 4.0 (USTC, 2025–2026)

Published *Nature* 2026.

- **1,024 squeezed-light inputs**
- **8,176 spatial-temporal modes**
- Up to **3,050 photons detected** per run
- System efficiency: **51%**
- Sampling: **25.6 μs per sample**
- Classical equivalent: $\sim 10^{42}$ years on world's best classical computers
- **Responds directly** to the Oh et al. (2024) classical simulation challenge

---

## 5. Classical Simulation Challenges

**The verification problem:** How do you verify that the quantum device is actually performing boson sampling correctly, not just producing random noise?

- **Cross-entropy benchmarking:** Compare output distribution with classical estimation
- **Heavy output generation (HOG):** Count outputs with high probability
- **Many-photon correlations:** Compare $k$-th order correlations

**Classical simulation methods:**
- **Metropolis sampling:** Markov chain sampling from permanents
- **Tensor network methods (MPS):** Represent quantum state as matrix product state
- **Oh et al. (Nat. Physics, 2024):** MPS algorithm efficiently simulates noisy experimental GBS — challenges quantum advantage claims for current hardware

**Response — Jiuzhang 4.0:** Scales to photon numbers beyond MPS tractability.

---

## 6. Applications of GBS

### 6.1 Molecular Vibronic Spectra (Huh et al., 2015)

**Franck-Condon factors** — transition probabilities between electronic states in molecules — are given by permanent-like expressions:

$$S_{0,s} = |\langle 0|\hat{U}|s\rangle|^2 = \frac{|\text{Haf}(U_S)|^2}{s_1!\cdots s_m!}$$

A GBS device with appropriate squeezing and interferometer settings **directly samples** from the vibronic spectrum!

- **AstraZeneca + Xanadu collaboration:** Using GBS for drug molecule simulation (2021+)

### 6.2 Graph Theory Problems

**GBS probability $\propto$ Hafnian** = sum over perfect matchings. This maps to:
- **Maximum clique finding**
- **Graph isomorphism** (hard in general)
- **Densest subgraph** problems

For a graph $G$ with adjacency matrix $A$: GBS samples proportionally to $|\text{Haf}(A_S)|^2$ → high probability for cliques.

### 6.3 Quantum Random Number Generation

GBS output is provably random (certified by quantum formalism) → certified quantum random number generation.

---

## 7. Photonic Quantum Advantage — Current Status (2026)

The quantum vs. classical race continues:

| Year | Quantum claim | Classical response |
|------|-------------|------------------|
| 2020 | Jiuzhang 1.0: 600 years classical | Liu et al. (2022): 73 s on GPU cluster |
| 2022 | Borealis: 9000 years | Improved MPS methods (2023) |
| 2024 | — | Oh et al. (Nat. Phys.): MPS beats experimental GBS |
| 2025 | Jiuzhang 4.0: $10^{42}$ years | Awaiting classical response |

**The key point:** Photonic advantage is a moving target. Each classical improvement drives a need for better quantum hardware. The end goal is not a benchmark — it's useful quantum computation.

---

## References

1. S. Aaronson & A. Arkhipov, "The computational complexity of linear optics," *STOC* 2011 / arXiv:1011.3245
2. C.S. Hamilton et al., "Gaussian Boson Sampling," *PRL* **119**, 170501 (2017)
3. H.-S. Zhong et al., "Quantum computational advantage using photons," *Science* **370**, 1460 (2020)
4. L.S. Madsen et al., "Quantum computational advantage with a programmable photonic processor," *Nature* **606**, 75 (2022)
5. Y.-H. Deng et al., "Gaussian Boson Sampling with 144 Modes and up to 119 Photons," *PRL* **130**, 190401 (2023)
6. S. Oh et al., "Classical simulation of short-time quantum dynamics," *Nat. Phys.* **20**, 1461 (2024) — classical challenge
7. USTC Jiuzhang 4.0, *Nature* (2026)

---

**Prev:** [[20 - Linear Optical Quantum Computing]] | **Next:** [[22 - Photonic Quantum Memory]]
