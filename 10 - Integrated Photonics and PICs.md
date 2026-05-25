17th May '26

Tags: [[photonics]]

# 10 — Integrated Photonics and Photonic Integrated Circuits

> **Why this matters:** Photonic integrated circuits (PICs) are the path to scalable quantum photonics. Free-space setups with bulk optics are unstable and unscalable; on-chip photonics enables phase-stable interferometers, dense integration, and eventual mass manufacturing. State-of-the-art photonic quantum computers use silicon photonic chips with hundreds of components. Understanding PICs is essential for anyone building quantum photonic systems.

**Part of:** [[00 - Index]] | **Prev:** [[09 - Optical Fibers and Waveguides]] | **Next:** [[11 - Silicon Photonics]]

---

## 0. Foundation First

A photonic integrated circuit turns an optical table into a chip. Waveguides replace free-space paths, directional couplers replace beam splitters, and phase shifters replace moving mirrors or delay plates.

The basic chip vocabulary is small:
- a waveguide moves a mode
- a coupler mixes two modes
- a phase shifter changes interference
- a resonator stores selected frequencies longer than others
- an input/output coupler connects the chip to fiber or free space

**Relatable example:** If free-space optics is a breadboard full of cables and knobs, a PIC is a routed circuit board for light. The same interference rules remain; the geometry becomes lithographically repeatable.

Quantum photonics cares about PICs because phase drift and loss compound quickly when many modes are involved. Integration can improve stability and scale, but it does not magically remove coupling loss or fabrication error.

**Common confusion:** A PIC is not automatically "quantum." It becomes quantum hardware when sources, transformations, measurements, and loss budgets support the desired optical quantum state.

**Foundation checkpoint:** Explain how two couplers plus a phase shift become a tunable optical switch through interference.

---

## 1. Waveguide Fundamentals

An **integrated waveguide** confines light by total internal reflection in a high-index core surrounded by lower-index cladding — the same principle as optical fiber, but in a planar geometry.

**Slab waveguide:** Core of thickness $d$ sandwiched between claddings.

**Channel waveguide:** Core of width $w$ × height $h$ — fully confines light in 2D. Used in actual PICs.

**Mode condition** (TE modes in slab waveguide):
$$\tan\left(\kappa\frac{d}{2}\right) = \frac{\gamma}{\kappa}, \quad \kappa^2 + \gamma^2 = k_0^2(n_{\rm co}^2 - n_{\rm cl}^2)$$

**Effective refractive index:** $n_{\rm eff} = \beta/k_0$ where $\beta$ is the propagation constant.

**Single-mode condition:**
$$\frac{\pi w}{\lambda} \sqrt{n_{\rm co}^2 - n_{\rm cl}^2} < \pi/2$$

**Propagation loss** in state-of-the-art waveguides:
- Si wire waveguide (450 × 220 nm, SOI): ~2–3 dB/cm
- SiN waveguide (800 nm × 400 nm): ~0.1–1 dB/cm
- LiNbO₃ thin-film: ~0.03 dB/cm (state-of-the-art, 2023)

---

## 2. Directional Coupler

Two waveguides brought in close proximity — evanescent coupling transfers power between them.

**Coupled-mode equations:**
$$\frac{da_1}{dz} = -i\kappa a_2, \quad \frac{da_2}{dz} = -i\kappa a_1$$

Solution for identical waveguides ($\Delta\beta = 0$):
$$a_1(z) = a_1(0)\cos(\kappa z)$$
$$a_2(z) = -ia_1(0)\sin(\kappa z)$$

**Power coupling ratio:**
$$C = \sin^2(\kappa L)$$

**50:50 beamsplitter:** $L = \pi/(4\kappa)$ → $C = 0.5$

The directional coupler is the on-chip equivalent of a bulk beam splitter — fundamental building block of the [[17 - Hong-Ou-Mandel Effect]] and all linear optical gates.

---

## 3. Mach-Zehnder Interferometer (MZI)

Two directional couplers + two arms of lengths $L_1, L_2$:

$$T = \cos^2\left(\frac{\Delta\phi}{2}\right), \quad \Delta\phi = \frac{2\pi n_{\rm eff}}{\lambda}\Delta L + \phi_{\rm heater}$$

**Phase shifter mechanisms:**
- **Thermo-optic (TO) heater:** Metal resistor on top of waveguide. $\partial n/\partial T \approx 1.8 \times 10^{-4}$ K⁻¹ for Si. Slow (ms), but zero DC power in steady state (for digital systems).
- **Electro-optic (EO) modulator:** Change refractive index via applied voltage (Pockels effect in LiNbO₃/AlN, or plasma dispersion in Si). Fast (<10 ps) — required for QKD (GHz) and quantum state preparation.
- **Free carrier injection/depletion:** In Si, varies carrier density to change index (plasma dispersion). Fast but lossy.

**Programmable photonic mesh:** Array of MZIs and phase shifters implementing arbitrary unitary:
$$U = \prod_k R(\theta_k, \phi_k)$$

Any $N \times N$ unitary on optical modes can be decomposed into $O(N^2)$ MZIs (Reck or Clements decomposition). This is the architecture of programmable photonic quantum computers.

---

## 4. Ring Resonators and Microresonators

A ring waveguide of radius $R$ evanescently coupled to a bus waveguide.

**Resonance condition:**
$$m\lambda = n_{\rm eff} \cdot 2\pi R, \quad m \in \mathbb{Z}$$

**Free spectral range:**
$$\Delta\lambda_{\rm FSR} = \frac{\lambda^2}{n_g \cdot 2\pi R}, \quad n_g = n_{\rm eff} - \lambda\frac{dn_{\rm eff}}{d\lambda}$$

**Quality factor:**
$$Q = \frac{\lambda}{\delta\lambda} = \frac{n_g \cdot 2\pi R \cdot \mathcal{F}}{\lambda}$$

State-of-the-art $Q$ values:
- Si ring: $Q \sim 10^5$–$10^6$
- SiN ring: $Q \sim 10^7$–$10^8$
- LiNbO₃ disk: $Q \sim 10^8$–$10^9$ (2022 record: $Q > 10^9$)

**Applications:**
- Wavelength-selective filters and multiplexers
- Add-drop multiplexers for WDM
- Nonlinear photon-pair generation via FWM (enhanced by cavity resonance)
- Optical frequency comb generation

**FWM in rings:** Photon pair generation rate scales as $Q^2/V$ — high $Q$ and small volume are crucial. See [[11 - Silicon Photonics]].

---

## 5. Photonic Platforms Comparison

| Platform | Index contrast | Waveguide loss | EO bandwidth | Nonlinearity | Key use |
|----------|---------------|---------------|-------------|-------------|---------|
| Silicon-on-insulator (SOI) | High (3.5/1.44) | 2–3 dB/cm | GHz (plasma) | FWM moderate | Integration, modulators |
| Silicon Nitride (SiN) | Medium (2.0/1.44) | 0.1–0.5 dB/cm | None native | Low | Low-loss passive |
| Lithium Niobate (LN) | Medium (2.2/1.44) | 0.03 dB/cm | 100+ GHz | SPDC ($\chi^{(2)}$) | EO modulation, SPDC |
| AlGaAs | High (3.3/1.0) | 1–2 dB/cm | GHz | Very high FWM, SHG | Photon pairs, frequency conversion |
| InP | High | 1–3 dB/cm | GHz (direct gain) | Moderate | Integrated lasers + detectors |
| Diamond | Medium | 0.3 dB/cm | — | — | NV center integration |

---

## 6. Grating Couplers and Edge Couplers

**Interface between chip and fiber/free-space:**

**Grating coupler:** Periodic corrugation on waveguide surface diffracts light out of/into chip at an angle. Bandwidth ~30–50 nm, coupling efficiency ~70–85% (state-of-the-art with apodization).

**Edge coupler (inverse taper):** Waveguide tapers to a narrow tip at the chip edge. Larger spot size → better overlap with fiber. Coupling efficiency >90% achievable, broader bandwidth.

**For quantum photonics:** Efficient fiber-chip coupling is critical because lost photons cannot be recovered. High coupling efficiency is a key engineering challenge.

---

## 7. Integrated Photodetectors

**Germanium photodetector (Ge-PD)** on SOI platform:
- Responsivity: ~0.9–1.0 A/W at 1550 nm
- Bandwidth: >50 GHz
- Used for classical optical communications

**Superconducting Nanowire Single-Photon Detector (SNSPD) on chip:**
- Efficiency >98% demonstrated on-chip (2022, NIST)
- Dark count rate: <1 cps
- Jitter: <5 ps
- Requires cryogenic operation (~1 K)

**Single-photon avalanche diode (SPAD) on Si:**
- Works at room temperature, but lower efficiency (~20–30% at 800 nm) and more noise

See [[18 - Single Photon Sources]] for detector details.

---

## 8. Reconfigurable Photonic Processors

State-of-the-art programmable photonic processors implement arbitrary linear optical unitaries:

**Record demonstrations (2023–2024):**
- Xanadu's Borealis: 216-mode GBS chip (Nature, 2022)
- PsiQuantum: Silicon photonic quantum computing platform
- QuiX Quantum: SiN photonic processor with >100 modes
- Quandela: InP integrated source + SiN processor

**Clements decomposition** for $N \times N$ unitary:
- Uses $N(N-1)/2$ MZIs arranged in a mesh pattern
- All paths have equal length → same loss per MZI

**Key open challenge:** Achieving low loss per MZI while maintaining high reconfigurability speed. Current best: ~0.1–0.5 dB loss per MZI gate.

---

## References

1. W. Bogaerts et al., "Programmable photonic circuits," *Nature* **586**, 207 (2020)
2. M. Reck et al., "Experimental realization of any discrete unitary operator," *Phys. Rev. Lett.* **73**, 58 (1994)
3. W.R. Clements et al., "Optimal design for universal multiport interferometers," *Optica* **3**, 1460 (2016)
4. D. Llewellyn et al., "Chip-to-chip quantum teleportation and multi-photon entanglement in silicon," *Nat. Phys.* **16**, 148 (2020)

---

**Prev:** [[09 - Optical Fibers and Waveguides]] | **Next:** [[11 - Silicon Photonics]]
