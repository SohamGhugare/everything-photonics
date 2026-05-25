17th May '26

Tags: [[quantum]] [[photonics]]

# 01 — Nature of Light

> **Why this matters:** Everything in photonics begins here. Understanding what light *is* — simultaneously wave and particle — is the conceptual foundation for classical optics, laser physics, and quantum optics. The transition from Maxwell's wave picture to the photon picture is the bridge to all quantum photonics.

**Part of:** [[00 - Index]] | **Next:** [[02 - Electromagnetic Waves and Polarization]]

---

## 0. Foundation First

Light is best learned through **questions we ask of it**. If we ask how a beam bends, focuses, diffracts, or interferes, the wave picture is powerful. If we ask how energy is exchanged with matter or what a detector records, the photon picture becomes unavoidable.

The pictures are not enemies:
- a classical electromagnetic wave describes field amplitude, phase, polarization, and energy flow
- a photon is one quantum of excitation of the electromagnetic field
- the experiment decides which description is the useful first language

**Relatable example:** A dim double-slit experiment gives detector clicks one by one, but after many clicks an interference pattern appears. The clicks reveal discrete detection events; the pattern reveals probability amplitudes with wave-like phase.

Keep three scales separate:
1. Wavelength and frequency tell you the color or spectral band.
2. Intensity tells you energy flow in a classical beam.
3. Photon energy $E=h\nu$ tells you the energy transferred per quantum.

**Common confusion:** "Wave-particle duality" does not mean light switches costume mid-flight. It means neither a tiny classical ball nor a purely classical ripple is the full quantum object.

**Foundation checkpoint:** Before moving on, be able to explain why radio light and visible light are the same kind of field but have very different photon energies.

---

## 1. Historical Development

Light has been debated for centuries:

- **Newton (1704):** Corpuscular theory — light is made of particles ("corpuscles"). Explains reflection and refraction but struggled with interference.
- **Huygens (1678):** Wave theory — light is a wave in an ether medium. Explains diffraction and interference.
- **Young (1801):** Double-slit experiment definitively demonstrated wave interference — light *must* be a wave.
- **Maxwell (1865):** Unified electricity and magnetism. Showed electromagnetic waves propagate at speed $c = 1/\sqrt{\mu_0 \varepsilon_0}$. Light **is** electromagnetic radiation.
- **Planck (1900):** Black-body radiation could only be explained if energy is emitted in discrete quanta: $E = h\nu$.
- **Einstein (1905):** Photoelectric effect showed light comes in discrete packets (photons) with energy $E = h\nu$. Wave-particle duality is real.
- **Compton (1923):** Photon scattering from electrons confirmed photon momentum $p = h/\lambda$.
- **Dirac (1927):** Quantum electrodynamics (QED) — fully quantized theory of light. The photon is the fundamental quantum of the electromagnetic field.

---

## 2. Maxwell's Equations

Maxwell's four equations govern all classical electromagnetic phenomena:

**In vacuum (SI units):**

$$\nabla \cdot \mathbf{E} = \frac{\rho}{\varepsilon_0} \quad \text{(Gauss's Law)}$$

$$\nabla \cdot \mathbf{B} = 0 \quad \text{(No magnetic monopoles)}$$

$$\nabla \times \mathbf{E} = -\frac{\partial \mathbf{B}}{\partial t} \quad \text{(Faraday's Law)}$$

$$\nabla \times \mathbf{B} = \mu_0 \mathbf{J} + \mu_0 \varepsilon_0 \frac{\partial \mathbf{E}}{\partial t} \quad \text{(Ampere-Maxwell Law)}$$

**Key insight:** The displacement current term $\mu_0 \varepsilon_0 \partial\mathbf{E}/\partial t$ allows wave solutions that propagate without charges.

**In source-free regions** ($\rho = 0$, $\mathbf{J} = 0$), taking the curl of Faraday's law gives the **wave equation:**

$$\nabla^2 \mathbf{E} = \mu_0 \varepsilon_0 \frac{\partial^2 \mathbf{E}}{\partial t^2} = \frac{1}{c^2}\frac{\partial^2 \mathbf{E}}{\partial t^2}$$

The **speed of light** in vacuum:

$$c = \frac{1}{\sqrt{\mu_0 \varepsilon_0}} \approx 2.998 \times 10^8 \text{ m/s}$$

In a medium with refractive index $n$:
$$v = \frac{c}{n}, \quad n = \sqrt{\varepsilon_r \mu_r} \approx \sqrt{\varepsilon_r} \text{ (for non-magnetic media)}$$

---

## 3. The Photon

The photon is the fundamental quantum of the electromagnetic field. Key properties:

| Property | Value / Formula |
|----------|----------------|
| Rest mass | 0 |
| Spin | 1 (boson) |
| Energy | $E = h\nu = \hbar\omega$ |
| Momentum | $p = h/\lambda = \hbar k$ |
| Speed in vacuum | $c$ always |
| Helicity | ±1 (left/right circular polarization) |

where:
- $h = 6.626 \times 10^{-34}$ J·s (Planck's constant)
- $\hbar = h/2\pi = 1.055 \times 10^{-34}$ J·s
- $\nu$ = frequency, $\omega = 2\pi\nu$ = angular frequency
- $\lambda$ = wavelength, $k = 2\pi/\lambda$ = wave number

**Dispersion relation in vacuum:**
$$E = pc, \quad \omega = ck$$

---

## 4. Wave-Particle Duality

Light exhibits both wave and particle behavior — which manifests depends on the experimental context:

**Wave behavior:** Demonstrated by:
- Young's double-slit interference
- Diffraction around obstacles
- Polarization phenomena
- Huygens-Fresnel principle

**Particle behavior:** Demonstrated by:
- Photoelectric effect (Einstein 1905)
- Compton scattering (1923)
- Single-photon detection events
- Anti-bunching statistics from single-photon sources

**The deep picture:** Quantum field theory resolves this — the photon is an excitation (quanta) of the quantum electromagnetic field. The field has wave properties; the excitations have particle properties. There is no contradiction.

**de Broglie wavelength** (extends to matter):
$$\lambda = \frac{h}{p}$$

For photons: $\lambda = h/(\hbar\omega/c) = 2\pi c/\omega = c/\nu$ ✓

---

## 5. The Electromagnetic Spectrum

| Region | Wavelength | Frequency | Photon Energy |
|--------|-----------|-----------|---------------|
| Radio | > 1 mm | < 300 GHz | < 1.2 meV |
| Microwave | 1 mm – 1 m | 300 MHz – 300 GHz | 1.2 μeV – 1.2 meV |
| Infrared (IR) | 700 nm – 1 mm | 300 GHz – 430 THz | 1.2 meV – 1.8 eV |
| **Telecom C-band** | **1530–1565 nm** | **~193 THz** | **~0.79 eV** |
| Visible | 380–700 nm | 430–790 THz | 1.8–3.3 eV |
| UV | 10–380 nm | 790 THz – 30 PHz | 3.3–124 eV |
| X-ray | 0.01–10 nm | 30 PHz – 30 EHz | 124 eV – 124 keV |
| Gamma | < 0.01 nm | > 30 EHz | > 124 keV |

**Telecom wavelengths** (critical for quantum networks):
- **O-band:** 1260–1360 nm
- **C-band:** 1530–1565 nm (lowest fiber attenuation ~0.2 dB/km)
- **L-band:** 1565–1625 nm

---

## 6. Intensity and Energy Density

**Poynting vector** (energy flux, W/m²):
$$\mathbf{S} = \frac{1}{\mu_0}\mathbf{E} \times \mathbf{B}$$

For a plane wave in vacuum, time-averaged intensity:
$$I = \langle S \rangle = \frac{1}{2}c\varepsilon_0 E_0^2 = \frac{c\varepsilon_0 E_0^2}{2}$$

**Energy density** (J/m³):
$$u = \frac{\varepsilon_0 E^2}{2} + \frac{B^2}{2\mu_0}$$

For a plane wave: electric and magnetic contributions are equal.

**Photon flux** (photons/s/m²):
$$\Phi = \frac{I}{E_{\rm photon}} = \frac{I}{h\nu}$$

---

## 7. Quantum Vacuum and Zero-Point Energy

Even in the absence of photons, the electromagnetic field has **vacuum fluctuations**. For each mode of frequency $\omega$:

$$E_{\rm vacuum} = \frac{\hbar\omega}{2}$$

This zero-point energy has measurable consequences:
- **Casimir effect:** Attractive force between uncharged conducting plates
- **Spontaneous emission:** Atoms decay even without external driving
- **Lamb shift:** Tiny energy shift in hydrogen energy levels
- **Quantum noise floor:** Fundamental limit on measurement precision

This is the starting point for [[13 - Quantization of the EM Field]].

---

## 8. Key Constants Reference

| Symbol | Quantity | Value |
|--------|---------|-------|
| $c$ | Speed of light | $2.998 \times 10^8$ m/s |
| $h$ | Planck constant | $6.626 \times 10^{-34}$ J·s |
| $\hbar$ | Reduced Planck | $1.055 \times 10^{-34}$ J·s |
| $\varepsilon_0$ | Vacuum permittivity | $8.854 \times 10^{-12}$ F/m |
| $\mu_0$ | Vacuum permeability | $4\pi \times 10^{-7}$ H/m |
| $e$ | Electron charge | $1.602 \times 10^{-19}$ C |

---

## References

1. J.D. Jackson, *Classical Electrodynamics*, 3rd ed., Wiley (1999)
2. R.W. Boyd, *Nonlinear Optics*, 4th ed., Academic Press (2020)
3. M.O. Scully & M.S. Zubairy, *Quantum Optics*, Cambridge (1997)
4. A. Einstein, "Über einen die Erzeugung und Verwandlung des Lichtes betreffenden heuristischen Gesichtspunkt," *Ann. Phys.* **17**, 132 (1905)
5. P.A.M. Dirac, "The Quantum Theory of the Emission and Absorption of Radiation," *Proc. R. Soc. A* **114**, 243 (1927)

---

**Next:** [[02 - Electromagnetic Waves and Polarization]]
