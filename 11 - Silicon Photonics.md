17th May '26

Tags: [[photonics]]

# 11 — Silicon Photonics

> **Why this matters:** Silicon photonics (SiP) is the leading platform for scalable quantum photonics. CMOS-compatible fabrication means chips can be manufactured in foundries at scale — the same foundries that make computer chips. The entire quantum photonic computing stack from Xanadu, PsiQuantum, and others is built on silicon. Understanding SOI photonics is essential for quantum integrated circuits.

**Part of:** [[00 - Index]] | **Prev:** [[10 - Integrated Photonics and PICs]] | **Next:** [[12 - Photonic Crystals]]

---

## 0. Foundation First

Silicon photonics asks a practical question: can we route, interfere, modulate, and detect light using fabrication methods close to electronic chips?

Silicon is attractive because:
- its high index confines telecom light tightly
- foundry processes can repeat many small components
- waveguides, rings, modulators, detectors, and packaging can be co-designed

It also has limits:
- ordinary silicon does not provide a strong native $\chi^{(2)}$ process
- tight confinement makes sidewall roughness and loss matter
- modulation and photon generation often need platform-specific workarounds

**Relatable example:** Silicon photonics is like building a dense city for light. Tight streets allow compact routing, but every rough corner and inefficient entrance costs traffic.

**Common confusion:** "CMOS-compatible" does not mean every quantum-photonic function is already easy in silicon. It mainly means scalable manufacturing is plausible when the optical physics and packaging cooperate.

**Foundation checkpoint:** Explain why silicon and silicon nitride can both be useful even though they trade confinement, loss, and nonlinear behavior differently.

---

## 1. Silicon-on-Insulator (SOI) Platform

**Layer structure:**
- Si substrate (handle wafer, ~750 μm)
- SiO₂ buried oxide (BOX, 2 μm): $n = 1.44$
- Si device layer (220 nm standard, 340 nm available): $n_{\rm Si} = 3.48$ at 1550 nm

**High index contrast** ($\Delta n \approx 2$) → tight confinement → small bending radius (~2 μm) → very dense integration.

**Standard waveguide dimensions** (220 nm SOI):
- Single-mode wire: 450 nm × 220 nm
- Rib waveguide: 500 nm wide, 220 nm tall, 150 nm rib height
- Waveguide loss: ~2–3 dB/cm (limited by sidewall roughness)

**Transparency window:** Si is transparent for $\lambda > 1100$ nm. Primary bands: 1310 nm (O-band) and 1550 nm (C-band).

---

## 2. Silicon Optical Modulators

Silicon has no native Pockels effect ($\chi^{(2)} = 0$ due to centrosymmetry). Instead uses:

### 2.1 Free-Carrier Plasma Dispersion Effect

Refractive index change due to free carriers (Soref-Bennett model):

$$\Delta n = -8.8 \times 10^{-22}\Delta N_e - 8.5 \times 10^{-18}(\Delta N_h)^{0.8}$$
$$\Delta k = 8.5 \times 10^{-23}\Delta N_e + 6.0 \times 10^{-18}(\Delta N_h)$$

where $\Delta N_{e,h}$ is change in electron/hole density (cm⁻³).

**Modulator architectures:**
- **Carrier injection (PIN):** Inject carriers into intrinsic region. Large $\Delta n$, large $\Delta k$ (loss), slow (~10 MHz)
- **Carrier depletion (PN reverse-biased):** Deplete junction. Small $\Delta n$, low loss, fast (>50 GHz)
- **Carrier accumulation (MOS):** Thin oxide between accumulation regions. Intermediate speed.

**Best performance (2023):** PN-junction modulator in ring: 112 Gbaud, $V_\pi L_\pi \approx 1.5$ V·cm.

### 2.2 Electro-Optic Modulation via Heterogeneous Integration

- **LiNbO₃ on insulator (LNOI):** Pockels effect, >100 GHz bandwidth, very low $V_\pi$
- **BTO (barium titanate):** Ultra-large Pockels coefficient, ~100 GHz

**For QKD applications:** Need $>$ GHz modulation for phase encoding in time-bin QKD. LNOI modulators are state-of-the-art.

---

## 3. Silicon Photodetectors

**Germanium-on-Silicon (Ge-on-Si):**
- Ge absorbs up to ~1600 nm (bandgap 0.66 eV)
- Responsivity: ~0.9 A/W at 1550 nm
- Bandwidth: 50–70 GHz (transit-time limited)
- Dark current: ~100 nA (room temp)

**Ge SPAD (single-photon):**
- Requires cooling (often 77–200 K for acceptable dark count rate)
- Detection efficiency: ~10–20% at 1550 nm

**SNSPD integration on Si:**
- Niobium nitride (NbN) or WSi nanowire on SiN waveguide
- Integrated demonstrations: >90% system detection efficiency
- Requires 1–4 K operation (dilution refrigerator or closed-cycle cooler)

---

## 4. Photon Pair Generation in Silicon

FWM in Si ring resonators generates telecom-band photon pairs:

$$\omega_p + \omega_p \rightarrow \omega_s + \omega_i$$

**Phase matching via ring resonance:** Signal and idler must coincide with ring resonances at equal detuning from pump. For resonance-enhanced FWM:

$$R_{\rm pair} \propto \frac{Q^3}{V_{\rm eff}^2} P_{\rm pump}^2$$

**Key metrics for Si ring pair sources:**
- **Brightness:** ~$10^7$–$10^8$ pairs/(s·mW²) in high-Q rings
- **Coincidence-to-accidental ratio (CAR):** >1000:1 demonstrated
- **Spectral purity:** Engineerable via ring design (anomalous dispersion required)

**Major challenge:** Silicon has two-photon absorption (TPA) at pump powers used for FWM. Carriers generated by TPA cause free-carrier absorption (FCA) — reduces brightness and adds noise.

$$\alpha_{\rm TPA} = \beta_{\rm TPA} I, \quad \beta_{\rm TPA} \approx 0.7 \text{ cm/GW at 1550 nm}$$

Mitigation: P-I-N diode to sweep out free carriers.

---

## 5. Silicon Nitride for Quantum Photonics

**SiN waveguides** are preferred for low-loss quantum circuits:
- $n_{\rm SiN} \approx 2.0$ at 1550 nm
- Transparent from 400 nm to 2350 nm (broader than Si)
- No TPA at telecom wavelengths
- Very low propagation loss: 0.05–0.1 dB/cm (standard), 0.001 dB/cm (ultra-low loss)

**Ultra-low-loss SiN** (UCSB/NIST process, 2022): 0.45 dB/m (!) — enables chip-scale optical delay lines for quantum memory and signal synchronization.

**SiN ring resonators** for FWM:
- $Q > 10^7$ achievable
- Pair brightness: competitive with bulk sources
- Low noise photon environment (no TPA)

**SiN photonic processor** (QuiX): 20-mode universal interferometer, loss ~1 dB/mode, used for boson sampling experiments.

---

## 6. Foundry Ecosystem

**Open-access silicon photonic foundries:**
- **IMEC** (Belgium): 200 mm SOI, 220 nm Si + SiN stack
- **AMF** (Applied MicroElectronics, Singapore): 220 nm SOI, 193 nm DUV lithography
- **GlobalFoundries (GF45CLO):** 45 nm RFSOI with photonics — fully CMOS-compatible
- **Tower Semiconductor:** 300 mm wafer processing
- **CEA-LETI:** Advanced packaging + Si photonics

**Multi-project wafer (MPW) runs:** Academic access to silicon photonic foundries through programs like ePIXfab (Europe), AIM Photonics (US). Cost per chip: ~$100–1000 for academic MPW vs millions for full wafer runs.

**Design rules:** Minimum feature sizes typically 100–200 nm with DUV lithography.

---

## 7. Advanced Quantum Silicon Photonics Demonstrations

| Year | Group | Achievement |
|------|-------|------------|
| 2012 | Bristol | 4-photon entanglement on Si chip |
| 2018 | Bristol/NPL | Chip-to-chip quantum teleportation |
| 2020 | Bristol | Quantum advantage demonstration (GBS precursor) |
| 2021 | UPenn/MIT | Large-scale Si photonic processor for QC |
| 2022 | Xanadu | Borealis: 216-mode GBS, programmable |
| 2023 | PsiQuantum | Full silicon photonic qubit demonstrations |

---

## References

1. D.A.B. Miller, "Device requirements for optical interconnects to silicon chips," *Proc. IEEE* **97**, 1166 (2009)
2. G.T. Reed et al., "Silicon optical modulators," *Nat. Photon.* **4**, 518 (2010)
3. J.W. Silverstone et al., "On-chip quantum interference between silicon photon-pair sources," *Nat. Photon.* **8**, 104 (2014)
4. J. Arrazola et al., "Quantum circuits with many photons on a programmable nanophotonic chip," *Nature* **591**, 54 (2021)

---

**Prev:** [[10 - Integrated Photonics and PICs]] | **Next:** [[12 - Photonic Crystals]]
