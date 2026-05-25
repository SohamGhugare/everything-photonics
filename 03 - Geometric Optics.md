17th May '26

Tags: [[photonics]]

# 03 — Geometric Optics

> **Why this matters:** Ray optics provides the design intuition for telescopes, microscopes, optical isolators, and coupling optics used throughout photonic labs. The ABCD matrix method is the workhouse for designing beam paths in quantum optical setups. Understanding Gaussian beams is essential for efficiently coupling photons into fibers and waveguides.

**Part of:** [[00 - Index]] | **Prev:** [[02 - Electromagnetic Waves and Polarization]] | **Next:** [[04 - Wave Optics and Diffraction]]

---

## 0. Foundation First

Geometric optics is the **large-feature shortcut** for light. When objects, lenses, and apertures are much larger than the wavelength, it is often enough to draw rays that show where energy travels and how an image forms.

The main intuition is simple:
- light accumulates optical path length $nL$
- refraction happens because the best path changes when speed changes between media
- lenses reshape ray directions so many rays meet at an image or focus

**Relatable example:** A lifeguard running on sand and swimming in water may choose a bent path because the travel speeds differ. Fermat's principle gives the optical version of that "best travel time" idea and leads to Snell's law.

Ray optics is powerful but incomplete. It predicts the focus location of a lens; diffraction later tells you why the focus cannot shrink to a mathematical point.

**Common confusion:** A ray is not a thin physical thread inside the beam. It is a bookkeeping line for direction and imaging when wave effects are not the first concern.

**Foundation checkpoint:** Before using an ABCD matrix, explain in words what free propagation and a thin lens do to a ray's height and angle.

---

## 1. Fermat's Principle

**Fermat's Principle:** Light travels between two points along the path for which the **optical path length (OPL)** is stationary (minimum, maximum, or saddle):

$$\text{OPL} = \int_A^B n(\mathbf{r}) \, ds$$

All of geometric optics — reflection, refraction, imaging — follows from this principle.

---

## 2. Snell's Law and Refraction

At an interface between media with indices $n_1$ and $n_2$:

$$n_1 \sin\theta_1 = n_2 \sin\theta_2$$

**Reflection:** $\theta_r = \theta_i$ (angle of reflection = angle of incidence)

**Total Internal Reflection (TIR):**
When $n_1 > n_2$, TIR occurs for angles beyond the **critical angle:**
$$\theta_c = \arcsin\left(\frac{n_2}{n_1}\right)$$

TIR is the fundamental mechanism behind optical fiber guiding and integrated waveguides — see [[09 - Optical Fibers and Waveguides]].

**Fresnel equations** (reflection/transmission coefficients):

For **s-polarization** (TE, $\mathbf{E}$ perpendicular to plane of incidence):
$$r_s = \frac{n_1\cos\theta_i - n_2\cos\theta_t}{n_1\cos\theta_i + n_2\cos\theta_t}, \quad t_s = \frac{2n_1\cos\theta_i}{n_1\cos\theta_i + n_2\cos\theta_t}$$

For **p-polarization** (TM, $\mathbf{E}$ in plane of incidence):
$$r_p = \frac{n_2\cos\theta_i - n_1\cos\theta_t}{n_2\cos\theta_i + n_1\cos\theta_t}, \quad t_p = \frac{2n_1\cos\theta_i}{n_2\cos\theta_i + n_1\cos\theta_t}$$

**Brewster's angle** ($r_p = 0$, no reflection for p-pol):
$$\theta_B = \arctan(n_2/n_1)$$

---

## 3. Thin Lens and Mirror Equations

**Thin lens equation:**
$$\frac{1}{f} = \frac{1}{d_o} + \frac{1}{d_i} = (n-1)\left(\frac{1}{R_1} - \frac{1}{R_2}\right)$$

where $f$ = focal length, $d_o$ = object distance, $d_i$ = image distance, $R_{1,2}$ = radii of curvature.

**Magnification:**
$$m = -\frac{d_i}{d_o}$$

**Mirror equation:**
$$\frac{1}{f} = \frac{1}{d_o} + \frac{1}{d_i}, \quad f = \frac{R}{2}$$

---

## 4. ABCD Ray Transfer Matrices

In the **paraxial approximation** ($\sin\theta \approx \theta$, $\cos\theta \approx 1$), a ray is described by its height $y$ and angle $u$ from the optical axis. The action of any optical element is a $2\times 2$ matrix:

$$\begin{pmatrix} y_2 \\ n_2 u_2 \end{pmatrix} = M \begin{pmatrix} y_1 \\ n_1 u_1 \end{pmatrix}$$

**Common matrices:**

| Element | Matrix |
|---------|--------|
| Free propagation, distance $d$ | $\begin{pmatrix}1 & d \\ 0 & 1\end{pmatrix}$ |
| Thin lens, focal length $f$ | $\begin{pmatrix}1 & 0 \\ -1/f & 1\end{pmatrix}$ |
| Flat interface $n_1 \to n_2$ | $\begin{pmatrix}1 & 0 \\ 0 & n_1/n_2\end{pmatrix}$ |
| Curved mirror, radius $R$ | $\begin{pmatrix}1 & 0 \\ -2/R & 1\end{pmatrix}$ |
| Thick lens | product of above |

**Compound system:** $M_\text{total} = M_n \cdots M_2 M_1$ (applied right-to-left).

**Stability condition** for an optical cavity (e.g., laser resonator):
$$-1 \leq \frac{A+D}{2} \leq 1$$

---

## 5. Gaussian Beams

A **Gaussian beam** is the paraxial solution to the wave equation that best describes a laser beam. It is the spatial mode of most lasers and optical cavities.

**Intensity profile:**
$$I(r,z) = I_0 \left(\frac{w_0}{w(z)}\right)^2 \exp\left(-\frac{2r^2}{w(z)^2}\right)$$

**Beam waist (radius at which intensity drops to $1/e^2$):**
$$w(z) = w_0\sqrt{1 + \left(\frac{z}{z_R}\right)^2}$$

**Rayleigh range:**
$$z_R = \frac{\pi w_0^2 n}{\lambda}$$

**Radius of curvature of wavefronts:**
$$R(z) = z\left[1 + \left(\frac{z_R}{z}\right)^2\right]$$

**Gouy phase:**
$$\psi_G(z) = \arctan(z/z_R)$$

**Beam divergence** (far-field half-angle):
$$\theta_\infty = \frac{\lambda}{\pi w_0 n}$$

**Complex beam parameter $q$:**
$$\frac{1}{q} = \frac{1}{R(z)} - \frac{i\lambda}{\pi n w^2(z)}$$

The ABCD law for Gaussian beams:
$$q_2 = \frac{Aq_1 + B}{Cq_1 + D}$$

This is essential for designing mode-matching optics between a source and a fiber/waveguide.

### 5.1 Mode Matching

Efficient coupling of a Gaussian beam into a single-mode fiber requires **mode matching** — the incoming beam's waist size and position must match the fiber mode field diameter (MFD):

$$\eta_\text{coupling} = \frac{4}{\left(w_\text{beam}/w_\text{fiber} + w_\text{fiber}/w_\text{beam}\right)^2 + \left(\lambda z_\text{mismatch}/\pi w_\text{beam} w_\text{fiber}\right)^2}$$

For SMF-28 fiber at 1550 nm: MFD ≈ 10.4 μm, so $w_\text{fiber} \approx 5.2$ μm.

---

## 6. Optical Isolators and Circulators

**Optical isolator:** Allows light in only one direction. Essential for protecting laser sources from back-reflections.

Operation: Uses **Faraday rotation** — a magnetic field rotates polarization by angle $\theta_F = VBd$ where $V$ is the Verdet constant.

Design:
1. Input polarizer (passes $H$)
2. Faraday rotator (+45°)
3. Output polarizer (passes +45°)

Backward light: passes output polarizer → rotated +45° by Faraday → now at 90° to input polarizer → **blocked**.

**Optical circulator:** Routes light between 3 or 4 ports. Port 1→2, 2→3, 3→1. Used extensively in quantum teleportation setups to route signal and idler photons.

---

## 7. Anti-Reflection Coatings

A single-layer AR coating with thickness $d = \lambda/(4n_f)$ and index $n_f = \sqrt{n_1 n_2}$ achieves zero reflection at design wavelength. Multi-layer coatings can achieve $R < 0.1\%$ over a broad bandwidth.

**Reflectance of uncoated glass** (normal incidence, $n_\text{glass} = 1.5$):
$$R = \left(\frac{n-1}{n+1}\right)^2 \approx 4\%$$

For quantum optics, stray reflections create unwanted photons and degrade signal-to-noise.

---

## References

1. E. Hecht, *Optics*, 5th ed., Pearson (2017)
2. A.E. Siegman, *Lasers*, University Science Books (1986)
3. B.E.A. Saleh & M.C. Teich, *Fundamentals of Photonics*, 3rd ed., Wiley (2019)

---

**Prev:** [[02 - Electromagnetic Waves and Polarization]] | **Next:** [[04 - Wave Optics and Diffraction]]
