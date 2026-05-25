17th May '26

Tags: [[quantum]] [[photonics]]

# 02 — Electromagnetic Waves and Polarization

> **Why this matters:** Polarization is the fundamental degree of freedom used to encode quantum information in photons. Jones vectors and Mueller matrices are the language of every polarization-based QKD system and photonic qubit. Coherence determines how well light interferes — central to all interferometric quantum operations.

**Part of:** [[00 - Index]] | **Prev:** [[01 - Nature of Light]] | **Next:** [[03 - Geometric Optics]]

---

## 0. Foundation First

An electromagnetic wave carries an oscillating electric field and magnetic field while it propagates. For most optical intuition, track the **electric field**: its direction gives polarization, its phase tells you how it combines with other waves, and its frequency tells you the color.

For a beam traveling along $z$, the electric field can point in the transverse $x$-$y$ plane:
- a fixed direction gives linear polarization
- equal transverse components with a quarter-cycle phase offset give circular polarization
- most other combinations give elliptical polarization

**Relatable example:** Shake a rope only up and down and its displacement has one direction. Shake it with two sideways motions out of step and the tip traces a circle or ellipse. Polarization is the optical version of that transverse motion.

Polarization matters early in photonics because it is both:
- a classical property changed by wave plates, birefringence, and fibers
- a convenient photonic qubit basis such as $|H\rangle$ and $|V\rangle$

**Common confusion:** A Jones vector is not a photon state by itself. The same two-component math can describe a classical polarization amplitude or a single-photon polarization state depending on the physical context.

**Foundation checkpoint:** If a quarter-wave plate adds a relative phase between two field components, explain why it can convert linear polarization into circular polarization.

---

## 1. Plane Wave Solutions

The simplest solution to the wave equation is a **monochromatic plane wave:**

$$\mathbf{E}(\mathbf{r}, t) = \mathbf{E}_0 \cos(\mathbf{k} \cdot \mathbf{r} - \omega t + \phi)$$

In complex notation (take real part for physical fields):
$$\mathbf{E}(\mathbf{r}, t) = \text{Re}\left[\tilde{\mathbf{E}}_0 \, e^{i(\mathbf{k} \cdot \mathbf{r} - \omega t)}\right]$$

**Properties of plane waves:**
- $\mathbf{k}$ is the **wave vector**, $|\mathbf{k}| = k = \omega/c = 2\pi/\lambda$
- $\mathbf{E}$, $\mathbf{B}$, and $\mathbf{k}$ are mutually perpendicular (transverse wave)
- $\mathbf{B} = \hat{k} \times \mathbf{E}/c$
- Phase velocity: $v_\phi = \omega/k$, Group velocity: $v_g = \partial\omega/\partial k$

**In a medium with refractive index $n$:**
$$k = \frac{n\omega}{c}, \quad v_\phi = \frac{c}{n}$$

---

## 2. Polarization States

**Polarization** describes the direction of the electric field vector. For a wave propagating along $\hat{z}$:

$$\mathbf{E}(z,t) = \left(E_x \hat{x} + E_y \hat{y}\right)e^{i(kz - \omega t)}$$

where $E_x = A_x e^{i\phi_x}$ and $E_y = A_y e^{i\phi_y}$ are complex amplitudes.

### 2.1 Linear Polarization

Phase difference $\Delta\phi = \phi_y - \phi_x = 0$ or $\pi$.

The electric field oscillates along a fixed direction. The angle with the $x$-axis:
$$\theta = \arctan(A_y/A_x)$$

### 2.2 Circular Polarization

$A_x = A_y = A$ and $\Delta\phi = \pm\pi/2$.

$$\mathbf{E} = A\left(\hat{x} \pm i\hat{y}\right)e^{i(kz-\omega t)}$$

- $+\pi/2$ (or $-$ sign): **Left circular polarization (LCP)** — rotates counterclockwise viewed face-on
- $-\pi/2$ (or $+$ sign): **Right circular polarization (RCP)**

Circular polarization basis states are **the eigenstates of photon helicity** and map directly to the $|L\rangle$ and $|R\rangle$ qubit states used in quantum information.

### 2.3 Elliptical Polarization

The general case — the tip of $\mathbf{E}$ traces an ellipse. Characterized by:
- **Ellipticity angle** $\chi$: $\tan(2\chi) = \tan(2\alpha)\sin(\Delta\phi)$
- **Orientation angle** $\psi$: $\tan(2\psi) = \tan(2\alpha)\cos(\Delta\phi)$

where $\tan\alpha = A_y/A_x$.

---

## 3. Jones Vector Formalism

The **Jones vector** compactly represents the polarization state:

$$\mathbf{J} = \begin{pmatrix} E_x \\ E_y \end{pmatrix} = \begin{pmatrix} A_x e^{i\phi_x} \\ A_y e^{i\phi_y} \end{pmatrix}$$

**Common normalized Jones vectors:**

| Polarization | Jones vector |
|-------------|-------------|
| Horizontal ($H$) | $\begin{pmatrix}1\\0\end{pmatrix}$ |
| Vertical ($V$) | $\begin{pmatrix}0\\1\end{pmatrix}$ |
| Diagonal ($+45°$) | $\frac{1}{\sqrt{2}}\begin{pmatrix}1\\1\end{pmatrix}$ |
| Anti-diagonal ($-45°$) | $\frac{1}{\sqrt{2}}\begin{pmatrix}1\\-1\end{pmatrix}$ |
| Right circular ($R$) | $\frac{1}{\sqrt{2}}\begin{pmatrix}1\\-i\end{pmatrix}$ |
| Left circular ($L$) | $\frac{1}{\sqrt{2}}\begin{pmatrix}1\\i\end{pmatrix}$ |

**Photonic qubit connection:** $|H\rangle$ and $|V\rangle$ form the computational basis in polarization-encoded quantum computing. The 6 states above correspond to the 6 cardinal points of the Bloch sphere (Poincaré sphere for photons).

**Jones matrices** describe the action of optical elements:

| Element | Jones matrix |
|---------|-------------|
| Linear polarizer ($H$) | $\begin{pmatrix}1&0\\0&0\end{pmatrix}$ |
| HWP (fast axis at 0°) | $\begin{pmatrix}1&0\\0&-1\end{pmatrix}$ |
| QWP (fast axis at 0°) | $e^{-i\pi/4}\begin{pmatrix}1&0\\0&i\end{pmatrix}$ |
| Phase retarder ($\Gamma$) | $\begin{pmatrix}1&0\\0&e^{i\Gamma}\end{pmatrix}$ |
| HWP at angle $\theta$ | $\begin{pmatrix}\cos 2\theta & \sin 2\theta\\ \sin 2\theta & -\cos 2\theta\end{pmatrix}$ |

Output: $\mathbf{J}_\text{out} = M_n \cdots M_2 M_1 \mathbf{J}_\text{in}$

---

## 4. Stokes Parameters and the Poincaré Sphere

Jones vectors cannot describe partially polarized or unpolarized light. **Stokes parameters** can:

$$S_0 = \langle E_x E_x^* \rangle + \langle E_y E_y^* \rangle = I$$
$$S_1 = \langle E_x E_x^* \rangle - \langle E_y E_y^* \rangle = I_H - I_V$$
$$S_2 = 2\text{Re}\langle E_x E_y^* \rangle = I_{+45} - I_{-45}$$
$$S_3 = 2\text{Im}\langle E_x E_y^* \rangle = I_R - I_L$$

**Degree of polarization:** $\text{DOP} = \sqrt{S_1^2 + S_2^2 + S_3^2}/S_0 \in [0,1]$

**Poincaré sphere:** The normalized vector $(S_1, S_2, S_3)/S_0$ lives on or inside the unit sphere:
- Surface: fully polarized states
- Interior: partially polarized
- Center: unpolarized

This sphere is **isomorphic to the Bloch sphere** — the connection between classical polarization optics and quantum qubits is not a coincidence.

**Mueller matrices** describe the action of optical elements on Stokes vectors:
$$\mathbf{S}_\text{out} = M \mathbf{S}_\text{in}$$

---

## 5. Birefringence

**Birefringent materials** have different refractive indices for different polarization directions:
- **Ordinary ray** ($n_o$): obeys Snell's law
- **Extraordinary ray** ($n_e$): does not obey standard Snell's law

**Optical axis:** The axis along which $n_o = n_e$.

**Phase retardation** after thickness $d$:
$$\Gamma = \frac{2\pi}{\lambda}(n_e - n_o)d$$

**Key devices based on birefringence:**
- **Half-wave plate (HWP):** $\Gamma = \pi$ — rotates polarization, flips handedness
- **Quarter-wave plate (QWP):** $\Gamma = \pi/2$ — converts linear ↔ circular
- **Pockels cell:** Electrically tunable birefringence (used in fast polarization modulators in QKD)

**Birefringent crystals:** Calcite ($n_e - n_o = -0.172$), BBO ($n_e - n_o \approx -0.079$), KTP, LiNbO₃ (used for SPDC sources — see [[08 - Nonlinear Optics]])

---

## 6. Coherence

**Coherence** quantifies the ability of light to produce interference. Two types:

### 6.1 Temporal Coherence

Related to the **spectral purity** (monochromaticity) of the source.

**Mutual coherence function:**
$$\Gamma(\tau) = \langle E^*(t) E(t+\tau) \rangle$$

**Degree of temporal coherence:**
$$\gamma(\tau) = \frac{\Gamma(\tau)}{\Gamma(0)}$$

**Coherence time** $\tau_c$: the time over which $|\gamma(\tau)|$ remains close to 1.

**Coherence length:**
$$\ell_c = c\tau_c \approx \frac{\lambda^2}{\Delta\lambda}$$

Example: HeNe laser ($\lambda = 632$ nm, $\Delta\lambda \approx 0.002$ nm) → $\ell_c \approx 200$ m
Thermal source: $\ell_c \sim$ few μm

**Wiener-Khinchin theorem:** The power spectral density and coherence function are Fourier transform pairs:
$$S(\omega) = \int_{-\infty}^{\infty} \Gamma(\tau) e^{i\omega\tau} d\tau$$

### 6.2 Spatial Coherence

Related to the **angular size** of the source (van Cittert-Zernike theorem).

**Spatial coherence area** over a plane at distance $z$:
$$A_c \approx \left(\frac{\lambda z}{D}\right)^2$$

where $D$ is the source diameter.

A **laser** achieves near-perfect spatial and temporal coherence simultaneously — this is essential for interference-based quantum operations.

### 6.3 Quantum Coherence

In quantum optics, coherence has a deeper meaning — it refers to the off-diagonal elements of the density matrix. A pure photon state $|\psi\rangle = \alpha|H\rangle + \beta|V\rangle$ has quantum coherence between $|H\rangle$ and $|V\rangle$ states. Decoherence (see [[13 - Quantization of the EM Field]]) destroys this quantum coherence.

---

## 7. Dispersion

In a medium, $n$ depends on frequency: $n(\omega)$.

**Group velocity dispersion (GVD):**
$$\beta_2 = \frac{\partial^2 k}{\partial \omega^2} = \frac{d}{d\omega}\left(\frac{1}{v_g}\right)$$

**Normal dispersion:** $\beta_2 > 0$ (most glasses in visible) — red light travels faster
**Anomalous dispersion:** $\beta_2 < 0$ (silica fiber at λ > 1.3 μm) — blue light travels faster

**Dispersion-induced pulse broadening** for Gaussian pulse of initial duration $T_0$:
$$T_1 = T_0\sqrt{1 + (L/L_D)^2}, \quad L_D = T_0^2/|\beta_2|$$

where $L_D$ is the **dispersion length**.

Dispersion management is critical in [[09 - Optical Fibers and Waveguides]] and affects the spectral purity of photon pairs from SPDC sources (see [[08 - Nonlinear Optics]]).

---

## References

1. E. Hecht, *Optics*, 5th ed., Pearson (2017)
2. A. Yariv & P. Yeh, *Photonics: Optical Electronics in Modern Communications*, Oxford (2007)
3. M. Born & E. Wolf, *Principles of Optics*, 7th ed., Cambridge (1999)
4. J.M. Goodman, *Statistical Optics*, 2nd ed., Wiley (2015)

---

**Prev:** [[01 - Nature of Light]] | **Next:** [[03 - Geometric Optics]]
