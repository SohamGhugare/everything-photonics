17th May '26

Tags: [[photonics]]

# 12 — Photonic Crystals

> **Why this matters:** Photonic crystals enable the ultimate control of light propagation — including complete photonic bandgaps that forbid light at certain frequencies. Photonic crystal cavities achieve record-small mode volumes, crucial for enhancing single-photon emission rates (Purcell effect) and achieving strong light-matter coupling. Photonic crystal fibers revolutionized nonlinear optics.

**Part of:** [[00 - Index]] | **Prev:** [[11 - Silicon Photonics]] | **Next:** [[13 - Quantization of the EM Field]]

---

## 0. Foundation First

A photonic crystal uses **periodic structure** to decide which optical waves are allowed to propagate. The core analogy is with a crystal for electrons: repeated structure creates bands, and gaps appear where propagation cannot satisfy the wave constraints.

Think of it as interference engineered into the material:
- repeated layers can reflect a wavelength strongly
- a lattice can forbid a range of guided optical modes
- a deliberate defect can trap light inside a forbidden region

**Relatable example:** A line of evenly spaced pushes can reinforce a swing only for certain rhythms. Periodic dielectric structure reinforces or rejects optical propagation depending on phase accumulated per period.

The real payoff is control of **where light can go** and **how long it stays**. Cavities, slow-light waveguides, and photonic-crystal fibers are all different uses of that control.

**Common confusion:** A photonic bandgap is not just ordinary mirror reflection with a fancy name. It comes from allowed and forbidden wave solutions of the periodic structure.

**Foundation checkpoint:** Explain why removing one hole or layer from a periodic structure can create a localized optical mode.

---

## 1. Photonic Bandgap — Analogy with Electronic Bandgaps

**Electronic crystal:** Periodic atomic potential $V(\mathbf{r})$ → Bloch waves → electronic band structure → electronic bandgap.

**Photonic crystal:** Periodic dielectric structure $\varepsilon(\mathbf{r})$ → Bloch-like EM modes → photonic band structure → **photonic bandgap (PBG)**.

The master equation governing photonic bands:
$$\hat{\Theta} \mathbf{H} = \left(\frac{\omega}{c}\right)^2 \mathbf{H}$$

where $\hat{\Theta} = \nabla \times \left(\frac{1}{\varepsilon(\mathbf{r})}\nabla\times\right)$ is a Hermitian operator.

By analogy with quantum mechanics: $\hat{\Theta}$ is like the Hamiltonian, $\mathbf{H}$ is like the wavefunction, $(\omega/c)^2$ is like the eigenvalue.

**Photonic bandgap:** A range of frequencies $[\omega_{\rm low}, \omega_{\rm high}]$ for which no propagating modes exist at any wavevector in a given direction (directional gap) or **all directions** (complete PBG).

---

## 2. 1D Photonic Crystals (Bragg Mirrors)

Alternating layers of high ($n_H$) and low ($n_L$) index:

**Bragg condition for peak reflectivity:**
$$n_H d_H = n_L d_L = \lambda_0/4$$

**Reflectance** for $N$ periods:
$$R = \left[\frac{1-(n_H/n_L)^{2N}(n_H/n_{\rm sub})}{1+(n_H/n_L)^{2N}(n_H/n_{\rm sub})}\right]^2$$

For $N = 20$ with $n_H = 3.48$ (Si), $n_L = 1.44$ (SiO₂): $R > 99.9\%$.

**Applications:**
- **Distributed Bragg reflector (DBR):** Laser mirrors, VCSEL mirrors
- **Chirped Bragg mirror:** Broadband high reflectivity
- **High-finesse cavity mirrors:** LIGO-class cavities achieve finesse $\mathcal{F} > 10^6$
- **Fiber Bragg grating:** 1D PhC inscribed in fiber — narrowband filter, strain sensor

---

## 3. 2D Photonic Crystals

Periodic modulation in 2D, homogeneous in the third dimension. Example: triangular lattice of air holes in Si slab.

**Band structure** computed via plane-wave expansion or finite-difference time-domain (FDTD).

**Key insight:** The bandgap width depends on the **dielectric contrast** $n_H/n_L$. Higher contrast → larger gap.

**2D PhC slab** (most common in quantum photonics):
- Si or GaAs slab (~220 nm thick), triangular lattice of holes
- Hole radius $r/a \approx 0.3$ (where $a$ is lattice constant)
- Complete in-plane bandgap (guided modes) for $a/\lambda \approx 0.3$–0.4
- Confinement in $z$: total internal reflection

**Propagation losses** in PhC waveguide: <1 dB/mm for slow-light modes, ~few dB/cm for fast-light.

---

## 4. Photonic Crystal Cavities

A **point defect** in a 2D PhC (e.g., a missing hole) creates a cavity mode within the bandgap. Light is trapped — it cannot escape in-plane (due to bandgap) or vertically (due to TIR).

**Mode volume** $V_{\rm mode}$:
$$V_{\rm mode} = \frac{\int \varepsilon(\mathbf{r})|\mathbf{E}(\mathbf{r})|^2 d^3r}{\max[\varepsilon(\mathbf{r})|\mathbf{E}(\mathbf{r})|^2]}$$

For a PhC L3 cavity (3 missing holes): $V_{\rm mode} \approx 0.4 (\lambda/n)^3$ — approaching the diffraction limit.

**Quality factor $Q$:** Current record: $Q \approx 10^9$ (PhC nanocavity in Si, 2017 — Painter group, Caltech).

**Purcell factor** (see [[26 - Cavity QED]]):
$$F_P = \frac{3}{4\pi^2}\left(\frac{\lambda}{n}\right)^3\frac{Q}{V_{\rm mode}}$$

For a PhC nanocavity: $F_P \sim 10^4$ — enormously enhances spontaneous emission rate.

**L3 cavity, H1 cavity, heterostructure cavity:** Different PhC defect designs trading off $Q$ vs $V$.

### 4.1 PhC Cavities for Quantum Photonics

Coupling a quantum dot (QD) to a PhC cavity:
- Purcell enhancement → photon emission rate $\times F_P$ faster
- Near-unity coupling efficiency ($\beta$-factor > 98% demonstrated)
- Route to near-deterministic single-photon sources

**CQED in PhC** (see [[26 - Cavity QED]]): If coupling $g > (\kappa, \gamma)$, strong coupling regime → photon blockade → deterministic photon-photon interactions.

---

## 5. Photonic Crystal Fibers (Review)

Already introduced in [[09 - Optical Fibers and Waveguides]]. Key points:

**Index-guiding PCF:** Air holes lower effective index. Engineerable zero-dispersion wavelength — enables FWM pair generation in visible.

**Hollow-core PCF:**
- **Bandgap-guiding:** Only specific wavelength bands guided (narrow bandwidth)
- **Inhibited-coupling:** Photonic inhibited-coupling fiber, broader bandwidth
- **Hollow-core anti-resonant reflecting fiber (ARROW):** Loss <0.1 dB/km at telecom demonstrated (2019, record: 0.22 dB/km at 1550 nm in HC-PBGF)

---

## 6. 3D Photonic Crystals

3D periodic structure → complete photonic bandgap in all directions.

**Classic structures:**
- **Opal:** Close-packed spheres (natural opal, colloidal self-assembly)
- **Inverse opal:** Air spheres in high-index matrix
- **Woodpile (layer-by-layer):** Alternating rods — complete PBG shown
- **Diamond/zinc-blende structure:** Widest complete PBG

**Complete PBG condition (heuristic):** Requires high dielectric contrast ($n_H/n_L > ~2$) and sufficiently close-packed structure.

**Fabrication challenges:** 3D PhCs are very hard to fabricate at optical wavelengths (nm scale). Methods: electron beam lithography + layer-by-layer, two-photon polymerization (3D printing at nanoscale), holographic lithography.

---

## 7. Topological Photonic Crystals

By engineering PhC geometry to realize photonic analogs of topological insulators, one can create **topologically protected edge states** — light that propagates along boundaries without backscattering.

- **2D:** Kagome lattice, honeycomb lattice with broken symmetry
- **Quantum Hall analog:** Using gyromagnetic materials (magnetic field breaks time-reversal)
- **Quantum spin Hall analog:** Two counter-propagating modes protected by a pseudo-spin degree of freedom

**Key property:** Edge states are robust against disorder — cannot be backscattered as long as the gap is open.

**Applications:** Robust quantum optical interconnects, topologically protected channels for quantum information.

See [[28 - Topological Photonics]] for full treatment.

---

## 8. Slow Light in PhC Waveguides

Near a photonic band edge, group velocity $v_g = \partial\omega/\partial k \to 0$ — light slows down dramatically.

**Slow-down factor:** $S = c/v_g$, values up to $S \sim 300$ demonstrated.

**Applications:**
- Enhanced nonlinear interactions ($\chi^{(2,3)}$ enhanced by $S^2$)
- Optical buffers and delay lines
- Enhanced light-matter interaction for sensing

**Trade-offs:** Slow light is narrow-band and has large group velocity dispersion — pulse distortion is a challenge.

---

## References

1. J.D. Joannopoulos et al., *Photonic Crystals: Molding the Flow of Light*, 2nd ed., Princeton (2008) — available free online
2. E. Yablonovitch, "Inhibited Spontaneous Emission in Solid-State Physics and Electronics," *Phys. Rev. Lett.* **58**, 2059 (1987) — Original PhC paper
3. S. John, "Strong localization of photons in certain disordered dielectric superlattices," *Phys. Rev. Lett.* **58**, 2486 (1987)
4. P. Lodahl, A.F. van Driel, et al., "Controlling the dynamics of spontaneous emission from quantum dots by photonic crystals," *Nature* **430**, 654 (2004)

---

**Prev:** [[11 - Silicon Photonics]] | **Next:** [[13 - Quantization of the EM Field]]
