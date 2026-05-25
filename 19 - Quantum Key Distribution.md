17th May '26

Tags: [[quantum]] [[photonics]]

# 19 — Quantum Key Distribution

> **Why this matters:** QKD is the first commercial quantum technology — it provides information-theoretically secure key exchange, whose security is guaranteed by the laws of physics rather than computational hardness. Understanding QKD protocols from BB84 through twin-field QKD is essential for anyone working on quantum networks. QKD is currently deployed in metropolitan fiber networks and satellite links.

**Part of:** [[00 - Index]] | **Prev:** [[18 - Single Photon Sources]] | **Next:** [[20 - Linear Optical Quantum Computing]]

---

## 0. Foundation First

Quantum key distribution is a way for two parties to learn a shared secret while making eavesdropping show up as disturbance or inconsistent correlations.

The foundation is not "quantum encryption replaces all cryptography." It is narrower:
- quantum states help distribute fresh key material
- a public authenticated classical channel is still required
- the final key is used by ordinary cryptographic protocols

**Relatable example:** If a sealed envelope changes whenever someone opens it incorrectly, a sample of disturbed envelopes warns you not to trust the batch. BB84 makes that idea precise with incompatible measurement bases rather than paper seals.

The BB84 mental model:
1. Alice encodes a random bit in one of two bases.
2. Bob guesses a basis when measuring.
3. They keep only compatible basis choices.
4. Too many errors imply noise or eavesdropping.

**Common confusion:** QKD does not identify Eve on every photon. It bounds Eve's possible information statistically after sifting, error estimation, correction, and privacy amplification.

**Foundation checkpoint:** Explain why announcing bases after measurement does not reveal the kept raw bit values.

---

## 1. The Problem QKD Solves

**Key distribution problem:** Alice and Bob want to communicate securely. They need a shared secret key. Classical key exchange (e.g., Diffie-Hellman, RSA) relies on computational hardness, which will be broken by quantum computers (Shor's algorithm).

**QKD solution:** Generate a secret key using quantum mechanics. Security guaranteed by:
- **No-cloning theorem:** Eve cannot copy an unknown quantum state
- **Measurement disturbance:** Any measurement by Eve disturbs the quantum state → introduces detectable errors

---

## 2. BB84 Protocol (Bennett & Brassard, 1984)

The original and most widely deployed QKD protocol.

### 2.1 Qubit Encoding

Two pairs of non-orthogonal bases:
- **Rectilinear basis ($+$):** $|H\rangle = |0\rangle$, $|V\rangle = |1\rangle$
- **Diagonal basis ($\times$):** $|D\rangle = |+\rangle = (|H\rangle+|V\rangle)/\sqrt{2}$, $|A\rangle = |-\rangle = (|H\rangle-|V\rangle)/\sqrt{2}$

### 2.2 Protocol Steps

1. **Transmission:** Alice randomly chooses a bit (0/1) and a basis ($+/\times$), prepares and sends the corresponding photon
2. **Reception:** Bob randomly chooses a basis to measure in
3. **Sifting:** Alice and Bob publicly compare bases (not outcomes). Keep ~50% of bits where bases matched (**sifted key**)
4. **Error estimation:** Sacrifice a random subset of sifted key to estimate **QBER** (quantum bit error rate)
5. **Error correction:** Run a classical error-correcting protocol to reconcile remaining bits (e.g., Cascade, LDPC). Sacrifice $h(e_b)$ bits per bit.
6. **Privacy amplification:** Hash the corrected key to reduce Eve's information to $\epsilon$-negligible.

### 2.3 Security

**Intercept-resend attack:** Eve intercepts each photon, guesses basis, remeasures, sends new photon. QBER introduced: $e_b = 25\%$.

**Optimal individual attack:** For the optimal eavesdropping strategy: QBER threshold $e_b < 11\%$ for security.

**Asymptotic secret key rate:**
$$R \geq 1 - h(e_b) - h(e_p) \quad \text{(bits per sifted bit)}$$

where $e_b$ = bit error rate, $e_p$ = phase error rate (related via symmetry arguments), $h(x) = -x\log_2 x - (1-x)\log_2(1-x)$.

### 2.4 Decoy State BB84

Real sources emit coherent pulses (Poissonian photon number distribution) rather than perfect single photons. Multi-photon pulses are vulnerable to the **photon-number-splitting (PNS) attack** — Eve keeps one photon and forwards the rest.

**Decoy state method (Lo, Ma & Chen 2005):** Alice alternates between different mean photon numbers $\mu_s$ (signal), $\mu_d$ (decoy), $\mu_0 \approx 0$ (vacuum). The gain and QBER at each level bound the single-photon contribution:

$$Q_1 \geq \frac{\mu_s e^{-\mu_s}Q_\mu - \mu_d e^{-\mu_d}Q_d}{\mu_s - \mu_d}$$

Enables long-distance QKD with attenuated laser sources.

---

## 3. E91 Protocol (Ekert, 1991)

**Based on entanglement:**
1. A source distributes entangled Bell pairs $|\Psi^-\rangle$ to Alice and Bob
2. Each measures in one of three randomly chosen directions
3. Security check: test Bell inequality using measurement correlations
4. If CHSH $S > 2$: no eavesdropping → the correlated measurements generate a secret key

**Key insight:** If the Bell inequality is violated, the correlations cannot come from pre-shared classical information → no hidden variable (Eve) can account for them → secure.

E91 is equivalent to BB84 under appropriate mapping, but conceptually cleaner for device-independent security.

---

## 4. MDI-QKD (Lo, Curty & Qi, 2012)

**Problem:** All detector-side attacks (timing side-channels, trojan horse, efficiency mismatch) are vulnerabilities in standard QKD.

**Solution:** Remove trust assumptions from detectors.

### 4.1 Protocol

1. Alice and Bob each prepare and send qubits to an **untrusted middle node Charlie**
2. Charlie performs a Bell state measurement (BSM) on the received photons
3. Charlie announces BSM outcomes publicly
4. Based on outcomes, Alice and Bob can extract correlated bits → sifted key

**Security:** Relies only on Alice's and Bob's state preparation — not on Charlie's detectors. Charlie can be fully adversarial.

**Rate scaling:** $R \sim O(\eta_A \eta_B) = O(\eta^2)$ — quadratic in channel transmittance. Lower than BB84 at short distances but **immune to all detector attacks**.

**Demonstrated:** 200 km fiber, $10^{-3}$ bit/pulse; 421 km in TF-MDI-QKD (2022).

---

## 5. Twin-Field QKD (TF-QKD) — Breaking the Repeaterless Bound

**Problem:** The **PLOB (Pirandola-Laurenza-Ottaviani-Banchi) bound** sets a fundamental limit on key rate without quantum repeaters:

$$R_{\rm PLOB} \leq -\log_2(1-\eta) \approx \eta/\ln 2 \propto \eta$$

This limits QKD to ~300 km over standard fiber without repeaters.

**Twin-Field QKD (Lucamarini et al., Nature 2018):** Alice and Bob each send **coherent pulses** to a middle node Charlie, who performs an optical interference measurement (not a full BSM). The key is derived from the instances when exactly one photon is detected.

**Rate scaling:**
$$R_{\rm TF-QKD} \propto \sqrt{\eta}$$

This **beats the PLOB bound** — the first practically demonstrated method to do so over fiber.

### 5.1 TF-QKD Variants

| Protocol | Key feature | Status |
|---------|------------|--------|
| TF-QKD (Lucamarini 2018) | Original proposal | Theoretical |
| PM-QKD (Ma et al. 2018) | Phase-matching | Demonstrated |
| SNS-TF-QKD (Wang et al. 2018) | Sending or not sending | Demonstrated |
| Asymmetric TF-QKD | Unequal distances | Practical |

### 5.2 Long-Distance Demonstrations

| Year | Distance | Rate | Group |
|------|---------|------|-------|
| 2019 | 300 km | $\sim 0.01$ bps | Toshiba |
| 2021 | 605 km | ~1 bps | USTC |
| 2023 | 1002 km | ~1 bps | USTC/NTT |

The 1002 km record (Yin et al. 2023) is currently the longest terrestrial QKD demonstration.

---

## 6. Satellite QKD

**Micius satellite (China, 2016–present):** The world's first dedicated quantum science satellite.

**Key achievements:**
- **QKD over 1200 km** (ground-to-satellite): secure key rates $\sim 0.01$ bps
- **Quantum teleportation** over 1400 km ground-satellite
- **Entanglement distribution** over 1200 km (Pan group, Science 2017)
- **Intercontinental QKD** between Beijing and Vienna (Pan et al., Science 2018) — using satellite relay

**Atmospheric turbulence** limits: adaptive optics, small telescopes, time-multiplexing solutions.

**Future satellites:**
- ESA's **Eagle-1** (planned 2027): European QKD satellite
- **SpeQtre** (Singapore, 2023): Tested quantum sources in orbit
- QEYSSat (Canada): Quantum encryption and science satellite

---

## 7. Continuous Variable QKD (CV-QKD)

Instead of discrete qubit encoding, use continuous field quadratures $(\hat{X}, \hat{P})$ of coherent or squeezed states.

**GG02 Protocol (Grosshans & Grangier, 2002):**
- Alice prepares a coherent state $|\alpha\rangle$ with Gaussian-random $\alpha$
- Bob measures $\hat{X}$ or $\hat{P}$ (homodyne) or both (heterodyne)
- Security from Gaussian nature of optimal Eve attacks

**Key advantage:** Uses standard telecom components — no specialized single-photon detectors, just high-efficiency photodiodes. **Room-temperature operation**.

**Key rate (reverse reconciliation):**
$$R = \beta I(A:B) - S(E:B)$$

where $\beta$ is reconciliation efficiency (~95% modern), $I(A:B)$ is mutual information, $S(E:B)$ is Holevo information for Eve.

**Range limitation:** CV-QKD limited to ~200 km by excess noise. Recent progress: 200 km with optimized reconciliation (2024).

---

## 8. Security Proofs — Framework

**Security hierarchy:**
1. **Individual attacks:** Eve attacks each qubit independently → easiest to prove
2. **Collective attacks:** Eve stores all ancillas, does optimal collective measurement → standard security level
3. **Coherent attacks:** Eve's most general attack (correlates ancillas across many pulses) → strongest assumption

**Composable security:** QKD key is secure for **composable use** (can be plugged into any cryptographic protocol) if it satisfies:

$$\Pr[\text{Eve's info} > \varepsilon] < \varepsilon_{\rm fail}$$

where $\varepsilon_{\rm fail}$ is the failure probability (typically $\sim 10^{-10}$).

**Finite-key analysis:** Practical QKD uses finite blocks of data. Statistical fluctuations require more bits discarded than in the asymptotic limit. Modern implementations use multiplicative Chernoff bounds.

---

## References

1. C.H. Bennett & G. Brassard, "Quantum cryptography: Public key distribution and coin tossing," *Proc. IEEE Int. Conf. Computers, Systems and Signal Processing* (1984)
2. A.K. Ekert, "Quantum cryptography based on Bell's theorem," *PRL* **67**, 661 (1991)
3. H.-K. Lo, M. Curty & B. Qi, "Measurement-device-independent quantum key distribution," *PRL* **108**, 130503 (2012)
4. M. Lucamarini et al., "Overcoming the rate-distance limit of quantum key distribution without quantum repeaters," *Nature* **557**, 400 (2018)
5. J. Yin et al., "Entanglement-based secure quantum cryptography over 1,120 km," *Nature* **582**, 501 (2020)
6. H.-L. Yin et al., "1002-km twin-field quantum key distribution," *PRL* **130**, 250802 (2023)

---

**Prev:** [[18 - Single Photon Sources]] | **Next:** [[20 - Linear Optical Quantum Computing]]
