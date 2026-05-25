17th May '26

Tags: [[quantum]] [[photonics]]

# 15 — Photon Statistics and Correlations

> **Why this matters:** Photon statistics are the fingerprint of a quantum state. The $g^{(2)}$ function is the primary experimental diagnostic for single-photon sources, entanglement, and non-classicality. Understanding bunching, Poissonian statistics, and antibunching is essential for characterizing every quantum optical source and distinguishing truly quantum behavior from classical noise.

**Part of:** [[00 - Index]] | **Prev:** [[14 - Coherent and Squeezed States]] | **Next:** [[16 - Entanglement and Bell States]]

---

## 0. Foundation First

Photon statistics ask a different question from average brightness. Two sources can deliver the same mean count rate while their photons arrive with very different patterns.

Keep three patterns in mind:
- a Fock state has a sharp photon number
- a coherent field gives Poisson-like counting noise
- thermal light tends to bunch into brighter and dimmer fluctuations

**Relatable example:** Three checkout counters can average ten customers per minute. One could release exactly ten on schedule, one could release independent random arrivals, and one could release bursts. Mean rate alone misses the pattern.

The correlation $g^{(2)}(0)$ asks whether two detections like to occur together:
- below 1 means antibunching
- at 1 means no excess two-click correlation
- above 1 means bunching

That is why an HBT setup is so useful: it converts "what kind of light is this?" into a coincidence-counting experiment.

**Common confusion:** A low mean photon number is not proof of a single-photon source. A weak coherent pulse still sometimes contains zero photons and sometimes more than one.

**Foundation checkpoint:** Explain why $g^{(2)}(0)=0$ is natural for an ideal single photon but impossible for a classical intensity fluctuation model.

---

## 1. Photon Number Distributions

Different quantum states of light have characteristically different photon number distributions $P(n) = \langle n|\hat{\rho}|n\rangle$:

### 1.1 Poissonian (Coherent State)
$$P(n) = \frac{e^{-\bar{n}}\bar{n}^n}{n!}, \quad \bar{n} = |\alpha|^2$$

- $\text{Var}(n) = \bar{n}$ — variance equals mean
- Models a laser far above threshold
- Shot noise limited

### 1.2 Bose-Einstein (Thermal / Chaotic)
$$P(n) = \frac{\bar{n}^n}{(1+\bar{n})^{n+1}}$$

- $\text{Var}(n) = \bar{n}(1+\bar{n})$ — super-Poissonian
- Photon **bunching** — photons arrive in clusters
- Models blackbody radiation, LED, ASE from amplifiers

### 1.3 Sub-Poissonian (Non-classical)
$$\text{Var}(n) < \bar{n}$$

- Cannot be explained by any classical wave model
- Perfect Fock state $|n\rangle$: $\text{Var}(n) = 0$
- Single-photon state $|1\rangle$: $P(1) = 1$, $P(n \neq 1) = 0$

---

## 2. Mandel Q Parameter

Compact measure of deviation from Poissonian statistics:

$$Q = \frac{\text{Var}(n) - \langle n\rangle}{\langle n\rangle} = \langle n\rangle\left[g^{(2)}(0) - 1\right]$$

| $Q$ value | Statistics | Example |
|---------|----------|-------|
| $Q = 0$ | Poissonian | Coherent state (laser) |
| $Q > 0$ | Super-Poissonian (bunching) | Thermal light |
| $-1 \leq Q < 0$ | Sub-Poissonian (antibunching) | Single-photon source |
| $Q = -1$ | Zero variance | Perfect Fock state |

---

## 3. Second-Order Correlation Function $g^{(2)}(\tau)$

The **Glauber second-order coherence function** (1963):

$$g^{(2)}(\tau) = \frac{\langle\hat{a}^\dagger(t)\hat{a}^\dagger(t+\tau)\hat{a}(t+\tau)\hat{a}(t)\rangle}{\langle\hat{a}^\dagger\hat{a}\rangle^2}$$

In terms of intensity:
$$g^{(2)}(\tau) = \frac{\langle:I(t)I(t+\tau):\rangle}{\langle I\rangle^2}$$

where $::$ denotes normal ordering.

**At zero delay:**
$$g^{(2)}(0) = \frac{\langle\hat{n}(\hat{n}-1)\rangle}{\langle\hat{n}\rangle^2} = 1 + \frac{\text{Var}(n) - \langle n\rangle}{\langle n\rangle^2}$$

**Key values:**

| State | $g^{(2)}(0)$ | Physical meaning |
|-------|------------|----------------|
| Fock $|1\rangle$ | **0** | True single-photon — can't split a photon |
| Fock $|n\rangle$ | $1 - 1/n$ | |
| Coherent $|\alpha\rangle$ | **1** | Poissonian, uncorrelated photons |
| Thermal (single mode) | **2** | Photon bunching |
| Thermal (multimode, $M$ modes) | $1 + 1/M$ | Approaches 1 for large $M$ |
| Squeezed (amplitude) | $> 1$ | Can be super-bunched |

**Classical constraint:** For any classical field: $g^{(2)}(0) \geq 1$ and $g^{(2)}(0) \geq g^{(2)}(\tau)$.

**Violation:** $g^{(2)}(0) < 1$ is a purely quantum signature — no classical wave model can produce this. This is **photon antibunching**.

---

## 4. Hanbury Brown–Twiss Experiment

Original **HBT experiment** (1954–1956): Measured angular diameter of Sirius using intensity correlations at radio wavelengths, then extended to optical. Demonstrated that thermal light shows intensity bunching ($g^{(2)}(0) = 2$).

**HBT interferometer setup:**
```
           50:50 BS
Input  → |         | → Detector 1 (D1)
          |         |
           → Detector 2 (D2)
                    ↓
            Coincidence counter with variable delay τ
```

**Measurement:**
$$g^{(2)}(\tau) \approx \frac{N_{\rm coinc}(\tau)}{N_1 N_2 T_{\rm window}}$$

where $N_{\rm coinc}$ = coincidence counts, $N_{1,2}$ = single counts.

**First photon antibunching (1977):** Kimble, Dagenais & Mandel observed $g^{(2)}(0) < 1$ from fluorescence of a single sodium atom — first proof of a non-classical photon source.

**Modern single-photon characterization:**
- $g^{(2)}(0) < 0.5$: unambiguous single-photon emission criterion
- $g^{(2)}(0) < 0.01$: state-of-the-art quantum dot sources
- $g^{(2)}(0) = 0.0028 \pm 0.0012$: record for InGaAs QD in DBR microcavity (2024)

---

## 5. Photon Bunching — Physical Picture

**Thermal light bunching:** Thermal photons are created by many independent random emitters (statistical ensemble). Their arrival times are correlated because multiple thermal fields can be in phase at the same instant:

$$g^{(2)}(0) = 2 > g^{(2)}(\tau) = 1 + e^{-2|\tau|/\tau_c}$$

Bunching time = coherence time $\tau_c$. For thermal light, knowing a photon arrived makes it **more likely** another arrived at the same time.

**Coherent light:** Each photon in a Poissonian stream is independent:
$$g^{(2)}(\tau) = 1 \quad \forall\tau$$

**Antibunching (quantum):** After emitting a photon, a single quantum emitter must re-excite before emitting again → photons are **spread out** in time:
$$g^{(2)}(0) = 0, \quad g^{(2)}(\tau) \to 1 \text{ as } \tau \to \infty$$

---

## 6. Higher-Order Correlations

**$n$th-order correlation function:**
$$g^{(n)}(\tau_1,\ldots,\tau_{n-1}) = \frac{\langle\hat{a}^{\dagger n}\hat{a}^n\rangle}{\langle\hat{a}^\dagger\hat{a}\rangle^n}$$

For a single-photon Fock state: $g^{(n)}(0) = 0$ for all $n \geq 2$.

**Photon-number-resolving (PNR) detectors** can measure the full $P(n)$ distribution — see [[18 - Single Photon Sources]].

**Cross-correlations in SPDC:** Signal-idler cross-correlation:
$$g^{(2)}_{si}(0) = 1 + \frac{1}{\mu}$$

where $\mu$ is the mean photon pair number per mode. For $\mu \ll 1$: $g^{(2)}_{si}(0) \gg 1$ — very strong correlations, used to certify entanglement.

---

## 7. Intensity Interferometry — Modern Applications

**Stellar intensity interferometry revival:** Using modern SNSPDs and quantum optics knowledge, $g^{(2)}$ measurements of starlight can measure stellar angular diameters with orders of magnitude better precision than HBT's original experiment. Ongoing projects include VERITAS (array of Cherenkov telescopes repurposed as HBT array).

**Quantum imaging:** $g^{(2)}$ correlations enable:
- **Ghost imaging:** Image formed using coincidence detection between spatially correlated photon pairs
- **Sub-Rayleigh imaging:** $n$th-order correlation measurements improve resolution by factor $n$
- **Quantum illumination:** $g^{(2)}$ between signal and idler improves target detection in noisy backgrounds

**Quantum optics metrology:** $g^{(2)}$ sets the absolute calibration of photon detection efficiency — comparison of measured vs. theoretical bunching for thermal light gives $\eta_{\rm detector}$.

---

## 8. Wigner Function Negativity and Non-Classicality

The **Wigner function** $W(x_1, x_2)$ provides a complete phase-space representation of any state (see [[14 - Coherent and Squeezed States]]).

**Non-classicality criterion:** A state is non-classical if and only if its **P-function** (Glauber-Sudarshan) is non-positive (negative values or more singular than a delta function).

Practical measures of non-classicality:
- $g^{(2)}(0) < 1$: antibunching
- $Q < 0$: Mandel Q parameter
- Negative Wigner function values
- Failure of separability (entanglement)

**Negativity volume** of Wigner function:
$$\delta = \frac{1}{2}\int\left(|W(x,p)| - W(x,p)\right)dx\,dp$$

$\delta > 0$ indicates non-classicality. For $|1\rangle$ state: $W$ has a negative dip of $-2/\pi$ at the origin.

---

## References

1. L. Mandel, "Sub-Poissonian photon statistics in resonance fluorescence," *Opt. Lett.* **4**, 205 (1979)
2. R.J. Glauber, "The quantum theory of optical coherence," *Phys. Rev.* **130**, 2529 (1963) — Nobel Prize
3. H.J. Kimble, M. Dagenais & L. Mandel, "Photon antibunching in resonance fluorescence," *Phys. Rev. Lett.* **39**, 691 (1977)
4. R. Hanbury Brown & R.Q. Twiss, "Correlation between photons in two coherent beams of light," *Nature* **177**, 27 (1956)
5. Tomm et al., "A bright and fast source of coherent single photons," *Nat. Nanotechnol.* **16**, 399 (2021)

---

**Prev:** [[14 - Coherent and Squeezed States]] | **Next:** [[16 - Entanglement and Bell States]]
