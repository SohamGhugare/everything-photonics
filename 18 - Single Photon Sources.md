17th May '26

Tags: [[quantum]] [[photonics]]

# 18 — Single Photon Sources and Detectors

> **Why this matters:** Single photons are the fundamental qubit in photonic quantum computing and quantum communication. The quality of the single-photon source — purity, efficiency, and indistinguishability — directly limits the performance of every quantum photonic application. This note covers the main source platforms (QDs, NV centers, SPDC) and single-photon detectors (SNSPD, SPAD, TES).

**Part of:** [[00 - Index]] | **Prev:** [[17 - Hong-Ou-Mandel Effect]] | **Next:** [[19 - Quantum Key Distribution]]

---

## 0. Foundation First

A useful single-photon source does more than make a detector click occasionally. It should put **one photon in the desired optical mode at the desired time**, with little chance of extra photons and with high compatibility with other photons.

Separate the metrics:
- purity asks whether multiphoton events are suppressed
- brightness and extraction ask how often a usable photon arrives
- indistinguishability asks whether photons can interfere with each other

**Relatable example:** For an orchestra, "a note happened" is not enough. You also care whether it arrived on cue, whether two instruments accidentally played, and whether repeated notes match pitch and timing. Single-photon engineering has the same separation of concerns.

There are two major source intuitions:
- an emitter such as a quantum dot can be triggered to relax once
- a pair source such as SPDC can herald one photon by detecting its partner

Detectors close the loop: a source claim is meaningful only relative to what photon-counting and interference measurements verify.

**Common confusion:** Heralded does not mean deterministic. A herald tells you a probabilistic source succeeded on that trial.

**Foundation checkpoint:** Explain why $g^{(2)}(0)$ and HOM visibility measure different failures of a photon source.

---

## 1. Figures of Merit for Single-Photon Sources

An ideal single-photon source produces exactly one photon per trigger pulse, in a well-defined mode, with high efficiency. The key metrics:

| Metric | Symbol | Definition | Ideal |
|--------|--------|-----------|-------|
| Single-photon purity | $g^{(2)}(0)$ | Two-photon suppression | 0 |
| Extraction efficiency | $\eta_{\rm ext}$ | Fraction of triggered photons collected | 1 |
| Indistinguishability | $M$ or $V_{\rm HOM}$ | HOM visibility with self | 1 |
| Brightness | $B$ | Photons per second into single mode | Maximize |
| Repetition rate | $f_{\rm rep}$ | Max trigger rate | Maximize |

**Combined metric (often quoted):**
$$\eta_{\rm source} = \eta_{\rm ext} \times M$$

State-of-the-art (2025): $\eta_{\rm ext} \times M \sim 0.72 \times 0.995 \approx 0.72$.

---

## 2. Quantum Dots

**Structure:** Nanometer-scale semiconductor inclusion (e.g., InAs in GaAs) that confines excitons in all three dimensions. The energy quantization creates discrete, atom-like optical transitions.

**Growth:** Mostly by molecular beam epitaxy (MBE) via Stranski-Krastanov growth mode.

**Key optical properties:**
- Emission wavelength tunable by dot size and material (~780–1600 nm)
- Radiative lifetime $T_1 \sim 1$ ns
- Zero-phonon line (ZPL) emission: sharp spectral line + phonon sideband
- **Transform-limited linewidth:** $\Delta\nu = 1/(2\pi T_1) \approx 160$ MHz

**Challenges:**
- **Charge noise:** Fluctuating charges near the dot shift the emission frequency (spectral diffusion, linewidth broadening)
- **Phonon dephasing:** Acoustic phonons cause pure dephasing at finite temperature
- **Fine structure splitting (FSS):** Breaks exciton degeneracy → splits entangled photon spectrum

**Solutions:**
- **Resonant excitation:** Excite directly into ZPL → suppresses background fluorescence, reduces dephasing
- **Strain tuning:** Piezoelectric actuators cancel FSS (for entangled pair generation)
- **Temperature cooling:** 4 K (liquid He) operation eliminates thermal phonon dephasing

### 2.1 Cavity-Enhanced QD Sources

Coupling a QD to a photonic cavity via **Purcell effect** (see [[26 - Cavity QED]]):
$$F_P = \frac{3}{4\pi^2}\frac{(\lambda/n)^3 Q}{V_{\rm mode}}$$

Purcell enhancement:
- Speeds up emission by $F_P$: $T_1^{\rm cav} = T_1/F_P$ → faster, more deterministic
- Funnels emission into cavity mode: fraction $\beta = F_P/(F_P+1)$
- Reduces dephasing impact: $M = T_2/(2T_1) \to T_2^{\rm cav}/(2T_1^{\rm cav})$

**Cavity types used with QDs:**
- **Micropillar:** Simple Fabry-Pérot with DBR mirrors, $Q \sim 10^4$, $V \sim 0.2\,(\lambda/n)^3$, $F_P \sim 50$
- **Photonic crystal cavity (L3/H0):** $Q \sim 10^5$–$10^6$, $V \sim 0.1\,(\lambda/n)^3$, $F_P > 100$
- **Circular Bragg grating (CBG/"bull's-eye"):** Broadband, high extraction, $\eta_{\rm ext} > 70\%$
- **Open Fabry-Pérot cavity:** Tunable, enables QD-fiber mode matching

### 2.2 State-of-the-Art QD Results (2024–2025)

| Metric | Value | Platform |
|--------|-------|---------|
| $g^{(2)}(0)$ | 0.0028 ± 0.0012 | InGaAs QD in DBR micropillar |
| Indistinguishability $M$ | 99.5% | InGaAs QD, resonant excitation |
| Extraction efficiency | 72% | CBG resonator + collection lens |
| Brightness (fiber-coupled) | $\sim 4 \times 10^6$ photons/s at $f = 80$ MHz | Micropillar |
| Telecom-band QD | 1550 nm, $g^{(2)}(0) < 0.02$ | InAs/InP QD |

---

## 3. NV Centers in Diamond

**Structure:** Nitrogen-vacancy (NV) center = substitutional nitrogen atom + adjacent vacancy in the diamond lattice.

**Charge states:**
- NV$^0$: neutral (ZPL at 575 nm)
- **NV$^-$**: negatively charged (ZPL at 637 nm) — quantum emitter of choice

**Optical properties:**
- ZPL at 637 nm, phonon sideband extends to ~750 nm
- Only ~4% of emission in ZPL (Debye-Waller factor 0.04)
- Room-temperature single-photon emission: $g^{(2)}(0) < 0.1$
- Spin-photon entanglement: ground state is spin-1 triplet, can be initialized, manipulated, read out optically

**Key challenge:** Low ZPL fraction → most photons go into phonon sideband → poor indistinguishability without cavity enhancement.

**Solutions:**
- **Photonic crystal cavities in diamond:** Enhance ZPL by Purcell effect
- **Nanostructuring:** Diamond nanopillars, nanowires to improve collection
- **Hybrid diamond-photonics** (2025): Transfer thin diamond membrane onto SiN PIC → NV center coupled to low-loss SiN waveguide

**Spin coherence:** $T_2 \sim$ ms at room temp → NV center also functions as a **quantum memory** — see [[22 - Photonic Quantum Memory]].

---

## 4. SPDC — Heralded Single Photons

**Working principle:** Detect one photon of a pair (herald) → the other photon (signal) is the heralded single photon.

**Properties:**
- **Probabilistic:** each pulse produces a pair with probability $\mu \ll 1$ → efficiency $\eta = \mu\eta_{\rm det}$
- **Multi-pair events:** rate $\sim \mu^2$ → $g^{(2)}(0) \approx 2\mu/(1+\mu^2) \approx 2\mu$ for small $\mu$
- **Tradeoff:** increasing $\mu$ increases rate but worsens $g^{(2)}$

**Optimal operation:**
$$\mu \sim 0.1 \to g^{(2)}(0) \approx 0.2, \quad R \approx 0.1\eta_{\rm det}$$

For high purity: $\mu \ll 1$, bright detectors needed.

**Spectrally pure heralded photons:** When the signal-idler joint spectral amplitude (JSA) is **factorable**, detecting the herald collapses the signal to a pure frequency state:

$$f(\omega_s, \omega_i) = \phi_s(\omega_s)\phi_i(\omega_i) \Rightarrow M = 1$$

Achieved by group-velocity matching and pump bandwidth engineering in PPKTP, PPLN, etc.

**Current best SPDC indistinguishabilities:**
- Spectral purity $>99\%$ from PPKTP waveguide (Ansari et al. 2018)
- Heralded HOM visibility $>97\%$ from PPLN ridge waveguide (2024)

---

## 5. Other Single-Photon Sources

### 5.1 Silicon Carbide (SiC) Color Centers
- Divacancy (VV) in 4H-SiC: ZPL at 1078 nm (telecom O-band)
- Silicon vacancy (V$_{\rm Si}$) in 4H-SiC: ZPL at 917 nm
- **Key advantage:** CMOS-compatible material
- $g^{(2)}(0) < 0.1$ at room temperature

### 5.2 2D Material Emitters (hBN, TMDs)
- Single emitters in **hexagonal boron nitride (hBN)**: ZPL 550–900 nm, room temperature
- $g^{(2)}(0) < 0.1$ at room temp; $g^{(2)}(0) < 0.01$ at cryogenic temp
- Bright (~10⁶ photons/s) but spectrally inhomogeneous

### 5.3 Single Molecules
- Dibenzanthanthrene (DBATT), terrylene in solid matrices at cryogenic temperature
- Transform-limited linewidth, $M > 99\%$, $g^{(2)}(0) \approx 0$
- Position control difficult, not scalable

---

## 6. Single-Photon Detectors

### 6.1 Superconducting Nanowire Single-Photon Detector (SNSPD)

**Operating principle:** A superconducting nanowire (NbN, NbTiN, WSi, MoSi — 4–10 nm thick, ~100 nm wide) biased just below critical current. An absorbed photon breaks Cooper pairs → creates hotspot → local normal-state region → resistive voltage pulse.

| Parameter | Value |
|---------|-------|
| Detection efficiency (DE) | >98% (system, at 1550 nm) |
| Dark count rate (DCR) | < 0.1 cps |
| Timing jitter | < 3 ps (best) |
| Dead time | ~10 ns |
| Operating temperature | 1–4 K |
| Max count rate | ~100 MHz |

**State-of-the-art:** System DE = 98.5% at 1550 nm (NIST, 2020). On-chip integrated SNSPD on Si waveguide: 92% efficiency.

**Photon-number resolution:** Arrays of SNSPDs (or multi-element SNSPD) can distinguish $n$ photons by counting simultaneous clicks.

### 6.2 Single-Photon Avalanche Diode (SPAD)

**Si SPAD (visible):**
- DE: 50–80% at 700 nm
- DCR: 50–500 cps
- Jitter: 50–500 ps
- Room temperature
- Integrated CMOS-compatible

**InGaAs/InP SPAD (telecom):**
- DE: 10–25% at 1550 nm in gated mode
- DCR: ~1000 cps
- Requires cooling to 200–250 K

### 6.3 Transition Edge Sensor (TES)

A superconducting calorimeter cooled to ~100 mK. The photon heats the device, raising resistance → measured current drop.

| Parameter | Value |
|---------|-------|
| Detection efficiency | ~95–98% |
| Photon-number resolution | Yes (up to ~10 photons) |
| Jitter | ~100 ns |
| DCR | ~0 |
| Operating temperature | 100–200 mK |

TES is the gold standard for photon-number-resolving detection — essential for boson sampling (see [[21 - Boson Sampling]]).

---

## References

1. P. Senellart, G. Solomon & A. White, "High-performance semiconductor quantum-dot single-photon sources," *Nat. Nanotechnol.* **12**, 1026 (2017)
2. N. Tomm et al., "A bright and fast source of coherent single photons," *Nat. Nanotechnol.* **16**, 399 (2021)
3. B. Korzh et al., "Demonstration of sub-3 ps temporal resolution with a superconducting nanowire single-photon detector," *Nat. Photon.* **14**, 250 (2020)
4. E. Knill, R. Laflamme & G.J. Milburn, "A scheme for efficient quantum computation with linear optics," *Nature* **409**, 46 (2001)
5. Review: Solid-state single-photon sources, *Advanced Functional Materials* (2024)

---

**Prev:** [[17 - Hong-Ou-Mandel Effect]] | **Next:** [[19 - Quantum Key Distribution]]
