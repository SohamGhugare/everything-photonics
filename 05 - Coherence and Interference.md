17th May '26

Tags: [[quantum]] [[photonics]]

# 05 — Coherence and Interference

> **Why this matters:** Coherence is the prerequisite for quantum interference, which underlies all quantum photonic operations. Indistinguishable photons must be perfectly coherent to produce high-visibility HOM interference. Understanding coherence time and length directly determines the performance of quantum memories, QKD systems, and entanglement-based protocols.

**Part of:** [[00 - Index]] | **Prev:** [[04 - Wave Optics and Diffraction]] | **Next:** [[06 - Absorption Emission and Einstein Coefficients]]

---

## 0. Foundation First

Interference needs more than two beams overlapping. The beams must carry a phase relationship that remains meaningful during the measurement. **Coherence** tells you how reliable that phase relationship is.

Use two complementary pictures:
- temporal coherence asks how long a field remembers its phase
- spatial coherence asks how well separated points across a wavefront share phase

**Relatable example:** Two musicians can play the same note but drift in timing. For a short moment they sound aligned; later the beat pattern washes out. Two optical paths behave similarly when the source phase changes before the delayed copy returns.

In a lab this becomes concrete:
- path difference smaller than coherence length gives visible fringes
- a single spatial mode makes interference cleaner
- indistinguishable photons extend the coherence question into quantum interference

**Common confusion:** Coherence is not simply "brightness" or "laser-ness." A bright source can be incoherent, and a weak source can still carry a stable phase relation over the relevant delay.

**Foundation checkpoint:** Given a broad-spectrum LED and a narrow laser, predict which survives a larger interferometer path mismatch and explain why.

---

## 1. Classical Coherence Theory

### 1.1 Mutual Coherence Function

For two fields $E_1(t)$ and $E_2(t)$, the **mutual coherence function:**
$$\Gamma_{12}(\tau) = \langle E_1^*(t) E_2(t+\tau) \rangle$$

**Self-coherence** (same point, same beam):
$$\Gamma(\tau) = \Gamma_{11}(\tau) = \langle E^*(t)E(t+\tau)\rangle$$

**Normalized degree of coherence:**
$$\gamma(\tau) = \frac{\Gamma(\tau)}{\Gamma(0)} = \frac{\langle E^*(t)E(t+\tau)\rangle}{\langle|E(t)|^2\rangle}$$

$|\gamma(\tau)| = 1$: fully coherent
$|\gamma(\tau)| = 0$: completely incoherent
$0 < |\gamma(\tau)| < 1$: partially coherent

### 1.2 Wiener-Khinchin Theorem

The power spectral density (PSD) and autocorrelation are a Fourier pair:
$$S(\omega) = \int_{-\infty}^{\infty} \Gamma(\tau) e^{i\omega\tau} d\tau$$

**Coherence time** from spectral width:
$$\tau_c = \int_{-\infty}^{\infty} |\gamma(\tau)|^2 d\tau \approx \frac{1}{\Delta\nu}$$

**Coherence length:**
$$\ell_c = c\tau_c = \frac{c}{\Delta\nu} \approx \frac{\lambda^2}{\Delta\lambda}$$

### 1.3 Examples of Coherence Lengths

| Source | Linewidth $\Delta\lambda$ | $\ell_c$ |
|--------|--------------------------|---------|
| White light | ~300 nm | ~1 μm |
| LED | ~20 nm | ~30 μm |
| Multimode laser | ~1 nm | ~0.5 mm |
| Single-mode laser | ~1 MHz (0.004 pm) | ~300 m |
| Stabilized laser | ~1 Hz | ~300,000 km |

For quantum memory applications: coherence time of the photon must match (or exceed) the storage time — typically microseconds to milliseconds, requiring linewidths of kHz or below.

---

## 2. Spatial Coherence

### 2.1 Van Cittert-Zernike Theorem

The **spatial coherence** of a field from an extended incoherent source of radius $R$ at distance $z$ is:
$$|\gamma_{12}| = \left|\frac{2J_1(\pi R|\mathbf{r}_1-\mathbf{r}_2|/\lambda z)}{\pi R|\mathbf{r}_1-\mathbf{r}_2|/\lambda z}\right|$$

**Coherence radius** (transverse):
$$r_c \approx \frac{\lambda z}{2R}$$

**Key insight:** The farther you are from a source, the more spatially coherent the field is. The Sun, despite being enormous, has measurable spatial coherence at Earth's surface because of the large distance.

A **single-mode fiber** acts as a perfect spatial mode filter — any light exiting it is in a Gaussian beam of well-defined spatial coherence, regardless of the input. This is why quantum optical experiments couple everything into SMF.

### 2.2 Laser Spatial Coherence

Lasers operating in a single transverse mode (TEM₀₀) have full spatial coherence across the beam cross-section. This allows:
- Tight focusing to diffraction limit
- Efficient coupling into single-mode fiber
- High-visibility interference with large separations

---

## 3. Hanbury Brown-Twiss Experiment (Classical)

**HBT setup (1956):** Split a beam with a 50:50 beamsplitter, detect coincidences between two detectors with variable delay $\tau$.

The **intensity correlation function:**
$$g^{(2)}(\tau) = \frac{\langle I(t)I(t+\tau)\rangle}{\langle I(t)\rangle^2}$$

**For thermal (chaotic) light:**
$$g^{(2)}(0) = 2 \quad \text{(photon bunching)}$$
$$g^{(2)}(\tau) = 1 + e^{-2|\tau|/\tau_c}$$

**For coherent (laser) light:**
$$g^{(2)}(\tau) = 1 \quad \text{(Poissonian, no correlations)}$$

**For single-photon source:**
$$g^{(2)}(0) = 0 \quad \text{(perfect antibunching — can't have 2 photons simultaneously)}$$

This is the key diagnostic for single-photon sources — see [[15 - Photon Statistics and Correlations]] and [[18 - Single Photon Sources]].

---

## 4. Optical Interferometers

### 4.1 Michelson Interferometer

Path difference $\Delta = 2\Delta L$ between arms:

$$I_\text{out} = \frac{I_0}{2}\left[1 + \gamma\!\left(\frac{2\Delta L}{c}\right)\cos\!\left(\frac{2\pi \cdot 2\Delta L}{\lambda}\right)\right]$$

The **visibility** $V = |\gamma(2\Delta L/c)|$ measures the coherence at that delay.

**LIGO** uses a 4 km Michelson interferometer to detect gravitational waves — the quantum noise limit (shot noise) constrains sensitivity, motivating the use of squeezed light (see [[24 - Quantum Sensing and Metrology]]).

### 4.2 Mach-Zehnder Interferometer

$$I_\text{out} = I_0 \cos^2\left(\frac{\Delta\phi}{2}\right)$$

**Key advantage:** beam paths are separated — each arm can be independently manipulated. Used in:
- Quantum eraser experiments
- Fiber MZIs for QKD phase-encoding
- Integrated photonic gates (see [[10 - Integrated Photonics and PICs]])

### 4.3 Sagnac Interferometer

Counter-propagating beams in a closed loop of area $A$. A rotation at angular velocity $\Omega$ gives a phase shift:

$$\Delta\phi = \frac{8\pi A\Omega}{\lambda c}$$

**Applications:**
- Fiber optic gyroscopes (FOG)
- Ring laser gyroscopes
- Polarization-entangled photon pair generation (inherently phase-stable — used in many quantum optics labs)

### 4.4 Fabry-Pérot Cavity

Already covered in [[04 - Wave Optics and Diffraction]]. Key for laser physics ([[07 - Laser Physics]]) and cavity QED ([[26 - Cavity QED]]).

---

## 5. Quantum Coherence vs Classical Coherence

Classical coherence is about phase correlations in a classical wave.

**Quantum coherence** is about superposition in a quantum state. For a two-photon state:
$$|\psi\rangle = \frac{1}{\sqrt{2}}(|H\rangle + |V\rangle)$$

The off-diagonal terms of the density matrix represent quantum coherence:
$$\rho = \begin{pmatrix} 1/2 & 1/2 \\ 1/2 & 1/2 \end{pmatrix}$$

Decoherence (interaction with environment) drives $\rho \to \begin{pmatrix}1/2 & 0 \\ 0 & 1/2\end{pmatrix}$ — a mixed state with no quantum coherence.

**Indistinguishability** is the quantum generalization of coherence for photons. Two photons are **indistinguishable** if they are identical in all degrees of freedom: frequency, bandwidth, spatial mode, polarization, and timing. This is quantified by the **Hong-Ou-Mandel dip** — see [[17 - Hong-Ou-Mandel Effect]].

**Indistinguishability and coherence time:** A photon emitted from a two-level system has a dephasing-limited linewidth. The coherence time is:
$$\frac{1}{\tau_c} = \frac{1}{2T_1} + \frac{1}{T_2^*}$$

where $T_1$ is the radiative lifetime and $T_2^*$ is the pure dephasing time. For transform-limited photons: $T_2 = 2T_1$ (pure dephasing is zero).

---

## 6. Optical Coherence Tomography (OCT)

A major application of low-coherence interferometry. Uses broadband light source ($\ell_c \sim$ few μm) in a Michelson configuration. The interference signal as a function of path difference maps out the depth profile of a sample (biological tissue, optical components).

**Axial resolution:**
$$\delta z = \frac{2\ln 2}{\pi}\frac{\lambda^2}{\Delta\lambda}$$

**Quantum OCT:** Using entangled photon pairs can achieve 2× better axial resolution with the same bandwidth, and is immune to even-order dispersion.

---

## References

1. L. Mandel & E. Wolf, *Optical Coherence and Quantum Optics*, Cambridge (1995)
2. M. Born & E. Wolf, *Principles of Optics*, 7th ed., Cambridge (1999)
3. R.H. Brown & R.Q. Twiss, "Correlation between photons in two coherent beams of light," *Nature* **177**, 27 (1956)
4. A.F. Abouraddy et al., "Quantum-Optical Coherence Tomography with Dispersion Cancellation," *Phys. Rev. Lett.* **89**, 213601 (2002)

---

**Prev:** [[04 - Wave Optics and Diffraction]] | **Next:** [[06 - Absorption Emission and Einstein Coefficients]]
