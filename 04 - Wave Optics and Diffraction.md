17th May '26

Tags: [[photonics]]

# 04 — Wave Optics and Diffraction

> **Why this matters:** Wave optics reveals phenomena invisible to ray optics — diffraction, interference, and the fundamental resolution limits of optical systems. Diffraction gratings are essential spectroscopic tools. Fourier optics unifies imaging and signal processing. Understanding diffraction is key for photonic crystal design and for understanding mode structure in waveguides.

**Part of:** [[00 - Index]] | **Prev:** [[03 - Geometric Optics]] | **Next:** [[05 - Coherence and Interference]]

---

## 0. Foundation First

Wave optics begins where rays stop being enough. A wave has phase across an aperture, so different parts of the same beam can reinforce or cancel at a later point.

That one idea explains a lot:
- a narrow slit spreads light because many parts of its wavefront interfere at different angles
- a grating sends wavelengths to different angles because a periodic structure repeats the same phase condition
- a lens can be viewed as a device that arranges phase so light adds strongly at a focus

**Relatable example:** A doorway that is narrow compared with a water wave lets the wave fan out after the opening. A very wide doorway mostly preserves direction. Optical diffraction follows the same aperture-size-versus-wavelength intuition.

Fourier optics formalizes the idea that shape in one plane becomes spatial-frequency content in another. On a first pass, read that as: **fine features need large angular spread**.

**Common confusion:** Diffraction is not a defect that appears only in bad optics. It is the normal propagation of finite wavefronts and sets the baseline resolution limit.

**Foundation checkpoint:** Explain why making an aperture smaller usually makes the far-field pattern wider.

---

## 1. Huygens-Fresnel Principle

**Huygens' principle:** Every point on a wavefront acts as a source of secondary spherical wavelets. The new wavefront is the envelope of these wavelets.

**Fresnel's extension:** The amplitude at a point P is the superposition of wavelets from all points on a preceding wavefront, with amplitude and phase accounting for:
- Distance from source to wavefront point
- Distance from wavefront point to P
- Obliquity factor $K(\chi) = (1 + \cos\chi)/2$

**Huygens-Fresnel integral:**
$$U(P) = \frac{-i}{\lambda} \iint_\Sigma U(Q) \frac{e^{ikr}}{r} K(\chi) \, d\sigma$$

---

## 2. Fraunhofer Diffraction (Far Field)

When both source and observation point are far from the aperture, the phase differences are linear in the aperture coordinates:

**Condition:** $z \gg a^2/\lambda$ (where $a$ = aperture size, $z$ = propagation distance)

**Fraunhofer diffraction pattern** = **Fourier transform** of the aperture function:

$$U(x,y) \propto \iint t(\xi, \eta) e^{-ik(x\xi + y\eta)/z} \, d\xi \, d\eta = \mathcal{F}\{t\}$$

where $t(\xi,\eta)$ is the aperture transmission function.

**Single slit** (width $a$):
$$I(\theta) = I_0 \text{sinc}^2\left(\frac{\pi a \sin\theta}{\lambda}\right)$$

First minimum at $\sin\theta = \lambda/a$.

**Circular aperture** (diameter $D$):
$$I(\theta) = I_0 \left[\frac{2J_1(\pi D\sin\theta/\lambda)}{\pi D\sin\theta/\lambda}\right]^2$$

**Airy disk** — first dark ring at $\sin\theta = 1.22\lambda/D$.

**Rayleigh criterion** for angular resolution:
$$\theta_\text{min} = 1.22\frac{\lambda}{D}$$

---

## 3. Fresnel Diffraction (Near Field)

For intermediate distances, quadratic phase terms matter:

**Condition:** $z \sim a^2/\lambda$ (Fresnel number $N_F = a^2/(\lambda z) \sim 1$)

**Fresnel integral:**
$$U(x,y,z) = \frac{e^{ikz}}{i\lambda z} \iint U_0(\xi,\eta) e^{i\frac{k}{2z}[(x-\xi)^2+(y-\eta)^2]} \, d\xi\, d\eta$$

This is a **convolution** with the Fresnel kernel $h(x,y) = \frac{e^{ikz}}{i\lambda z}e^{ik(x^2+y^2)/2z}$.

**Fresnel zones:** Concentric rings where the path length increases by $\lambda/2$ between adjacent zones. Constructive/destructive interference alternates.

---

## 4. Diffraction Gratings

A diffraction grating has $N$ slits separated by period $d$:

**Grating equation:**
$$d(\sin\theta_m - \sin\theta_i) = m\lambda$$

where $m$ is the diffraction order.

**Angular dispersion:**
$$\frac{d\theta_m}{d\lambda} = \frac{m}{d\cos\theta_m}$$

**Resolving power:**
$$R = \frac{\lambda}{\Delta\lambda} = mN$$

**Types:**
- **Transmission grating:** light passes through
- **Reflection grating:** light reflects (most common in spectrometers)
- **Blazed grating:** groove shape optimized for peak efficiency in one order
- **Echelle grating:** high-order, high-resolution (used in DWDM systems)
- **Volume Bragg grating (VBG):** periodic refractive index modulation — used for laser line narrowing and wavelength stabilization in quantum photonics labs

**Fiber Bragg Gratings (FBGs):** Periodic index modulation inscribed in fiber core. Reflects light at Bragg wavelength $\lambda_B = 2n_\text{eff}\Lambda$. Used as narrowband filters, dispersion compensators, and strain/temperature sensors.

---

## 5. Fourier Optics

A **thin lens of focal length $f$** performs an optical Fourier transform:
- Place object at front focal plane → field at back focal plane is the 2D Fourier transform
- 4-f system: two lenses in sequence with shared focal point — performs spatial filtering

$$U_f(x,y) = \frac{e^{i2kf}}{i\lambda f} \iint U_0(\xi,\eta) e^{-i\frac{2\pi}{\lambda f}(x\xi + y\eta)} d\xi d\eta$$

**Spatial filtering:** Place a mask at the Fourier plane to:
- **Low-pass:** pass only low spatial frequencies (smooth the image)
- **High-pass:** pass edges
- **Phase contrast:** shift phase of zero-order

This is the mathematical foundation for holography and for analyzing the propagation of arbitrary mode shapes in optical systems.

---

## 6. Interference

When two coherent waves overlap:

$$I = I_1 + I_2 + 2\sqrt{I_1 I_2}\cos(\Delta\phi)$$

**Visibility (fringe contrast):**
$$V = \frac{I_\text{max} - I_\text{min}}{I_\text{max} + I_\text{min}} = \frac{2\sqrt{I_1 I_2}}{I_1 + I_2}$$

For equal intensities: $V = |\gamma_{12}|$ (related to degree of coherence).

### Young's Double Slit

Slit separation $d$, screen at distance $L$, fringe spacing:
$$\Delta y = \frac{\lambda L}{d}$$

This experiment remains central to quantum optics — single photons fired one at a time still produce an interference pattern (particle going through both slits in superposition).

### Mach-Zehnder Interferometer (MZI)

Two beam splitters, two paths of lengths $L_1$ and $L_2$:

$$I_\text{out} = I_0 \cos^2\left(\frac{\Delta\phi}{2}\right), \quad \Delta\phi = \frac{2\pi}{\lambda}(L_1 - L_2)$$

The **integrated MZI** is the most common building block in silicon photonics and photonic integrated circuits — see [[10 - Integrated Photonics and PICs]]. It is also the fundamental gate in [[20 - Linear Optical Quantum Computing]].

### Fabry-Pérot Etalon

Two partially reflecting mirrors (reflectivity $R$), separation $d$:

**Airy function:**
$$T = \frac{1}{1 + F\sin^2(\delta/2)}, \quad F = \frac{4R}{(1-R)^2}$$

**Free spectral range (FSR):**
$$\Delta\nu_\text{FSR} = \frac{c}{2nd}$$

**Finesse:**
$$\mathcal{F} = \frac{\pi\sqrt{R}}{1-R}$$

**Linewidth (FWHM):**
$$\delta\nu = \frac{\Delta\nu_\text{FSR}}{\mathcal{F}}$$

The Fabry-Pérot is the basis of laser cavities (see [[07 - Laser Physics]]) and of ring resonators in silicon photonics (see [[11 - Silicon Photonics]]).

---

## 7. Diffraction Limits and Superresolution

**Classical resolution limit** (Abbe): $d_\text{min} = \lambda/(2\text{NA})$ where $\text{NA} = n\sin\theta$.

**Near-field techniques** (SNOM, NSOM) can beat the diffraction limit by exploiting evanescent fields.

**Quantum superresolution:** NOON states can achieve resolution of $\lambda/(2N)$ — the Heisenberg limit — see [[24 - Quantum Sensing and Metrology]].

---

## References

1. J.W. Goodman, *Introduction to Fourier Optics*, 4th ed., W.H. Freeman (2017)
2. M. Born & E. Wolf, *Principles of Optics*, 7th ed., Cambridge (1999)
3. E. Hecht, *Optics*, 5th ed., Pearson (2017)

---

**Prev:** [[03 - Geometric Optics]] | **Next:** [[05 - Coherence and Interference]]
