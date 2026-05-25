17th May '26

Tags: [[quantum]] [[photonics]]

# 27 — Quantum Dots and Nanophotonics

> **Why this matters:** Quantum dots are currently the leading platform for high-quality on-demand single photons and entangled photon pairs. Nanophotonics — the engineering of light at the nanoscale — provides the cavity structures needed to extract, direct, and couple QD photons efficiently. Understanding QD physics and nanophotonic enhancement is essential for practical quantum photonic hardware.

**Part of:** [[00 - Index]] | **Prev:** [[26 - Cavity QED]] | **Next:** [[28 - Topological Photonics]]

---

## 0. Foundation First

A quantum dot is a small semiconductor region that confines charge carriers tightly enough to produce atom-like optical transitions inside a solid-state device.

That creates a useful pairing:
- the dot provides discrete emission events
- nanophotonic structure decides where the emitted light goes and how efficiently it is collected

**Relatable example:** A tiny bell may ring with a clear note, but a room or horn determines whether the sound reaches your microphone. Quantum dots provide the emitter; cavities, gratings, pillars, and waveguides provide the optical environment.

The learning order matters:
1. excitons and biexcitons give the optical transitions
2. dephasing and spectral wandering spoil photon matching
3. Purcell enhancement and mode engineering improve speed, direction, and usefulness

**Common confusion:** "Artificial atom" is an analogy, not an identity. A dot lives in a material environment with phonons, charge noise, fabrication variation, and coupling constraints.

**Foundation checkpoint:** Explain why a dot that emits one photon per trigger can still fail an indistinguishability test.

---

## 1. Quantum Dot Physics

### 1.1 Confinement and Discrete Energy Levels

A **quantum dot (QD)** is a nanoscale semiconductor inclusion (typically 5–30 nm diameter) that confines charge carriers (electrons and holes) in all three spatial dimensions.

**Confinement energies** (particle-in-a-box approximation):
$$E_n \sim \frac{\pi^2\hbar^2}{2m^* L^2}n^2$$

For InAs QD in GaAs: confinement energy $\sim 100$ meV → level spacing >> $k_BT$ at cryogenic temperatures → atom-like discrete spectrum.

**Formation:** Stranski-Krastanov (SK) growth — InAs deposited on GaAs. After 1.7 monolayers (wetting layer), QDs spontaneously nucleate as 3D islands to relieve strain. Typical density: $10^8$–$10^{11}$ cm$^{-2}$.

**Exciton:** Electron-hole pair bound by Coulomb attraction. **Exciton binding energy** in QD: $\sim 20$ meV (much larger than bulk $\sim 5$ meV).

### 1.2 Optical Transitions

**Neutral exciton (X⁰):** One electron + one hole → emission at ZPL frequency $\hbar\omega_X = E_g + E_e + E_h - E_b$ (gap + electron confinement + hole confinement - binding energy).

**Charged exciton (trion X⁻, X⁺):** Two electrons + one hole (X⁻) or one electron + two holes (X⁺). Single photon emission from the trion has no fine-structure splitting → better for identical single photons.

**Biexciton (XX):** Two excitons. Cascade $XX \to X \to$ ground state emits two photons → **polarization-entangled photon pair source** (when FSS = 0).

### 1.3 Fine Structure Splitting (FSS)

Neutral exciton has two degenerate states ($|H\rangle$ and $|V\rangle$ polarized) in ideal QD. In real QDs, anisotropic exchange interaction lifts this degeneracy by the **FSS energy** $\delta_1$:

$$|X_{H,V}\rangle = \frac{|e_\uparrow h_\downarrow\rangle \pm |e_\downarrow h_\uparrow\rangle}{\sqrt{2}}$$

**Problem for entanglement:** If FSS $\neq 0$, the which-path information available from the intermediate state's oscillating polarization destroys entanglement in XX-X cascade.

**Solutions:**
- **Strain tuning:** Biaxial strain tunes anisotropy → $\delta_1 \to 0$
- **Electric field tuning:** Quantum-confined Stark effect
- **Magnetic field:** Mixes states (complicates polarization)
- **Post-selection with temporal filtering**

State-of-the-art: FSS $< 1\ \mu$eV achievable with combined strain + electric tuning → entangled pair fidelity $> 99\%$.

---

## 2. QD Emission Properties

### 2.1 Lifetime and Linewidth

**Radiative lifetime** $T_1$: InAs/GaAs QD: $T_1 \approx 1$ ns (free-space).

**Transform-limited linewidth:** $\hbar/T_1 \approx 0.7\ \mu$eV (Lorentzian lineshape).

**Actual linewidth** typically larger due to:
1. **Pure dephasing** $T_2^*$: phonon-exciton coupling at finite $T$. At 4 K: $\Delta\nu \sim 1$–5 GHz ($\sim \mu$eV).
2. **Charge noise**: electric field fluctuations from nearby charges → spectral diffusion (random frequency jumps). Typical: $\sim 1$–100 GHz spectral wandering.

**Indistinguishability:**
$$M = \frac{1}{1 + 2T_1/T_2^*} \approx \frac{T_2}{2T_1}$$

For transform-limited ($T_2^* \to \infty$): $M = 1$.

**Resonant excitation** eliminates re-excitation laser noise and directly excites the ZPL → best indistinguishability.

### 2.2 Phonon Sideband

At finite temperature, QDs couple to **acoustic phonons** → fraction of emission goes into a spectrally broad phonon sideband (PSB), not the ZPL.

**Debye-Waller factor** (ZPL fraction at 4 K):
$$\text{ZPL fraction} = e^{-S} \approx 0.85\text{–}0.95$$

where $S$ is the Huang-Rhys factor (typically 0.05–0.15 for InGaAs QDs).

**Impact:** Phonon-sideband photons are distinguishable from ZPL photons → reduce HOM visibility.

---

## 3. Cavity Coupling and Purcell Enhancement

See also [[26 - Cavity QED]].

**Goal:** Couple QD to a nanophotonic cavity to:
1. Speed up emission: $T_1^{\rm cav} = T_1/F_P$
2. Direct photons into a useful mode: $\beta = F_P/(F_P+1)$
3. Reduce dephasing impact: faster emission competes with $T_2^*$

**Purcell factor:**
$$F_P = \frac{3}{4\pi^2}\left(\frac{\lambda}{n}\right)^3 \frac{Q}{V_{\rm mode}} \cdot \frac{\Delta\omega^2}{\Delta\omega^2 + (\omega_X - \omega_c)^2} \cdot |\hat{\mathbf{d}} \cdot \mathbf{E}(\mathbf{r}_{\rm QD})/|\mathbf{E}|_{\rm max}|^2$$

Full formula includes:
- Spectral overlap (Lorentzian factor)
- Spatial alignment ($|\mathbf{E}(\mathbf{r}_{\rm QD})|/|\mathbf{E}|_{\rm max}$)
- Dipole orientation factor

**Practical requirement:** QD must be positioned within ~20 nm of cavity field maximum → challenging, achieved by:
- In-situ lithography: image QD position then write cavity over it
- Strain-controlled site-selective growth
- AFM-based nano-positioning

---

## 4. Nanophotonic Structures for QD Sources

### 4.1 Micropillar

**Structure:** Cylindrical mesa with DBR mirrors top and bottom. Diameter 1–5 μm.
- $Q \sim 10^4$–$10^5$ (limited by sidewall scattering)
- $F_P \sim 50$–200
- High extraction via top DBR coupling to objective
- Telecom QDs at 1300–1550 nm

**Record micropillar source (2021):** Tomm et al. — $g^{(2)}(0) = 0.003$, $M = 99.5\%$, 72% efficiency.

### 4.2 Photonic Crystal Nanocavity (PhC)

**Structure:** L3 or H1 defect in 2D photonic crystal slab.
- $Q \sim 10^5$–$10^7$
- $V \sim 0.1$–$0.5 (\lambda/n)^3$
- $F_P > 1000$ achievable
- **Challenge:** Efficient free-space collection (mode mismatch)

**Solution:** Waveguide-coupled PhC → collect into in-plane waveguide → photon efficiency > 90% into waveguide mode.

**Lodahl group (Copenhagen):** PhC QD platform with $\beta > 98\%$ into waveguide mode → near-deterministic single photons.

### 4.3 Circular Bragg Grating ("Bull's-Eye")

**Structure:** Concentric rings around QD, etched on a membrane. Acts as an antenna that directs emission upward.
- Broadband (no resonance condition required)
- High extraction efficiency: > 70% into NA 0.65 objective
- Moderate Purcell ($F_P \sim 20$)

**Advantage:** Doesn't require precise spectral alignment → more robust.

### 4.4 Nanobeam Waveguide

**Structure:** 1D photonic crystal nanobeam waveguide with defect cavity. Width ~300 nm, thickness ~250 nm.
- $Q/V$ ratio very high
- $g/2\pi$ up to several GHz (strong coupling possible)
- Can be integrated directly with waveguide network

---

## 5. Quantum Dot Entangled Photon Pair Sources

**Biexciton cascade:** XX (biexciton) → X (exciton) → G (ground state).

Each decay emits one photon:
- $\omega_{\rm XX}$: biexciton photon
- $\omega_X$: exciton photon

For FSS = 0: polarization-entangled state
$$|\psi\rangle = \frac{|H_{\rm XX}H_X\rangle + |V_{\rm XX}V_X\rangle}{\sqrt{2}}$$

**Advantages over SPDC:**
- **Deterministic on-demand generation** (one pair per pulse, not Poissonian)
- **No multi-pair events** → $g^{(2)}_{\rm XX-X}(0) = 0$
- **Telecom wavelength available** (InAs/InP QDs at 1550 nm)

**Current performance:**
- Entanglement fidelity $F > 98\%$ (with strain tuning)
- Pair extraction efficiency $> 60\%$
- $g^{(2)}(0) < 0.01$

---

## 6. Telecom-Band Quantum Dots

Critical for fiber-based quantum networks (C-band: 1530–1565 nm).

**Material systems:**
- **InAs/InP QDs:** Direct gap, ZPL at 1550 nm, best for telecom
- **InAs/GaAs QDs (strained):** Usually 900–1300 nm; can be shifted to 1300 nm with strain
- **InGaAs/GaAs QDs:** Wavelength tunable 1000–1300 nm

**Challenges at telecom:**
- Lower bandgap contrast → more phonon coupling
- Fewer mature cavity fabrication processes
- Need for InP photonics integration

**2024 status:** Several groups have demonstrated telecom C-band QD single photons at 1550 nm with $g^{(2)}(0) < 0.05$ and $M > 80\%$.

---

## 7. Quantum Frequency Conversion (QFC)

Convert QD photons (typically 700–900 nm) to telecom wavelengths while preserving quantum state.

**Method:** Difference-frequency generation (DFG) in PPLN:
$$\omega_{\rm QD} + \omega_{\rm pump} \to \omega_{\rm telecom}$$

Or sum-frequency generation:
$$\omega_{\rm QD} \to \omega_{\rm telecom} + \omega_{\rm pump}$$

**Key requirement:** Convert photon wavelength without disturbing polarization state or coherence.

**State-of-the-art:** Conversion efficiency > 50% from 738 nm (SiV in diamond) → 1588 nm. Preserves single-photon purity and coherence. Enables hybrid quantum network nodes.

---

## References

1. P. Lodahl, S. Mahmoodian & S. Stobbe, "Interfacing single photons and single quantum dots with photonic nanostructures," *Rev. Mod. Phys.* **87**, 347 (2015) — comprehensive review
2. N. Tomm et al., "A bright and fast source of coherent single photons," *Nat. Nanotechnol.* **16**, 399 (2021)
3. R. Uppu et al., "Scalable integrated single-photon source," *Science Advances* **6**, eabc8268 (2020)
4. F. Basso Basset et al., "Entanglement swapping with photons generated on demand by a quantum dot," *PRL* **123**, 160501 (2019)
5. M. Reindl et al., "Phonon-assisted two-photon interference from remote quantum emitters," *Nano Lett.* **17**, 4090 (2017)

---

**Prev:** [[26 - Cavity QED]] | **Next:** [[28 - Topological Photonics]]
