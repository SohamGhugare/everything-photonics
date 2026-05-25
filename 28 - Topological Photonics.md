17th May '26

Tags: [[quantum]] [[photonics]]

# 28 — Topological Photonics

> **Why this matters:** Topological photonics brings concepts from condensed matter physics (topological insulators, quantum Hall effect) to photonics. Topologically protected edge states propagate without backscattering even around sharp bends and defects — a major advantage for robust quantum optical interconnects. Topological lasers show robust single-mode lasing. Non-Hermitian topology creates entirely new physics with gain/loss. This is one of the most active frontiers in photonics (2022–2026).

**Part of:** [[00 - Index]] | **Prev:** [[27 - Quantum Dots and Nanophotonics]] | **Next:** [[29 - Photonic Quantum Networks]]

---

## 0. Foundation First

Topological photonics asks whether a **global property of a band structure** can make some optical modes robust against local imperfections.

The first mental model is boundary behavior:
- a bulk structure has bands and gaps
- two regions can have different topological character
- their boundary can carry modes that cannot disappear unless the gap or protecting condition changes

**Relatable example:** A road painted on a map can be rerouted by one pothole. A coastline exists because two large regions meet; a small bump changes its shape but not the fact that the boundary is there. Topological edge-mode intuition is closer to the second picture.

Do not start with every invariant at once. Learn the SSH chain first: alternating couplings can place a localized mode at an edge. Then use that as a bridge to higher-dimensional edge and corner states.

**Common confusion:** Topological protection is not immunity to every loss, disorder, coupling error, or fabrication defect. It protects specific mode properties under specific assumptions.

**Foundation checkpoint:** Explain why an edge mode is about the relation between bulk regions, not just a conveniently placed defect cavity.

---

## 1. Topological Concepts in Photonics

### 1.1 Why Topology?

Classical photonic systems are described by band theory (see [[12 - Photonic Crystals]]). The same mathematical tools that classify electronic band topology apply to photonic bands:

**Topological invariant:** A quantity (Chern number, winding number, $\mathbb{Z}_2$ index) that characterizes the global topology of the band structure. It cannot change under smooth deformations of the Hamiltonian (unless the bandgap closes).

**Bulk-boundary correspondence:** A non-trivial topological invariant in the bulk implies protected **edge states** at the boundary between the topological and trivial regions.

**Photonic analogy:**
| Electronic | Photonic |
|----------|---------|
| Crystal potential | Periodic dielectric structure |
| Electron wavefunction | Electromagnetic mode |
| Band structure | Photonic band diagram |
| Topological insulator | Topological photonic crystal |
| Edge states | Photonic edge modes |
| Spin (↑/↓) | Circular polarization (R/L) or valley (K/K') |

---

## 2. SSH Model — 1D Topology

**Su-Schrieffer-Heeger (SSH) model** (1979): Simplest topological model, directly realizable in photonic waveguide arrays.

### 2.1 Electronic SSH Hamiltonian

1D chain with two sublattice sites A and B per unit cell, alternating hopping amplitudes $t_1$ (intracell) and $t_2$ (intercell):

$$\hat{H}_{\rm SSH} = t_1\sum_n(\hat{a}_n^\dagger\hat{b}_n + {\rm h.c.}) + t_2\sum_n(\hat{a}_{n+1}^\dagger\hat{b}_n + {\rm h.c.})$$

**Bulk Hamiltonian** in $k$-space:
$$H(k) = \begin{pmatrix}0 & t_1 + t_2 e^{-ik} \\ t_1 + t_2 e^{ik} & 0\end{pmatrix} = \mathbf{d}(k)\cdot\boldsymbol{\sigma}$$

where $d_x = t_1 + t_2\cos k$, $d_y = t_2\sin k$.

**Band structure:** Two bands $E_\pm(k) = \pm|\mathbf{d}(k)|$ separated by a gap of size $2|t_1 - t_2|$.

### 2.2 Winding Number (Topological Invariant)

The vector $\mathbf{d}(k)$ traces a loop in the $(d_x, d_y)$ plane as $k$ runs over the Brillouin zone $[-\pi, \pi]$. The **winding number** counts how many times this loop wraps around the origin:

$$\nu = \frac{1}{2\pi}\oint \frac{d\theta(k)}{dk}dk \in \{0, 1\}$$

- **$t_1 > t_2$:** Loop does not encircle origin → $\nu = 0$ (trivial)
- **$t_1 < t_2$:** Loop encircles origin once → $\nu = 1$ (topological)

### 2.3 Edge States

**Bulk-boundary correspondence:** $\nu = 1$ → **one zero-energy edge state per boundary** in a finite chain.

Properties of edge states:
- Zero energy: $E = 0$ (mid-gap)
- Localized exponentially at boundaries: $|\psi_n| \propto (t_1/t_2)^{|n|}$
- Robust: persist for any $t_1/t_2 < 1$, only disappear when $t_1 = t_2$ (gap closes)

### 2.4 Photonic SSH Realizations

**Waveguide arrays (most common):**
- Coupled optical waveguides in silicon, silica, or femtosecond-laser-written waveguides
- $t_1, t_2$: evanescent coupling strengths (set by inter-waveguide distance)
- Edge states observed as light localized to edge waveguide
- **2024 (Yan et al., Nanophotonics):** SSH photonic crystal slab on SOI with tunable defect cavities — on-chip transmissible topological edge states, response time $<20$ fs

**Coupled resonator chain:**
- Ring resonators with alternating coupling strengths
- Topological edge modes = resonant modes at the chain ends

**Temporal SSH:** Topological phases in time-varying photonic crystals — edge states in the time dimension (*ACS Photonics*, 2024).

---

## 3. 2D Topological Photonics: Chern Insulators

### 3.1 Chern Number

For a 2D photonic crystal, the **Chern number** of band $n$:

$$C_n = \frac{1}{2\pi}\int_{\rm BZ} \Omega_n(\mathbf{k})\,d^2k$$

where $\Omega_n(\mathbf{k}) = -2\,\text{Im}\sum_{m \neq n}\frac{\langle n\mathbf{k}|\partial_{k_x}H|m\mathbf{k}\rangle\langle m\mathbf{k}|\partial_{k_y}H|n\mathbf{k}\rangle}{(E_m - E_n)^2}$ is the **Berry curvature**.

$C_n \in \mathbb{Z}$ — topological invariant.

**Bulk-boundary correspondence:** Number of chiral edge states at a boundary = $|\sum_{n \leq \rm gap}C_n|$.

### 3.2 Photonic Quantum Hall Effect

**Breaking time-reversal symmetry (TRS)** → non-zero Chern numbers.

**Wang et al. (MIT, Nature 2009):** Gyromagnetic photonic crystal (YIG + magnets) → unidirectional edge states immune to backscattering. Light propagates only one way around boundaries — cannot be backscattered (no backward mode available).

- Frequency range: microwave ($\sim 4$ GHz)
- Robust against large obstacles, sharp bends
- Demonstrated with metallic scatterers placed at boundary

**Photonic anomalous Hall effect:** Without TRS-breaking — use broken parity/inversion symmetry in Floquet (periodically driven) systems.

### 3.3 Photonic Topological Insulators (PTI)

Without magnetic fields, use **pseudo-time-reversal symmetry** from photonic degree of freedom:

**Valley photonics:** Hexagonal photonic crystal with inversion symmetry breaking (two sublattices with different dielectric constants) → two valleys K and K' in BZ with opposite Berry curvature concentrations → valley-Hall edge states.

**Spin-orbit analogue:** Use pairs of polarization modes or clockwise/counter-clockwise ring modes as pseudo-spin → $\mathbb{Z}_2$ topological photonic insulator.

---

## 4. Topological Lasers

**Key idea:** Use a topologically protected edge state as the laser mode. Edge state is:
- **Robustly single-mode** (gap prevents other modes from appearing)
- **Defect-tolerant** (topological protection preserves mode against fabrication disorder)
- **High spatial quality** (edge state has uniform intensity distribution around perimeter)

**First demonstrations:**
- St-Jean et al. (2017): Microwave topological laser in 1D SSH resonator chain
- Harari et al. (2018, *Science*): 2D topological insulator laser array — robust lasing even with partial array damage
- Pilozzi et al. (2020): Nanolaser in topological photonic crystal

**Advantage over conventional lasers:** Disorder-robust single-mode emission — critical for arrays where individual device variation is unavoidable.

---

## 5. Non-Hermitian Topological Photonics

Photonic systems inherently have gain and loss — described by **non-Hermitian Hamiltonians**. This creates entirely new topological phenomena with no Hermitian analogue.

### 5.1 Exceptional Points (EPs)

**Exceptional point:** Non-Hermitian degeneracy where both eigenvalues **and** eigenvectors coalesce. At an EP of order $n$: $n$ modes merge.

**Properties:**
- Enhanced sensing: response scales as $\epsilon^{1/n}$ for perturbation $\epsilon$ (vs. linear in Hermitian case) → $n$th-order EP → $n\times$ enhancement
- Phase transition: eigenvalue topology changes at EP

**Photonic EP demonstrations:** Coupled microring resonators with gain/loss balance (PT-symmetry), laser mode coalescence.

### 5.2 Non-Hermitian Skin Effect

In the Hatano-Nelson model (1D chain with asymmetric hopping $t_R \neq t_L$):
- **All** bulk states become localized at the boundary (not just edge states!)
- Complete breakdown of conventional bulk-boundary correspondence

**Photonic realization:** Non-reciprocal waveguide arrays (using directional amplification or Floquet driving).

**Review (2025):** Chen et al., *Advanced Photonics Research* — SSH, Hatano-Nelson, and Rice-Mele models in 1D/2D photonic platforms; skin-topological states.

### 5.3 Higher-Order Topological Photonics (HOTIs)

An $n$th-order topological insulator in $d$ dimensions has boundary states of dimension $d-n$:
- 2nd-order 2D: **corner states** (0D)
- 2nd-order 3D: **hinge states** (1D)

**Photonic corner states** demonstrated in:
- Microwave metamaterial arrays
- Silicon photonic crystal 2D SSH lattice (corner modes, 2019)

**Applications:** Ultra-localized light sources, robust on-chip cavities, topological quantum error correction.

---

## 6. Applications for Quantum Photonics

**Robust quantum interconnects:** Topological edge states route photons around corners and past defects without backscattering → reliable quantum signal routing in chip-scale quantum processors.

**Topological quantum memory:** Photonic analog of Kitaev toric code → topologically protected decoherence-free subspace for photonic qubits.

**Topological frequency conversion:** Non-linear topological waveguides for efficient and robust photon frequency conversion.

**Topological protection of entanglement:** Entangled photon pairs propagating in topological channels maintain entanglement against local perturbations — demonstrated for valley-Hall edge states.

---

## References

1. W.P. Su, J.R. Schrieffer & A.J. Heeger, "Solitons in Polyacetylene," *PRL* **42**, 1698 (1979)
2. Z. Wang et al., "Observation of unidirectional backscattering-immune topological electromagnetic states," *Nature* **461**, 772 (2009)
3. G. Harari et al., "Topological insulator laser: Theory," *Science* **359**, eaar4003 (2018)
4. M.S. Rider et al., "A perspective on topological nanophotonics," *APL Photonics* **4**, 011105 (2019)
5. Yan et al., "Transmissible topological edge states in SSH photonic crystal with defect," *Nanophotonics* (2024)
6. Chen et al., "Non-Hermitian topological lattice photonics," *Adv. Photon. Res.* (2025)

---

**Prev:** [[27 - Quantum Dots and Nanophotonics]] | **Next:** [[29 - Photonic Quantum Networks]]
