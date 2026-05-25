17th May '26

Tags: [[quantum]] [[photonics]]

# 29 — Photonic Quantum Networks

> **Why this matters:** Photonic quantum networks are the physical implementation of the quantum internet. They connect quantum processors, quantum memories, and users using photons as the information carrier. Understanding the node architecture, entanglement distribution, multiplexing strategies, and the roadmap from classical to quantum internet is the capstone of this entire book.

**Part of:** [[00 - Index]] | **Prev:** [[28 - Topological Photonics]] | **Back to Index:** [[00 - Index]]

---

## 0. Foundation First

A photonic quantum network connects stationary quantum systems with flying photonic states. The key resource is not only "sending qubits"; it is creating, storing, swapping, and using entanglement across distance.

Build a network picture from roles:
- photons carry quantum states between places
- matter systems can store and process local quantum information
- classical messages herald success and coordinate feedforward
- repeaters and memories fight loss and waiting time

**Relatable example:** A distributed computer needs links, buffers, processors, and protocols. A quantum network needs analogous roles, but copying and measuring unknown quantum states are restricted, so entanglement becomes the central currency.

Applications then sit on top of that stack: key distribution, remote computation, distributed sensing, clock links, and eventually networked quantum processors.

**Common confusion:** A quantum internet is not a faster classical internet. Its distinctive capabilities come from quantum states and entanglement that classical packets cannot represent.

**Foundation checkpoint:** Explain why a network node usually needs both an optical interface and a local matter system.

---

## 1. The Quantum Network Stack

### 1.1 Classical vs. Quantum Networks

| Layer | Classical | Quantum |
|-------|---------|-------|
| Physical | Fiber, radio waves | Fiber (telecom), free space, satellite |
| Link | Ethernet, WiFi | QKD link, entanglement link |
| Network | IP routing | Entanglement routing |
| Transport | TCP | Quantum error correction |
| Application | HTTP, data | Quantum computation, blind QC, DIQKD |

**Key differences:**
- Quantum states cannot be copied (no-cloning) → no classical amplifiers
- Quantum states decohere → time is precious
- Measurement destroys quantum state → routing requires careful protocol design
- Entanglement is the quantum network resource (not just bits)

### 1.2 Network Types by Capability

**Wehner-Elkouss-Hanson roadmap (Science, 2018):**

```
Trusted node → Prepare-measure → Entanglement → Memory → Fault-tolerant → Universal
     ↑               ↑               ↑              ↑           ↑              ↑
  Deployed        Near term       5-10 yr        5-10 yr    15-20 yr       20+ yr
  (QKD today)
```

---

## 2. Quantum Network Node Architecture

### 2.1 Matter Qubit Nodes

A quantum node contains:
1. **Matter qubit** (long-lived quantum memory): NV center, quantum dot, trapped ion, atomic ensemble, superconducting qubit
2. **Photon-emitter interface**: Convert qubit state to/from photon
3. **Local processing**: Single-qubit gates, Bell state measurement
4. **Optical interface**: Collect and route photons

**Spin-photon entanglement generation:**
$$|+z\rangle_{\rm spin} = \frac{|\uparrow\rangle + |\downarrow\rangle}{\sqrt{2}} \xrightarrow{\rm optical\,\pi\text{-pulse}} \frac{|\uparrow, H\rangle + |\downarrow, V\rangle}{\sqrt{2}} = |\Phi^+\rangle$$

A $\pi$ pulse resonant with one spin state generates spin-polarization entanglement. Detecting the polarization of the emitted photon projects the spin.

### 2.2 Photon-Mediated Entanglement Generation

**Barrett-Kok protocol:** Two nodes $A$ and $B$ each generate spin-photon entanglement. Photons sent to a central beamsplitter for HOM interference and measurement. On post-selected outcome: spins $A$ and $B$ are entangled.

$$|\psi\rangle_{AB} = \frac{|\uparrow\rangle_A|\downarrow\rangle_B + |\downarrow\rangle_A|\uparrow\rangle_B}{\sqrt{2}} = |\Psi^-\rangle$$

**Probability per attempt:** $p = \eta_{\rm phot}\eta_{\rm fiber}(L/2)\eta_{\rm BSM}/2$

For 100 km link: $\eta_{\rm fiber} \approx 10^{-2}$, so $p \sim 10^{-3}$–$10^{-2}$.

Repeated attempts until success (heralded by coincidence detection) → **probabilistic but heralded** entanglement.

---

## 3. Integrated Photonic Network Nodes

### 3.1 Chip-Scale Quantum Nodes

Modern quantum nodes are moving toward integration:

**Diamond-photonics hybrid node** (2025):
- NV center in diamond membrane
- Bonded onto SiN waveguide chip
- Photon collection via evanescent coupling: >90% into waveguide
- Waveguide routes to on-chip filters, MZI BSM, and SNSPDs
- Classical electronics co-integrated for real-time feedforward

**Silicon quantum dot node (IBM/Intel research):**
- Si quantum dot spin qubits
- Integrated on Si PIC for photon routing
- Long-term: monolithic Si qubit + photonics integration

### 3.2 Modular Architecture

**PsiQuantum architecture (2025):**
- Each "module" = silicon photonic chip with ~100,000 components
- Multiple modules linked by fiber
- Modules contain: QD photon pair sources, SNSPDs, MZI networks, feedforward logic
- Goal: connect thousands of modules for fault-tolerant quantum computation

---

## 4. Wavelength Division Multiplexing (WDM) for Quantum Networks

**Classical WDM:** Multiple wavelength channels in one fiber (C-band, 100 GHz spacing, ~80 channels).

**Quantum WDM:**
- Route multiple quantum channels on different wavelengths simultaneously
- SPDC produces **spectrally broad entanglement** — can be demultiplexed into many individual channel pairs
- Each channel pair = one entanglement link in the network

**Frequency-bin entanglement** (alternative): SPDC photon pair in a superposition of frequency modes → qudit encoding.

**Noise management:**
- Raman scattering from classical signals contaminates quantum channels
- Separate quantum and classical on different fibers, or use careful WDM filtering
- O-band for classical, C-band for quantum (or vice versa)

---

## 5. Free-Space Quantum Networks

### 5.1 Free-Space Ground Links

**Turbulence:** Atmospheric turbulence causes beam wander and wavefront distortion → reduces coupling into single-mode fiber.

**Solutions:**
- Adaptive optics (AO): Correct wavefront with deformable mirror
- Large receiving telescopes: increase collection
- Satellite uplinks typically at night: lower turbulence, less background

**Record ground-ground:** 144 km free-space QKD (Zeilinger group, 2007, Canary Islands).

### 5.2 Satellite Quantum Links

Satellites enable:
- Long-distance links impossible over fiber (> 1000 km)
- Global quantum network without trusted relay nodes
- **Quantum key distribution** ground-to-satellite
- **Entanglement distribution** across continents

**Micius (QUESS) satellite (China, 2016):**
- Altitude: 500 km LEO
- 532 nm pump laser → 780 nm entangled pairs
- **QKD:** 1200 km ground-to-satellite, key rate 1.1 kbps
- **Teleportation:** 1400 km to satellite (incoming photon teleported to ground station)
- **Entanglement:** 1200 km — Bell inequality violation between two ground stations
- **Intercontinental QKD** (2018): Beijing–Vienna via satellite relay

**Planned satellites:**
- **EAGLE-1 (ESA/SES, 2027):** European QKD satellite, 300–800 km LEO
- **QEYSSat (Canada):** Quantum Encryption and Science Satellite (in development)
- **China:** GEO quantum satellite planned for 2026+

---

## 6. Quantum Network Protocols

### 6.1 Entanglement Purification

**Protocol:** Take $n$ imperfect Bell pairs → produce fewer but higher-fidelity pairs.

**BBPSSW (Bennett et al. 1996):** Two pairs, bilateral XOR + compare parity:
- Input: two pairs of fidelity $F$
- Output: one pair of fidelity $F' > F$ (with some probability)
- Requires two-way classical communication

**Fidelity improvement (for $|\Phi^+\rangle$ target):**
$$F' = \frac{F^2 + ((1-F)/3)^2}{F^2 + 2F(1-F)/3 + 5((1-F)/3)^2}$$

For $F = 0.75 \to F' = 0.80$.

**Hashing:** Many pairs → fewer pairs of arbitrarily high fidelity (requires large blocks).

### 6.2 Quantum Teleportation in Networks

Teleportation transfers quantum states between nodes without physical particle transport:
- **Channel:** Pre-shared Bell pair between Alice and Bob
- **Cost:** 1 Bell pair + 2 classical bits per qubit teleported
- **Gate teleportation:** Teleport with ancilla resource state = apply gate during teleportation

In a quantum network: teleportation moves quantum states between nodes.
**Quantum gate teleportation** = blind quantum computation (server performs gates, client sends/receives teleported qubits).

### 6.3 Blind Quantum Computing

**Broadbent-Fitzsimons-Kashefi (2009):** Client with only ability to prepare qubits + universal quantum computer server:
- Client teleports resource qubits to server
- Server performs adaptive measurement-based QC
- Client's computation is completely hidden from server

**Photonic implementation:** Client needs only polarization control (HWP + QWP) — no quantum memory, no two-qubit gates.

---

## 7. Current Quantum Network Testbeds (2024–2026)

| Network | Location | Scope | Key technology | Status |
|---------|---------|-------|--------------|--------|
| NIST testbed | Boulder, CO, USA | Metro (~20 km) | SNSPDs, fiber | Active |
| QUNET | Germany | National backbone | Quantum repeaters | Deployed 2025 |
| Amsterdam QIA | Netherlands | City-scale | NV center nodes | Active |
| UK Quantum Network | Bristol-London | ~200 km | Si photonics | Active |
| Chicago (FQNET) | Fermilab | ~50 km | Entanglement distribution | Active |
| Tokyo QKD | Japan | Metro | CV-QKD | Active |
| China quantum backbone | Beijing-Shanghai | 2000 km | Trusted nodes | Active |

---

## 8. Quantum Internet Alliance (QIA) Roadmap

The **QIA** (European consortium) defines a six-stage quantum internet development:

1. **Trusted-node QKD** (now)
2. **Prepare-and-measure** (2–5 years)
3. **Entanglement distribution** (5–10 years)
4. **Quantum memory** networks (10–15 years)
5. **Fault-tolerant** quantum communication (15–20 years)
6. **Quantum computing** nodes everywhere (20+ years)

**Physical requirements per stage:**
- Stage 3: Memory-less entanglement (optical midpoint BSM)
- Stage 4: Quantum memory with $T_s > L/c$, $\eta > 50\%$
- Stage 5: Fault-tolerant local operations, QEC codes

---

## 9. The Quantum Internet Vision

A fully realized quantum internet enables:
- **Unconditionally secure communication** (DIQKD — no device trust needed)
- **Blind quantum computation** (privacy-preserving cloud QC)
- **Distributed quantum sensing** (global atomic clock network, dark matter searches)
- **Multi-party quantum cryptography** (secret sharing, voting protocols)
- **Distributed quantum computing** (connect small quantum processors into large virtual machines)

---

## References

1. H.J. Kimble, "The quantum internet," *Nature* **453**, 1023 (2008) — visionary review
2. S. Wehner, D. Elkouss & R. Hanson, "Quantum internet: A vision for the road ahead," *Science* **362**, eaam9288 (2018)
3. M. Pompili et al., "Realization of a multinode quantum network of remote solid-state qubits," *Science* **372**, 259 (2021) — 3-node network
4. J. Yin et al., "Satellite-based entanglement distribution over 1200 kilometers," *Science* **356**, 1140 (2017)
5. S. Pirandola et al., "Fundamental limits of repeaterless quantum communications," *Nat. Commun.* **8**, 15043 (2017) — PLOB bound
6. Review: "Recent progress towards large-scale integrated photonic quantum computation," *npj Nanophotonics* (2026)

---

**Prev:** [[28 - Topological Photonics]] | **Back to start:** [[00 - Index]]

---

*End of Photonics Book — [[00 - Index]]*
