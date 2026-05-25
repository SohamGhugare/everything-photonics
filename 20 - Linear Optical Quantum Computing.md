17th May '26

Tags: [[quantum]] [[photonics]]

# 20 — Linear Optical Quantum Computing

> **Why this matters:** KLM proved that universal quantum computing is achievable with linear optics alone — no inherent optical nonlinearity required. This is the foundation of photonic quantum computing. Understanding the KLM protocol, photonic qubit encodings, and measurement-based approaches is essential for following the development of photonic quantum computers from Xanadu, PsiQuantum, and QuiX.

**Part of:** [[00 - Index]] | **Prev:** [[19 - Quantum Key Distribution]] | **Next:** [[21 - Boson Sampling]]

---

## 0. Foundation First

Photons are excellent travelers and poor direct interactors. Linear optical quantum computing asks how to compute when beam splitters and phase shifters easily transform modes, but photons do not naturally apply strong gates to each other.

The answer is a resource stack:
- encode qubits into optical modes
- use interference for deterministic single-qubit transformations
- use measurements, ancilla photons, heralding, and feedforward to create effective entangling operations

**Relatable example:** A beam splitter alone is like a train junction: it reroutes paths but does not make two passengers negotiate. Measurements and conditional routing provide the missing logic by making successful multi-photon interference events part of the computation.

KLM matters because it showed "no strong optical nonlinearity" is not the same as "no scalable quantum computation." Modern photonic architectures often shift the same burden into cluster states, fusion, loss handling, and error correction.

**Common confusion:** Linear optics alone is not universal if you mean only passive mode transformations with no measurement resources. The measurement and feedforward pieces are essential.

**Foundation checkpoint:** Explain why one photon over two paths can encode a qubit, but an entangling two-qubit gate is a harder task.

---

## 1. Why Linear Optics?

**The challenge:** Quantum computing requires entangling gates (e.g., CNOT), which require photon-photon interactions. Photons in linear optics do not naturally interact.

**The solution (KLM, 2001):** **Measurement-induced nonlinearity.** By measuring ancilla photons and using the outcomes for classical feedforward (adjusting subsequent gates in real time), one can perform effective two-qubit gates probabilistically. With enough ancilla resources and teleportation gadgets, this can be made near-deterministic.

**Key advantages of photons as qubits:**
- Travel at the speed of light — natural distribution medium
- Very low decoherence (photons don't easily interact with environment)
- Multiple degrees of freedom (polarization, path, time-bin, OAM)
- Room-temperature operation of most components
- Chip-scale integration via silicon photonics

**Key challenges:**
- Probabilistic gates (without massive resources)
- Photon loss — deterministic computational errors
- Need for high-efficiency single-photon sources and detectors
- Scalable on-chip integration

---

## 2. Photonic Qubit Encodings

### 2.1 Dual-Rail (Path) Encoding

Most common encoding:
$$|0\rangle_L = |1\rangle_a|0\rangle_b, \quad |1\rangle_L = |0\rangle_a|1\rangle_b$$

A qubit is encoded as a **single photon delocalized over two spatial modes** (paths, or waveguide modes).

**Single-qubit gates:** Any $SU(2)$ rotation implementable deterministically with a beam splitter and phase shifter:

$$R_\theta = \begin{pmatrix}\cos\theta & \sin\theta\\ -\sin\theta & \cos\theta\end{pmatrix} \quad \text{(via MZI)}$$

**Measurement:** Detect which mode has the photon → $|0\rangle_L$ or $|1\rangle_L$.

### 2.2 Polarization Encoding

$$|0\rangle_L = |H\rangle, \quad |1\rangle_L = |V\rangle$$

**Single-qubit gates:** Wave plates (HWP, QWP), Pockels cells.

**Advantage:** Easy to prepare and measure. **Disadvantage:** Hard to route in integrated circuits, PM-fiber required.

### 2.3 Time-Bin Encoding

$$|0\rangle_L = |{\rm early}\rangle, \quad |1\rangle_L = |{\rm late}\rangle$$

Used extensively in fiber QKD. Less common for quantum computing (requires synchronized delays).

---

## 3. The KLM Protocol (Knill, Laflamme & Milburn, 2001)

**Paper:** "A scheme for efficient quantum computation with linear optics," *Nature* **409**, 46 (2001).

### 3.1 Core Idea

Using ancilla photons + post-selection creates effective nonlinear gates:

**Nonlinear Sign (NS) gate:**
$$|0\rangle \to |0\rangle, \quad |1\rangle \to |1\rangle, \quad |2\rangle \to -|2\rangle$$

This acts like a $\pi$ phase shift conditional on 2-photon occupation — an effective nonlinear operation.

**Implementation:** 3 beam splitters + 2 ancilla photons. Success probability: **1/4**.

**CZ gate from NS gates:** Two NS gates applied to two qubits → CNOT-equivalent gate. Success probability: **1/16**.

### 3.2 Gate Teleportation Enhancement

Key insight: **prepare ancilla resource states offline**, then teleport the gate onto the logical qubits.

With $n$ parallel attempts at each gate:
$$p_{\rm success} = \left(\frac{n}{n+1}\right)^2 \to 1 \text{ as } n \to \infty$$

This makes gates near-deterministic, at the cost of large ancilla overhead.

### 3.3 Overhead Scaling

For a circuit of $N$ gates with desired failure probability $\varepsilon$:
- Without teleportation: exponential overhead $O(1/\varepsilon)^N$
- With teleportation + polynomial code: overhead $\text{poly}(N, \log 1/\varepsilon)$

This proves **scalability** of linear optical quantum computing.

---

## 4. Cluster State / Measurement-Based QC

**Raussendorf-Briegel (2001):** Universal quantum computing via single-qubit measurements on a pre-prepared **cluster state** (graph state).

**Graph state:** For a graph $G = (V, E)$, the state $|G\rangle$ is prepared by:
1. Put each vertex $v$ in $|+\rangle = (|0\rangle+|1\rangle)/\sqrt{2}$
2. Apply CZ between vertices connected by an edge

**One-way computation:**
- Measurements drive the computation (adaptive: later measurements depend on earlier outcomes)
- Each qubit measured exactly once → consumed
- Computation proceeds irreversibly "one way" through the cluster

**Nielsen (2004):** Showed LOQC can efficiently build cluster states using photon pair sources and post-selected fusion gates.

**Fusion gates:**
- **Type-I fusion:** 50:50 BS + single detectors. Success 50%, consumes 1 photon.
- **Type-II fusion:** 50:50 BS + polarizing BS + detectors. Success 50%, allows Bell state discrimination.

---

## 5. Fusion-Based Quantum Computing (FBQC)

**Bartolucci et al. (PsiQuantum), Nature Communications 2023:** Proposes FBQC as a resource-efficient variant of MBQC for photonic systems.

**Architecture:**
1. Generate small **resource states** (e.g., 6-photon states) using deterministic or near-deterministic emitters
2. **Fuse** resource states using type-II fusion operations (50:50 success probability)
3. Build a **fault-tolerant cluster state** from successful fusions
4. Error correction handles fusion failures (treated as erasure errors)

**Key advantage:** Fusion failures are **heralded** (you know when a fusion failed) → erasure errors → higher threshold than depolarizing noise.

**Threshold:** ~3% fusion failure rate for fault-tolerant FBQC (much better than KLM direct approach).

**PsiQuantum implementation:** Silicon photonic integrated circuits with on-chip SPDC sources, Ge photodetectors, LiNbO₃ modulators for fast feedforward. Targets 1 million physical qubits.

---

## 6. GKP Codes for CV Photonic QC

**Gottesman-Kitaev-Preskill (GKP) codes** encode a logical qubit in an oscillator (single optical mode):

$$|0\rangle_L \propto \sum_{n} |2n\sqrt{\pi}\rangle_q, \quad |1\rangle_L \propto \sum_{n} |(2n+1)\sqrt{\pi}\rangle_q$$

These are approximate states (require infinite squeezing for perfect encoding) but finite-squeezing approximations work well.

**Xanadu's approach (GKP on chip):**
- Generate approximate GKP states using squeezed vacuum + photon-number-resolving detection
- Perform single-qubit gates with linear optics + homodyne detection
- CZ gates via linear optics on GKP-encoded qubits

**Xanadu Aurora (2025):** 12 logical GKP qubits on 35 interconnected chips, *Nature* 2025.

---

## 7. Current Photonic Quantum Computing Platforms (2025)

| Company | Approach | Qubits (2025) | Platform | Horizon |
|---------|---------|-------------|---------|---------|
| **PsiQuantum** | FBQC on Si photonics | ~1M target | SOI foundry (GlobalFoundries) | Fault-tolerant ~2029 |
| **Xanadu** | GBS + GKP on Si | 12 (Aurora) | SiN + SOI | Universal ~2028 |
| **QuiX Quantum** | Boson sampling on SiN | 20 modes | SiN PIC | NISQ now |
| **Quandela** | QD + SiN processor | 6-photon | InP QD + SiN | NISQ now |
| **NTT** | Time-multiplexed | 5000 modes (1D) | Fiber loops | Annealing now |

---

## 8. Loss Tolerance and Thresholds

**Loss** is the primary challenge in photonic quantum computing — a lost photon is a computational error.

**KLM:** Loss threshold $\sim 10^{-3}$ per component — unrealistic with current technology.

**MBQC / FBQC with erasure codes:** Threshold ~$7.9\%$ loss per physical photon (more achievable).

**Percolation threshold:** For a 2D cluster state, fault-tolerance if each photon present with probability $p > p_c \approx 0.67$.

**Error correction codes for photons:**
- Raussendorf-Harrington-Goyal (RHG) code on 3D cluster → threshold $\sim 1\%$ for loss+depolarizing combined
- Surface codes adapted for photonic systems
- **Topological codes** — see [[28 - Topological Photonics]]

---

## References

1. E. Knill, R. Laflamme & G.J. Milburn, "A scheme for efficient quantum computation with linear optics," *Nature* **409**, 46 (2001) — **KLM paper**
2. R. Raussendorf & H.J. Briegel, "A one-way quantum computer," *PRL* **86**, 5188 (2001)
3. J.L. O'Brien et al., "Demonstration of an all-optical quantum controlled-NOT gate," *Nature* **426**, 264 (2003) — first CNOT
4. S. Bartolucci et al., "Fusion-based quantum computation," *Nat. Commun.* **14**, 912 (2023)
5. J. Arrazola et al., "Quantum circuits with many photons on a programmable nanophotonic chip," *Nature* **591**, 54 (2021)
6. Xanadu Aurora: 12-qubit GKP quantum processor, *Nature* (2025)

---

**Prev:** [[19 - Quantum Key Distribution]] | **Next:** [[21 - Boson Sampling]]
