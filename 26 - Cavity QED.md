17th May '26

Tags: [[quantum]] [[photonics]]

# 26 — Cavity Quantum Electrodynamics (cQED)

> **Why this matters:** Cavity QED is the fundamental framework describing the interaction between a single quantum emitter (atom, quantum dot, NV center) and a single mode of the electromagnetic field inside a cavity. It produces the Purcell effect (enhanced emission rates), vacuum Rabi splitting (a quantum signature), and photon blockade (a photon-photon interaction). These effects underpin all cavity-enhanced single-photon sources and many quantum gate proposals.

**Part of:** [[00 - Index]] | **Prev:** [[25 - Continuous Variable Quantum Information]] | **Next:** [[27 - Quantum Dots and Nanophotonics]]

---

## 0. Foundation First

Cavity QED studies what changes when an emitter and an optical mode meet repeatedly instead of interacting once in open space.

A cavity does two related things:
- it selects and stores a field mode
- it changes how strongly an emitter couples to that mode relative to loss channels

**Relatable example:** A singer in open air sends sound everywhere. In a resonant room, a selected note returns and interacts with the singer's next sound strongly. A quantum emitter in a cavity gets the optical version, with single excitations exchanged between emitter and mode.

The three rates to watch are:
- $g$ for coherent emitter-cavity coupling
- $\kappa$ for cavity leakage
- $\gamma$ for emitter decay outside the desired coherent exchange

If loss wins, the cavity can still redirect and speed emission through the Purcell effect. If coherent coupling wins, one excitation can oscillate between matter and light before it decays.

**Common confusion:** A high-$Q$ cavity alone does not guarantee strong coupling. Mode volume, spectral alignment, dipole alignment, and loss rates all matter.

**Foundation checkpoint:** Explain the physical difference between enhancing emission into a cavity mode and coherently swapping one excitation back and forth.

---

## 1. The Jaynes-Cummings Model

The **Jaynes-Cummings (JC) model** describes a two-level atom (TLA) coupled to a single cavity mode. It is exactly solvable under the **rotating wave approximation (RWA)**.

$$\hat{H}_{\rm JC} = \underbrace{\frac{\hbar\omega_a}{2}\hat{\sigma}_z}_{\rm atom} + \underbrace{\hbar\omega_c\hat{a}^\dagger\hat{a}}_{\rm cavity} + \underbrace{\hbar g(\hat{\sigma}_+\hat{a} + \hat{\sigma}_-\hat{a}^\dagger)}_{\rm interaction}$$

where:
- $\omega_a$: atomic transition frequency
- $\omega_c$: cavity mode frequency
- $g$: vacuum Rabi coupling constant
- $\hat{\sigma}_{\pm}$: atomic raising/lowering operators
- $\hat{a}, \hat{a}^\dagger$: cavity photon operators

**Vacuum Rabi coupling:**
$$g = \frac{\mathbf{d} \cdot \hat{\epsilon}}{\hbar}\sqrt{\frac{\hbar\omega_c}{2\varepsilon_0 V_{\rm mode}}}$$

- $\mathbf{d}$: transition dipole moment
- $\hat{\epsilon}$: cavity mode polarization
- $V_{\rm mode}$: cavity mode volume

**Key insight:** $g \propto 1/\sqrt{V_{\rm mode}}$ — smaller cavity volume → stronger coupling.

---

## 2. Dressed States and Vacuum Rabi Oscillations

**Dressed states** — eigenstates of $\hat{H}_{\rm JC}$ at resonance ($\omega_a = \omega_c$):

$$|+,n\rangle = \frac{|e,n\rangle + |g,n+1\rangle}{\sqrt{2}}, \quad E_{+,n} = (n+1)\hbar\omega_c + \hbar g\sqrt{n+1}$$
$$|-,n\rangle = \frac{|e,n\rangle - |g,n+1\rangle}{\sqrt{2}}, \quad E_{-,n} = (n+1)\hbar\omega_c - \hbar g\sqrt{n+1}$$

**Energy splitting between dressed states:** $2\hbar g\sqrt{n+1}$ (depends on photon number!).

**Vacuum Rabi oscillations** — starting from $|e,0\rangle$ (excited atom, empty cavity):

$$|\psi(t)\rangle = \cos(gt)|e,0\rangle - i\sin(gt)|g,1\rangle$$

**Population inversion:**
$$W(t) = \langle\hat{\sigma}_z\rangle = -\cos(2gt)$$

The atom and cavity **exchange a single photon coherently** at frequency $\Omega_R = 2g$ (vacuum Rabi frequency). This is purely a quantum effect — no photons need to be present initially.

**Collapses and revivals:** For a coherent state input with $\bar{n}$ photons, the different frequency components ($2g\sqrt{n+1}$ for each $n$) dephase → collapse of oscillations → re-phase → revivals. The revival time $T_{\rm rev} = 2\pi/g$ is a fingerprint of the discrete quantum nature of the photon field.

---

## 3. Open System: Dissipation and the Master Equation

Real cavities decay (leakage rate $\kappa$) and atoms emit spontaneously ($\gamma$). The **Lindblad master equation:**

$$\dot{\hat{\rho}} = -\frac{i}{\hbar}[\hat{H}_{\rm JC}, \hat{\rho}] + \kappa\mathcal{D}[\hat{a}]\hat{\rho} + \frac{\gamma}{2}\mathcal{D}[\hat{\sigma}_-]\hat{\rho} + \frac{\gamma_\phi}{2}\mathcal{D}[\hat{\sigma}_z]\hat{\rho}$$

where $\mathcal{D}[\hat{A}]\hat{\rho} = 2\hat{A}\hat{\rho}\hat{A}^\dagger - \hat{A}^\dagger\hat{A}\hat{\rho} - \hat{\rho}\hat{A}^\dagger\hat{A}$ is the dissipator.

**Key rates:**
- $\kappa$: cavity field decay rate = $\omega_c/Q$ (cavity photon lifetime $\tau_c = 1/\kappa$)
- $\gamma$: atomic spontaneous emission rate (free space)
- $\gamma_\phi$: pure dephasing rate

**Cooperativity parameter:**
$$C = \frac{g^2}{\kappa\gamma}$$

The cooperativity $C$ determines whether light-matter interaction or dissipation wins.

---

## 4. Weak and Strong Coupling Regimes

### 4.1 Weak Coupling (Bad Cavity Limit): Purcell Effect

**Condition:** $\kappa \gg g, \gamma$ (cavity decay faster than atom-cavity coherence)

The cavity acts as a modified electromagnetic environment for the atom. The emission rate is **enhanced** by the **Purcell factor:**

$$\Gamma_{\rm cav} = F_P \gamma_{\rm free}$$

$$\boxed{F_P = \frac{3}{4\pi^2}\left(\frac{\lambda}{n}\right)^3\frac{Q}{V_{\rm mode}}}$$

**Physics:** The cavity increases the local density of electromagnetic states → Fermi's golden rule gives enhanced emission rate.

**Beta factor** (fraction of emission into cavity mode):
$$\beta = \frac{F_P}{F_P + 1}$$

For $F_P = 100$: $\beta = 99\%$ — nearly all photons emitted into the cavity mode.

**Engineering the Purcell factor:**
- High $Q$: requires low-loss cavity (DBR mirrors, photonic crystal)
- Low $V_{\rm mode}$: requires tight mode confinement (PhC nanocavity, micropillar)
- Mode matching: emitter must be at field maximum and spectrally resonant

**Practical Purcell factors:**
| Platform | $Q$ | $V$ | $F_P$ |
|---------|-----|-----|------|
| Micropillar | $10^4$ | $3(\lambda/n)^3$ | ~50 |
| PhC L3 cavity | $10^5$ | $0.1(\lambda/n)^3$ | ~1000 |
| CBG resonator | $10^3$ | $10(\lambda/n)^3$ | ~20 (broadband) |
| Toroidal microresonator | $10^8$ | $100(\lambda/n)^3$ | ~10,000 |

### 4.2 Strong Coupling Regime

**Condition:** $g > \kappa/2, \gamma/2$ — coherent interaction faster than dissipation.

**Observable:** The transmission spectrum of the cavity shows **vacuum Rabi splitting** — two peaks separated by $2g$ instead of one single peak.

$$\omega_\pm = \omega_c \pm g \quad \text{(at resonance)}$$

**Significance:**
- Coherent quantum information exchange between atom and cavity
- Basis for quantum gates: photon-photon interactions via atom
- Non-classical light generation

**Experimental milestones:**
- **Microwave cQED** (Haroche, Paris, 1985–2012): Rydberg atoms in superconducting cavities, $g/2\pi \sim$ 50 kHz, Nobel Prize 2012
- **Optical cQED** (Kimble, Caltech, 1992): Cs atoms in Fabry-Pérot, $g/2\pi \sim$ 10 MHz
- **Semiconductor QD** (Yoshie et al., Nature 2004): InAs QD in PhC, $g/2\pi \sim$ 25 GHz
- **Circuit QED** (Wallraff, Yale, 2004): Transmon qubit + microwave resonator, $g/2\pi \sim$ 200 MHz — foundation of superconducting quantum computers

### 4.3 Ultrastrong Coupling

**Condition:** $g \sim \omega_c$ — coupling comparable to field frequency.

Jaynes-Cummings model breaks down (can't do RWA). Counter-rotating terms $\hat{\sigma}_+\hat{a}^\dagger + \hat{\sigma}_-\hat{a}$ become important.

**New phenomena:**
- Ground state contains virtual photons
- Squeezed vacuum in ground state
- Photon-vacuum states with nonzero photon number

Demonstrated in: cyclotron resonance in 2DEG, flux qubits, polariton systems.

---

## 5. Photon Blockade

**Anharmonic JC ladder:** The energy splitting between dressed states depends on $n$: $E_{+,n} - E_{+,n-1} = \hbar g(\sqrt{n+1} - \sqrt{n})$.

For $n=1$: splitting $= 2\hbar g$.
For $n=2$: splitting $= \hbar g(\sqrt{3}-1) \neq \hbar g$.

**A photon already in the cavity prevents a second photon from entering** (resonance condition is different for 2-photon state).

This is a **photon-photon interaction mediated by the atom** — creates strongly sub-Poissonian light.

**Output:** When driving at the one-photon resonance $\omega_{+,0}$:
$$g^{(2)}(0) \ll 1$$

**First demonstrated:** Birnbaum et al. (Kimble group), *Nature* **436**, 87 (2005) — single Cs atom in optical cavity.

**Applications:**
- Single-photon switches
- Photon-number-selective operations
- Deterministic photon-photon gates
- All-optical transistors

---

## 6. Input-Output Theory

The **input-output formalism** (Collett & Gardiner, 1984) describes the field outside the cavity:

$$\hat{a}_{\rm out}(t) = \sqrt{\kappa}\hat{a}(t) - \hat{a}_{\rm in}(t)$$

**Reflection from cavity:**
$$\hat{a}_{\rm out}(\omega) = r(\omega)\hat{a}_{\rm in}(\omega)$$

**Reflection coefficient:**
$$r(\omega) = \frac{(\omega - \omega_a + i\gamma/2)(\kappa/2 - i(\omega-\omega_c)) - g^2}{(\omega - \omega_a + i\gamma/2)(\kappa/2 + i(\omega-\omega_c)) + g^2}$$

**Transmission/reflection spectrum:** Shows vacuum Rabi splitting in strong coupling, Lorentzian enhancement in weak coupling.

**Photon routing with cavity:** By exploiting the photon-number-dependent reflection, a cavity atom system can route photons between channels conditionally — **photon-photon gate** principle.

---

## References

1. E.T. Jaynes & F.W. Cummings, "Comparison of quantum and semiclassical radiation theories," *Proc. IEEE* **51**, 89 (1963)
2. R.J. Thompson, G. Rempe & H.J. Kimble, "Observation of normal-mode splitting for an atom in an optical cavity," *PRL* **68**, 1132 (1992)
3. K.M. Birnbaum et al., "Photon blockade in an optical cavity with one trapped atom," *Nature* **436**, 87 (2005)
4. A. Wallraff et al., "Strong coupling of a single photon to a superconducting qubit," *Nature* **431**, 162 (2004) — circuit QED
5. K. Hennessy et al., "Quantum nature of a strongly coupled single quantum dot-cavity system," *Nature* **445**, 896 (2007)

---

**Prev:** [[25 - Continuous Variable Quantum Information]] | **Next:** [[27 - Quantum Dots and Nanophotonics]]
