17th May '26

Tags: [[quantum]] [[photonics]]

# 22 — Photonic Quantum Memory

> **Why this matters:** Quantum memory is the enabling technology for quantum repeaters and quantum networks. Without quantum memory, entanglement distribution over long distances would require simultaneously generated photons — statistically impossible at long distances. With memory, you can store quantum states while waiting for heralding signals from distant nodes. Understanding EIT, AFC, and spin-wave storage is essential for quantum network design.

**Part of:** [[00 - Index]] | **Prev:** [[21 - Boson Sampling]] | **Next:** [[23 - Quantum Repeaters]]

---

## 0. Foundation First

A photonic quantum memory is a device that maps a flying optical state into a longer-lived material degree of freedom and later maps it back without losing the relevant quantum information.

Why store light at all? Because networks are probabilistic. One link may succeed now while another link succeeds later. Memory lets the first success wait.

**Relatable example:** Without memory, two rare deliveries must arrive at the same door at the same instant. With storage, the first delivery can be kept while the second is retried. Quantum memory is the fragile, state-preserving version of that buffer.

Every memory tradeoff can be read through a few questions:
- did the photon come back?
- did its state survive?
- how long can it wait?
- how many temporal, spectral, or spatial modes can wait together?

EIT, AFC, and spin-wave memories are different physical answers to those questions.

**Common confusion:** A quantum memory is not a classical detector followed by a re-emitter. Measurement would generally destroy the unknown optical quantum state being stored.

**Foundation checkpoint:** Explain why a memory improves long-distance entanglement attempts even if each individual elementary link is still lossy.

---

## 1. Why Quantum Memory?

**The problem:** Alice and Bob want to share entanglement over a long fiber link. SPDC sources generate photon pairs — but the probability a pair survives transmission over $L$ km of fiber is $\eta = 10^{-\alpha L/10}$ (attenuation $\alpha \sim 0.2$ dB/km).

Over 100 km: $\eta \approx 10^{-2}$ (1% survival).

**Without memory:** To generate entanglement between nodes $A$–$M$ and $M$–$B$, both events must happen **simultaneously**. Rate $\propto \eta^2 = 10^{-4}$.

**With memory:** Node $M$ stores the state from $A$–$M$ entanglement while waiting for $M$–$B$ entanglement. Rate $\propto \eta$ (only one link needs to succeed at a time).

**This is why quantum memory is essential for quantum repeaters** — see [[23 - Quantum Repeaters]].

---

## 2. Figures of Merit

| Metric | Symbol | Definition | Target |
|--------|--------|-----------|--------|
| Efficiency | $\eta_{\rm mem}$ | Retrieval probability | >90% |
| Storage time | $T_s$ | Coherence lifetime | >1 s |
| Multimode capacity | $N$ | Modes storable simultaneously | >1000 |
| Fidelity | $F$ | State overlap after storage | >99% |
| Bandwidth | $B_{\rm mem}$ | Spectral acceptance | >GHz |
| Wavelength | — | Telecom C-band preferred | 1550 nm |

**No existing platform satisfies all simultaneously** — this is the central challenge in quantum memory research.

---

## 3. Electromagnetically Induced Transparency (EIT)

### 3.1 Mechanism

A **three-level $\Lambda$-system** (ground state $|g\rangle$, excited state $|e\rangle$, metastable state $|s\rangle$):
- **Probe field** at $\omega_{\rm gs}$ (signal to be stored)
- **Control field** at $\omega_{\rm es}$ (strong classical drive)

**EIT condition:** Two-photon resonance $\omega_{\rm probe} - \omega_{\rm control} = \omega_{\rm sg}$.

The control field creates a **dark state** (destructive quantum interference) that makes the medium transparent to the probe at resonance. The probe pulse slows dramatically:

$$v_g = \frac{\omega_p}{n_g} = \frac{c}{1 + \chi'(\omega)/2} \approx \frac{c\Gamma_e/2\Omega_c^2}{\text{OD}}$$

where $\Omega_c$ is the control Rabi frequency and OD is the optical depth.

### 3.2 Storage Protocol

1. **Write:** Slow probe pulse enters medium, probe turned off before pulse fully enters → pulse "stops" inside medium, stored as collective spin coherence $|g\rangle^{N-1}|s\rangle$ (spin wave)
2. **Storage:** Spin coherence persists for time $T_2^{\rm spin}$ (spin coherence time)
3. **Read:** Turn control back on → re-emission as probe photon (on-demand)

### 3.3 Performance

| Parameter | Value | Conditions |
|---------|-----|----------|
| Efficiency | **92%** | Cold Rb atoms, OD = 1000, Hsiao et al. 2018 |
| Storage time | **0.1 s** | Warm Rb with spin-echo, Yang et al. 2016 |
| Bandwidth | 10 MHz typical | Limited by EIT window width |
| Multimode | $\sqrt{\rm OD}$ modes | Limited by photon echo bandwidth |

**Best storage time in atoms:** Up to **1 second** in clock transitions of cold $^{87}$Rb (hyperfine ground states $|F=1\rangle$ and $|F=2\rangle$).

---

## 4. Atomic Frequency Comb (AFC)

### 4.1 Concept

**Proposed:** Afzelius et al. (2009). Uses **rare-earth-doped crystals** (Pr$^{3+}$:Y$_2$SiO$_5$, Nd:YVO$_4$, Eu$^{3+}$:Y$_2$SiO$_5$, Tm:LiNbO$_3$).

**Preparation:** Optical pumping creates a periodic absorption structure in the inhomogeneous broadening — an "atomic frequency comb":

$$\alpha(\omega) = \sum_k A \cdot \delta(\omega - k\Delta)$$

A comb of narrow absorption peaks separated by $\Delta$, each of width $\gamma \ll \Delta$.

**Finesse:** $F = \Delta/\gamma$ (higher finesse → more selective storage)

### 4.2 Storage Mechanism

1. **Absorb:** Input photon absorbed by atoms in comb peaks
2. **Rephase:** Collective coherence evolves at different rates (different frequencies) — **rephases** (all atoms in phase again) after time $t = 1/\Delta$
3. **Emit:** At $t = 1/\Delta$, coherence rephases → photon re-emitted (echo)

This is essentially a **photon echo** — the periodic comb structure ensures all atoms rephase simultaneously after a fixed delay.

**Storage time (predetermined):** $t_{\rm storage} = 1/\Delta$. To change storage time, change $\Delta$.

### 4.3 Λ-AFC for On-Demand Storage

**Problem:** Standard AFC is a fixed-delay memory, not on-demand.

**Solution:** Use control pulses to map the optical excitation to **spin-wave** storage ($|e\rangle \to |s\rangle$ via $\pi$ pulse):

1. Absorb photon into AFC in $|e\rangle$ manifold
2. Before rephasing, apply $\pi$ pulse: map to spin wave in $|s\rangle$
3. Store in spin coherence (long $T_2^{\rm spin}$)
4. Apply $\pi$ pulse at desired readout time: remap to $|e\rangle$
5. Natural rephasing → emit photon

**On-demand retrieval** at any time within $T_2^{\rm spin}$.

### 4.4 Multimode Capacity

The AFC can store **multiple temporal modes simultaneously** — a crucial advantage over EIT.

$$N_{\rm modes} = T_s \cdot \Delta \cdot F$$

For $T_s = 1$ ms, $\Delta = 1$ MHz, $F = 10$: $N_{\rm modes} = 10,000$ modes!

This multimode capacity is essential for high-repetition-rate quantum repeaters.

### 4.5 State-of-the-Art AFC Results

| Year | Efficiency | Storage time | Modes | Material | Wavelength |
|------|-----------|-------------|-------|---------|-----------|
| 2010 | 9% | 20 μs | 26 | Pr:Y₂SiO₅ | 606 nm |
| 2015 | 53% | 50 μs | 100 | Pr:Y₂SiO₅ | 606 nm |
| 2021 | 68% | 1 ms | — | Eu:Y₂SiO₅ | 580 nm |
| **2024** | **80.3%** | 100 μs | 800 | Tm:LiNbO₃ | **1535 nm** |

**Key 2024 milestone (Nat. Photonics 2024):** 80.3% efficiency for weak coherent pulses, 69.8% for **telecom-wavelength heralded single photons at 1535 nm** — first high-efficiency telecom-band quantum memory.

---

## 5. DLCZ Protocol (Duan-Lukin-Cirac-Zoller, 2001)

**Paper:** L.-M. Duan et al., *Nature* **414**, 413 (2001).

A complete protocol for quantum memory and long-distance entanglement distribution using atomic ensembles.

### 5.1 Write Process

An atomic ensemble in ground state $|g\rangle^N$ is illuminated with a weak **write pulse**. Occasionally (probability $p \ll 1$), a **Raman scattering** event creates a **Stokes photon** + a **spin-wave excitation** (one atom transferred to $|s\rangle$):

$$|\psi\rangle \approx |{\rm vac}\rangle + \sqrt{p}\,|1_{\rm Stokes}, 1_{\rm spin}\rangle + O(p)$$

**Quantum correlation:** Detection of the Stokes photon heralds that exactly one spin-wave excitation exists in the ensemble → **heralded quantum memory**.

### 5.2 Read Process

A **read pulse** maps the spin-wave excitation back to an **anti-Stokes photon**:

$$|1_{\rm spin}\rangle \xrightarrow{\rm read} |1_{\rm anti-Stokes}\rangle$$

The anti-Stokes photon can be used for quantum information tasks.

### 5.3 Entanglement Generation

Two ensembles $L$ and $R$ each illuminated by write pulses. Stokes photons sent to a central beamsplitter and detected:

- Detection of exactly one photon (can't tell from which ensemble) → ensemble $L$ and $R$ are in entangled state:
$$|\psi\rangle_{LR} = \frac{|1_L, 0_R\rangle + e^{i\phi}|0_L, 1_R\rangle}{\sqrt{2}}$$

**Probability per attempt:** $p\eta_{\rm trans}\eta_{\rm det}$ (small, but heralded → retry until success).

---

## 6. Spin-Wave Storage in Solid State

**Rare-earth crystals** (as in AFC) + **spin-wave storage** provide long coherence times:

- **Pr:Y₂SiO₅:** $T_2^{\rm spin} \approx 0.5$ s (with dynamical decoupling)
- **Eu:Y₂SiO₅:** $T_2^{\rm spin} > 6$ hours (clock transition) — demonstrated 2015
- **Tm:LiNbO₃:** Telecom wavelength, integrated with waveguides

**Dynamic decoupling:** Sequences of $\pi$ pulses (CPMG, XY-8) cancel inhomogeneous dephasing → extend $T_2^*$ to near $T_1$ limit.

---

## References

1. L.-M. Duan, M. Lukin, J.I. Cirac & P. Zoller, "Long-distance quantum communication with atomic ensembles and linear optics," *Nature* **414**, 413 (2001)
2. M. Afzelius et al., "Multimode quantum memory based on atomic frequency combs," *PRA* **79**, 052329 (2009)
3. Y.-H. Chen et al. (Hsiao), "Optical memory with high storage efficiency," *PRL* **120**, 183602 (2018)
4. Lvovsky, Sanders & Tittel, "Optical quantum memory," *Nat. Photon.* **3**, 706 (2009)
5. Liu et al., "80% efficiency multiplexed AFC quantum memory for telecom photons," *Nat. Photon.* (2024)

---

**Prev:** [[21 - Boson Sampling]] | **Next:** [[23 - Quantum Repeaters]]
