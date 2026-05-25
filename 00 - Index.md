17th May '26

Tags: [[quantum]] [[photonics]]

# Photonics — Complete Study Guide

> A modular, linked book covering classical photonics through quantum photonics. Each note is self-contained but cross-linked. Start with Part I and progress linearly, or jump to any topic using the map below.

---

## Why This Book Exists

Photonics is the science and technology of light. Quantum photonics extends this into the quantum regime, where individual photons carry quantum information. This is one of the most active frontiers in physics and engineering — enabling quantum computers, quantum networks, ultra-secure communication, and precision sensing beyond classical limits.

This guide takes you from Maxwell's equations all the way to photonic quantum networks, structured so each concept builds naturally on the last.

---

## How To Read These Notes

Each topic note now starts with **Foundation First** before the technical reference sections.

For a first pass:
1. Read the foundation section and its checkpoint.
2. Follow the physical example until the topic feels visual.
3. Keep only the minimum formulas needed to express that picture.
4. Return to the detailed sections when you need derivations, metrics, or device specifics.

This matters in photonics because the same object can be described as a ray, wave, mode, photon-count distribution, or quantum state depending on the question being asked.

---

## Book Structure

### Part I — Classical Photonics Foundations
| Note | Topic |
|------|-------|
| [[01 - Nature of Light]] | Wave-particle duality, photon properties, Maxwell's equations |
| [[02 - Electromagnetic Waves and Polarization]] | EM wave propagation, polarization states, Jones/Stokes formalism |
| [[03 - Geometric Optics]] | Ray optics, Snell's law, lenses, mirrors, ABCD matrices |
| [[04 - Wave Optics and Diffraction]] | Huygens principle, Fraunhofer/Fresnel diffraction, gratings |
| [[05 - Coherence and Interference]] | Temporal/spatial coherence, Michelson, Fabry-Pérot |

### Part II — Light-Matter Interaction
| Note | Topic |
|------|-------|
| [[06 - Absorption Emission and Einstein Coefficients]] | A/B coefficients, rate equations, population dynamics |
| [[07 - Laser Physics]] | Population inversion, gain, laser modes, types of lasers |
| [[08 - Nonlinear Optics]] | SHG, PDC, Kerr effect, OPA, four-wave mixing |
| [[09 - Optical Fibers and Waveguides]] | Total internal reflection, fiber modes, dispersion, attenuation |

### Part III — Integrated and Nano Photonics
| Note | Topic |
|------|-------|
| [[10 - Integrated Photonics and PICs]] | On-chip waveguides, MZIs, ring resonators, couplers |
| [[11 - Silicon Photonics]] | CMOS-compatible photonics, modulators, detectors, SOI platform |
| [[12 - Photonic Crystals]] | Photonic bandgap, 1D/2D/3D crystals, defect modes, PCFs |

### Part IV — Quantum Optics
| Note | Topic |
|------|-------|
| [[13 - Quantization of the EM Field]] | Fock states, creation/annihilation operators, vacuum fluctuations |
| [[13a - Ladder Operators Fock States and Coherent States]] | Intuitive ladder-operator foundations, photon counting, Fock and coherent states |
| [[14 - Coherent and Squeezed States]] | Glauber states, squeezing, Wigner function, phase space |
| [[15 - Photon Statistics and Correlations]] | Mandel Q, HBT experiment, g⁽²⁾(τ), sub-Poissonian light |
| [[16 - Entanglement and Bell States]] | EPR, Bell inequalities, CHSH, photonic entanglement generation |
| [[17 - Hong-Ou-Mandel Effect]] | Two-photon interference, beam splitter unitary, HOM dip |

### Part V — Quantum Information with Photons
| Note | Topic |
|------|-------|
| [[18 - Single Photon Sources]] | QDs, NV centers, SPDC, cavity QED sources, purity/efficiency |
| [[19 - Quantum Key Distribution]] | BB84, E91, MDI-QKD, TF-QKD, security proofs |
| [[20 - Linear Optical Quantum Computing]] | KLM protocol, cluster states, photonic qubits, encodings |
| [[21 - Boson Sampling]] | Aaronson-Arkhipov, GBS, recent experiments |
| [[22 - Photonic Quantum Memory]] | EIT, AFC, DLCZ, spin-wave storage |
| [[23 - Quantum Repeaters]] | 1st/2nd/3rd generation, DLCZ, error-corrected repeaters |
| [[24 - Quantum Sensing and Metrology]] | NOON states, Heisenberg limit, quantum-enhanced interferometry |
| [[25 - Continuous Variable Quantum Information]] | CV-QKD, squeezed light CV-QC, homodyne detection |

### Part VI — Advanced Topics
| Note | Topic |
|------|-------|
| [[26 - Cavity QED]] | Jaynes-Cummings, strong coupling, Purcell effect |
| [[27 - Quantum Dots and Nanophotonics]] | QD physics, Purcell enhancement, nanophotonic integration |
| [[28 - Topological Photonics]] | SSH model, photonic edge states, topological protection |
| [[29 - Photonic Quantum Networks]] | Quantum internet, node architecture, entanglement distribution |

---

## Recommended Reading Order

**Complete beginner to photonics:**
01 → 02 → 03 → 04 → 05 → 06 → 07 → 08 → 09 → 10

**Quantum optics track (assumes classical optics):**
13 → 13a → 14 → 15 → 16 → 17 → 18 → 26

**Quantum computing/information track:**
16 → 17 → 18 → 20 → 21 → 22 → 23 → 29

**Quantum communication track:**
16 → 18 → 19 → 22 → 23 → 29

**Sensing track:**
13 → 13a → 14 → 15 → 24 → 25

---

## Key Tags in This Vault
- [[photonics]] — all notes in this book
- [[quantum]] — quantum optics and quantum information notes (Parts IV–VI)

---

## Essential Prerequisites
- Linear algebra (Hilbert spaces, bra-ket notation)
- Classical electromagnetism (Maxwell's equations)
- Introductory quantum mechanics (wavefunctions, operators)
- Complex analysis basics

---

*Foundation-first revision: 22nd May '26. Detailed sections remain as technical reference after the intuition pass.*
