17th May '26

Tags: [[photonics]]

# 07 — Laser Physics

> **Why this matters:** Lasers are the primary light sources in quantum photonics. Understanding their operation — modes, coherence, linewidth, noise — is essential for building quantum optical experiments. Narrow-linewidth CW lasers are needed for atom/ion trapping, spectroscopy, and coherent control of quantum emitters. Pulsed lasers drive SPDC sources.

**Part of:** [[00 - Index]] | **Prev:** [[06 - Absorption Emission and Einstein Coefficients]] | **Next:** [[08 - Nonlinear Optics]]

---

## 0. Foundation First

A laser is not just "bright light." It is a feedback system that makes one optical field mode win over loss and noise.

Build the picture in order:
1. a pump stores energy in a gain medium
2. population inversion makes stimulated emission beat absorption
3. a cavity feeds selected light back through the gain medium
4. output coupling leaks out a controlled beam

**Relatable example:** A microphone and speaker can howl only when loop gain beats loss at a favored frequency. A laser cavity is the optical version with gain supplied by stimulated emission and modes selected by the resonator.

The core laser questions are therefore:
- does gain exceed loss at threshold?
- which longitudinal and transverse modes fit the cavity?
- how stable are frequency, phase, and beam shape?

**Common confusion:** Coherence is not produced simply because photons are numerous. The cavity, gain dynamics, and mode selection are what make a laser field organized.

**Foundation checkpoint:** Draw a cavity with a gain medium and explain what happens below threshold, at threshold, and above threshold.

---

## 1. Laser Principles

**LASER** = Light Amplification by Stimulated Emission of Radiation.

A laser requires three elements:
1. **Gain medium:** material that provides stimulated emission
2. **Pumping mechanism:** energy source to achieve population inversion
3. **Optical cavity (resonator):** feedback mechanism for light buildup

**Basic operation:**
1. Pump creates population inversion ($N_2 > N_1$)
2. A spontaneous emission photon starts the cascade
3. Stimulated emission amplifies the photon
4. Cavity mirrors return light through the gain medium
5. Steady state: gain = loss

---

## 2. Threshold Condition

**Round-trip gain must equal round-trip loss:**

$$R_1 R_2 e^{2gL} e^{-2\alpha_i L} = 1$$

where:
- $R_1, R_2$: mirror reflectivities
- $g$: intensity gain coefficient = $\sigma(\nu)\Delta N$
- $L$: cavity length
- $\alpha_i$: internal (parasitic) loss coefficient

**Threshold gain:**
$$g_{\rm th} = \alpha_i + \frac{1}{2L}\ln\frac{1}{R_1 R_2}$$

**Threshold population inversion:**
$$\Delta N_{\rm th} = \frac{g_{\rm th}}{\sigma(\nu)}$$

---

## 3. Longitudinal Modes

A Fabry-Pérot cavity of length $L$ supports standing waves at frequencies:

$$\nu_m = \frac{mc}{2nL}, \quad m = 1, 2, 3, \ldots$$

**Free spectral range (mode spacing):**
$$\Delta\nu_{\rm FSR} = \frac{c}{2nL}$$

Example: $L = 15$ cm → $\Delta\nu_{\rm FSR} = 1$ GHz

**Single-frequency operation:** Achieved by:
- Short cavity (large FSR)
- Etalon inside cavity (additional spectral filtering)
- Distributed feedback (DFB) grating
- External cavity diode laser (ECDL)

For quantum photonics experiments: single-frequency, narrow-linewidth lasers are essential.

---

## 4. Transverse Modes (TEMₘₙ modes)

The spatial profile of the beam inside a cavity satisfies the paraxial wave equation. Solutions are **Hermite-Gaussian (HG)** or **Laguerre-Gaussian (LG)** modes:

$$\text{TEM}_{mn}: \quad I_{mn}(x,y) \propto H_m^2(x/w) H_n^2(y/w) e^{-2(x^2+y^2)/w^2}$$

- **TEM₀₀**: Gaussian beam — lowest divergence, best focusability
- Higher-order modes: larger beam, more divergence

Lasers are typically operated in TEM₀₀ for optimal beam quality. A mode-cleaning cavity (spatial filter) removes higher-order modes.

**M² beam quality factor:** $M^2 = 1$ for ideal Gaussian. Real lasers have $M^2 > 1$.

---

## 5. Laser Rate Equations

For a 4-level laser with photon density $\phi$ and upper-level population $N_2$:

$$\frac{dN_2}{dt} = R_p - \frac{N_2}{\tau_{21}} - c\sigma\phi N_2$$

$$\frac{d\phi}{dt} = c\sigma\phi N_2 - \frac{\phi}{\tau_{\rm ph}} + \beta\frac{N_2}{\tau_{21}}$$

where:
- $R_p$: pump rate (photons/s/volume)
- $\tau_{21}$: upper-level lifetime
- $\tau_{\rm ph} = 2L/(c\cdot T)$: photon cavity lifetime ($T$ = output coupling)
- $\beta$: spontaneous emission coupling factor (typically $10^{-5}$ to $10^{-3}$)

**Steady-state above threshold:**
$$\phi_{\rm ss} = \frac{\tau_{\rm ph}\sigma c}{\sigma c\tau_{\rm ph}/N_{\rm th} - 1}(R_p\tau_{21} - N_{\rm th})$$

**Slope efficiency:**
$$\eta_s = \frac{dP_{\rm out}}{dP_{\rm pump}} = \eta_q \frac{\nu_L}{\nu_p}\frac{T}{T + \alpha_i L}$$

---

## 6. Laser Linewidth

### 6.1 Schawlow-Townes Linewidth

The fundamental quantum-limited linewidth of a laser:

$$\Delta\nu_{\rm ST} = \frac{\pi h\nu_0 (\Delta\nu_c)^2}{P_{\rm out}}$$

where $\Delta\nu_c$ is the cold-cavity linewidth.

Example: 1 mW HeNe laser → $\Delta\nu_{\rm ST} \approx 10^{-3}$ Hz (the fundamental limit!)

**Practical linewidths** are much broader due to:
- Mechanical vibrations (Hz – kHz)
- Thermal fluctuations (kHz range)
- 1/f noise

**Linewidth enhancement factor** $\alpha_H$ (Henry factor) in semiconductor lasers:
$$\Delta\nu_{\rm actual} = \Delta\nu_{\rm ST}(1 + \alpha_H^2)$$

For DFB lasers: $\alpha_H \approx 3$–5, practical linewidth $\sim$ MHz.

### 6.2 Linewidth Stabilization Techniques

For quantum photonics, laser linewidths often need to be $< 10$ kHz:

- **Pound-Drever-Hall (PDH) locking:** Lock laser to a high-finesse optical cavity. Achieves sub-Hz linewidths.
- **Fabry-Pérot cavity stabilization:** Reference cavity with very low thermal expansion (ULE glass)
- **Optical phase-locked loop (OPLL):** Lock one laser to another using heterodyne beat
- **Self-injection locking:** Couple DFB diode to external high-Q resonator

---

## 7. Types of Lasers Relevant to Quantum Photonics

| Laser Type | Wavelength | Linewidth | Use in QP |
|-----------|-----------|---------|---------|
| Ti:Sapphire | 680–1100 nm (tunable) | <1 MHz | Optical qubit control, atom/ion trapping |
| Nd:YAG/YVO₄ | 1064 nm (also 532 nm doubled) | MHz–kHz | Pump for OPOs, PDC |
| Er-doped fiber (EDFA) | 1550 nm | Very narrow | Telecom-band amplification |
| DFB diode | 780, 850, 1310, 1550 nm | ~1 MHz | QKD, fiber QC |
| ECDL (Littrow/Littman) | Various | kHz–MHz | Atom cooling, spectroscopy |
| Quantum dot laser | 900–1300 nm | varies | Integrated on-chip |
| VCSEL | 850, 1310, 1550 nm | varies | Arrays, surface-emitting |
| OPO (parametric) | Widely tunable | kHz–Hz (pump-limited) | Squeezed light, heralded photon pairs |

---

## 8. Pulsed Lasers

### 8.1 Q-switching

A shutter inside the cavity prevents lasing while building up population inversion, then releases the stored energy in a short pulse.

**Pulse duration:** ~nanoseconds
**Peak power:** ~MW (for ns pulses from solid-state)

Used for: pump sources for PDC, LIDAR, micromachining.

### 8.2 Mode-Locking

$N$ cavity modes of equal spacing $\Delta\nu_{\rm FSR}$ are locked in phase:

$$E(t) = \sum_{n=-N/2}^{N/2} E_0 e^{i(n\Delta\omega)t}$$

→ Train of pulses separated by round-trip time $T_R = 1/\Delta\nu_{\rm FSR}$, pulse duration $\tau_p \approx 1/N\Delta\nu_{\rm FSR}$.

**Active mode-locking:** AOM or EOM inside cavity
**Passive mode-locking:** Saturable absorber (SESAM, Kerr lens mode-locking)

**Ultrafast lasers:** Ti:Sapphire → $\tau_p \sim$ 5–100 fs, repetition rate ~80 MHz.

Applications in quantum photonics:
- **Ultrafast SPDC:** Spectrally pure photon pair sources when combined with group-velocity matching
- **Two-photon absorption** for nonlinear measurements
- **Pump-probe** experiments on quantum emitters

### 8.3 Optical Frequency Combs

A mode-locked laser produces a **frequency comb** — precisely spaced spectral lines:
$$\nu_n = f_{\rm CEO} + n \cdot f_{\rm rep}$$

By locking $f_{\rm CEO}$ (carrier-envelope offset) and $f_{\rm rep}$, both can be measured against atomic clocks → optical frequency standards.

Applications: quantum-enhanced metrology, optical atomic clocks, hyperspectral photon-pair spectroscopy.

---

## 9. Semiconductor Lasers in Detail

The most important laser type for practical quantum photonics:

**Gain mechanism:** Stimulated emission from electron-hole recombination in a direct bandgap semiconductor (GaAs, InP, InGaAsP).

**Double heterostructure:** Carriers confined in active layer → low threshold.

**Quantum well (QW) laser:** Active region = QW (few nm). Higher gain, lower threshold.

**Quantum dot (QD) laser:** Delta-function-like density of states → ultra-low threshold, lower noise. Foundation for quantum dot single-photon sources (see [[27 - Quantum Dots and Nanophotonics]]).

**DWDM compatibility:** InP-based DFB lasers at ITU grid frequencies (194 THz, 100 GHz spacing) are the backbone of fiber QKD systems.

---

## References

1. A.E. Siegman, *Lasers*, University Science Books (1986)
2. O. Svelto, *Principles of Lasers*, 5th ed., Springer (2010)
3. B.E.A. Saleh & M.C. Teich, *Fundamentals of Photonics*, 3rd ed., Wiley (2019)
4. T.H. Maiman, "Stimulated Optical Radiation in Ruby," *Nature* **187**, 493 (1960) — First laser
5. R.N. Hall et al., "Coherent light emission from GaAs junctions," *Phys. Rev. Lett.* **9**, 366 (1962) — First semiconductor laser

---

**Prev:** [[06 - Absorption Emission and Einstein Coefficients]] | **Next:** [[08 - Nonlinear Optics]]
