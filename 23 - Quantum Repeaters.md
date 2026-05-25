17th May '26

Tags: [[quantum]] [[photonics]]

# 23 — Quantum Repeaters

> **Why this matters:** Quantum repeaters are the technology that will enable the quantum internet. Without them, quantum communication is limited to ~300 km by fiber loss. With repeaters, arbitrarily long-distance quantum entanglement distribution becomes possible. Understanding the three generations of quantum repeaters — from DLCZ to error-corrected architectures — is essential for anyone working on quantum networks.

**Part of:** [[00 - Index]] | **Prev:** [[22 - Photonic Quantum Memory]] | **Next:** [[24 - Quantum Sensing and Metrology]]

---

## 0. Foundation First

A classical fiber link can fight loss by amplifying signals. A quantum link cannot simply copy an unknown state at intermediate points. Quantum repeaters solve the distance problem by distributing entanglement in shorter segments and extending it with quantum operations.

The basic pattern is:
1. create entanglement on neighboring links
2. store successful links when needed
3. perform entanglement swapping at intermediate nodes
4. use purification or error correction when quality is insufficient

**Relatable example:** Instead of trying to throw a fragile object across a continent in one attempt, build reliable handoff stations. Quantum handoffs do not pass a copied object; they stitch entanglement across links using measurements and classical announcements.

The "generation" labels in repeater architectures mainly tell you how much they rely on heralding, memory waiting, purification, and fault-tolerant correction.

**Common confusion:** A repeater is not just an optical amplifier with a quantum name. The no-cloning constraint changes the entire mechanism.

**Foundation checkpoint:** Explain entanglement swapping in words using links A-M and M-B.

---

## 1. The Repeater Problem

### 1.1 The No-Cloning Limit

Classical optical communication uses **amplifiers** (EDFAs) to regenerate signals. This is impossible for quantum states: the **no-cloning theorem** forbids copying an unknown quantum state.

For quantum communication, attenuation is fatal:

$$\eta_{\rm fiber}(L) = 10^{-\alpha L/10} \approx e^{-L/L_{\rm att}}$$

At 1550 nm: $\alpha = 0.2$ dB/km → $L_{\rm att} = 21.7$ km → over 300 km: $\eta \approx 10^{-3}$ (0.1% transmission).

### 1.2 The Repeater Concept

Divide a link of total length $L$ into $n$ elementary links of length $L_0 = L/n$.

**Goal:** Generate entanglement between adjacent nodes, then perform **entanglement swapping** to extend entanglement to non-adjacent nodes.

**Entanglement swapping:** If $A$–$M$ are entangled and $M$–$B$ are entangled, a Bell state measurement at $M$ creates entanglement between $A$ and $B$.

$$|A\rangle_{\rm ent}|M_1\rangle \otimes |M_2\rangle_{\rm ent}|B\rangle \xrightarrow{\rm BSM@M} |A\rangle_{\rm ent}|B\rangle$$

---

## 2. Three Generations of Quantum Repeaters

Muralidharan et al., *Sci. Rep.* **6**, 20463 (2016) — classification framework.

### 2.1 First Generation — HEG + HEP

**Heralded Entanglement Generation (HEG):** Use quantum memory + single-photon interference to generate heralded entanglement over one elementary link.

**Heralded Entanglement Purification (HEP):** Multiple imperfect Bell pairs → one higher-fidelity pair via local operations.

**Example:** DLCZ protocol (see [[22 - Photonic Quantum Memory]]).

**Rate scaling:**
$$R_{\rm 1st} \sim \frac{c}{L}\left(\frac{L_{\rm att}}{L_0}\right)^{-n} \cdot \frac{1}{n}$$

For optimal $n$ segments: $R \propto L^{-3}$ — polynomial in distance (vs. exponential without repeater).

**Requirements:**
- Quantum memory coherence time $T_{\rm mem} \gg L_0/c$
- Two-way classical communication for heralding
- Fidelity of memories and local gates

### 2.2 Second Generation — HEG + QEC

Replace HEP with **quantum error correction (QEC)** at nodes:
- Use quantum error-correcting codes to handle imperfect operations
- Still require HEG between nodes
- Require one-way classical communication only
- Better rate than 1st gen for high-fidelity operations

**Requirements:** Higher local gate fidelity, longer memory coherence times.

### 2.3 Third Generation — QEC + QEC

**Both** entanglement generation errors and operational errors corrected by QEC.

**Key advantage:** Only one-way classical communication → faster rates, larger distances.

**Requirement:** Very high-fidelity local operations (gates, measurements) → fault-tolerant nodes. This is the "quantum computing nodes" repeater.

**Rate scaling:**
$$R_{\rm 3rd} \sim R_0 \cdot p_{\rm success}^{O(\log_2(L/L_0))}$$

Essentially polynomial overhead in distance.

---

## 3. DLCZ Repeater Architecture in Detail

**Link structure ($n$ segments):**

```
A — [mem] — M₁ — [mem] — M₂ — ... — Mₙ₋₁ — [mem] — B
     ↑    BSM    ↑    BSM              ↑    BSM    ↑
   seg 1        seg 2                seg n
```

**Step 1:** All adjacent pairs generate entanglement simultaneously (independently).
- Time per attempt: $t_0 = L_0/c$
- Success probability per attempt: $p_s = p\eta_{\rm trans}\eta_{\rm det}$
- Expected attempts: $1/p_s$

**Step 2:** Once all adjacent pairs have entanglement (heralded), perform BSMs at intermediate nodes (nested).

**Expected entanglement generation time:**
$$T \approx \frac{L}{c} \cdot \frac{\ln 2}{p_s} \cdot 2^{n-1}$$

For $n$ segments, the factor $2^{n-1}$ comes from the nested waiting (need all links to succeed before swapping).

**Memory requirement:** $T_{\rm mem} \gg T_{\rm link} = L_0/c$ (memory must survive while waiting for adjacent link to succeed).

For $L_0 = 50$ km: $T_{\rm link} = 0.25$ ms. Current AFC memories reach >100 ms — sufficient!

---

## 4. Memory-Enhanced Repeaters

### 4.1 Multiplexed AFC Memories

Store $N_{\rm modes}$ temporal modes simultaneously → speedup by $N_{\rm modes}$ in entanglement generation rate.

$$R_{\rm multiplex} = N_{\rm modes} \cdot R_{\rm single}$$

**Demonstration (2024):** 800-mode AFC memory → 800× improvement over single-mode storage.

### 4.2 Spin-Photon Interface Repeaters

Use **quantum dot spin** or **NV center** as quantum memory:
- Spin initialized by optical pumping
- Photon emission entangled with spin state: $(|\uparrow\rangle + |\downarrow\rangle)/\sqrt{2} \to |\uparrow, H\rangle + |\downarrow, V\rangle)/\sqrt{2}$
- Two-photon BSM between two such systems → entangles spins

**Advantages:**
- Fast local gates (ns–μs)
- Long coherence times (NV: ms at room temp, μs–ms for QDs)
- Direct coupling to photons at ZPL wavelength

**Challenges:**
- ZPL photons at non-telecom wavelengths → need quantum frequency conversion
- Low photon coupling efficiency without cavity enhancement

---

## 5. All-Photonic Repeaters

**Azuma et al. (2015):** Repeaters using only photons + linear optics + BSMs. No quantum memories required.

**Key idea:** Create **repeater graph states (RGS)** — large photonic cluster states — at each node. These substitute for quantum memories through their entanglement structure.

**Resource:** An $m$-photon RGS at each node. For a loss rate $\eta_{\rm loss}$:

$$m_{\rm min} = \frac{2}{\eta_{\rm loss}^2}$$

**Trade-off:** Higher photon loss → exponentially larger cluster state needed.

**Advantage:** No memory decoherence, no need for atom-photon coupling.

**Challenge:** Generating large photonic cluster states deterministically — requires high-efficiency single-photon sources and deterministic gates.

---

## 6. Current State and Quantum Network Demonstrations

### 6.1 Metropolitan Fiber Networks

| Network | Year | Distance | Nodes | Technology |
|---------|------|---------|-------|-----------|
| DARPA (Cambridge, MA) | 2004 | 10 km | 6 | QKD only |
| Tokyo QKD Network | 2010 | 45 km | 4 | MDI-QKD |
| China — Hefei | 2012 | 40 km | 5 | BB84 |
| China — Beijing-Shanghai | 2016 | 2000 km | 32 nodes | Trusted node QKD |
| Cambridge (Toshiba) | 2021 | 300 km | 2 | QKD |

### 6.2 Satellite Quantum Communication

- **Micius (China, 2016):** QKD over 1200 km ground-to-satellite, quantum teleportation at 1400 km
- **Eagle-1 (ESA, planned 2027):** European QKD satellite
- **Planned quantum internet backbone:** Chain of satellites + ground stations

### 6.3 Recent Entanglement Swapping Demonstrations

- **2018:** TU Delft — entanglement swapping between NV centers over 30 km fiber
- **2020:** USTC — entanglement over 50 km fiber delay line using NV centers
- **2022:** TU Delft — 3-node quantum network (Sophia, Darwin, Charlie) — first multi-node quantum network with memory
- **2023:** NIST — metropolitan-scale quantum network testbed

---

## 7. The Quantum Internet Vision

**Wehner, Elkouss & Hanson (Science, 2018)** — roadmap for quantum internet:

| Stage | Capability | Technology |
|-------|-----------|-----------|
| Trusted node QKD | Classical node relays | Deployed today |
| Prepare-and-measure | One node sends, other measures | Near term |
| Entanglement | Two nodes share Bell pairs | 5–10 years |
| Quantum memory | Store and forward | 5–10 years |
| Fault-tolerant | Full error correction | 15–20 years |
| Universal | Full quantum computing nodes | 20+ years |

---

## References

1. H.-J. Briegel et al., "Quantum repeaters: the role of imperfect local operations in quantum communication," *PRL* **81**, 5932 (1998) — original quantum repeater paper
2. L.-M. Duan et al., "Long-distance quantum communication with atomic ensembles and linear optics," *Nature* **414**, 413 (2001)
3. S. Muralidharan et al., "Optimal architectures for long-distance quantum communication," *Sci. Rep.* **6**, 20463 (2016) — 3-generation classification
4. K. Azuma, K. Tamaki & H.-K. Lo, "All-photonic quantum repeaters," *Nat. Commun.* **6**, 6787 (2015)
5. M. Pompili et al., "Realization of a multinode quantum network of remote solid-state qubits," *Science* **372**, 259 (2021)
6. S. Wehner, D. Elkouss & R. Hanson, "Quantum internet: A vision for the road ahead," *Science* **362**, eaam9288 (2018)

---

**Prev:** [[22 - Photonic Quantum Memory]] | **Next:** [[24 - Quantum Sensing and Metrology]]
