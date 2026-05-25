22nd May '26

Tags: [[quantum]] [[photonics]]

# 13a - Ladder Operators, Fock States, and Coherent States

> **Why this matters:** Quantum photonics becomes much easier once three ideas feel natural: a light **mode** behaves like a quantum harmonic oscillator, ladder operators move that oscillator between photon-number states, and real optical fields are often superpositions of those number states rather than "a fixed pile of photons."

**Part of:** [[00 - Index]] | **Prev:** [[13 - Quantization of the EM Field]] | **Next:** [[14 - Coherent and Squeezed States]]

---

## 0. Foundation First: The Mental Model

Before the equations, separate three ideas that are easy to mix up:

1. A **mode** is one distinguishable optical degree of freedom.
2. A **state** tells us what quantum state that mode is in.
3. A **measurement** asks a particular question about that state.

For example, a mode could mean:
- one cavity resonance at frequency $\omega$
- one path, polarization, frequency, and temporal wavepacket in an experiment
- the optical field shape matched by a detector or local oscillator

Think of a mode as **one labeled container for excitation**. The label matters. A horizontally polarized photon in path A and a vertically polarized photon in path B generally occupy different modes.

For one mode, the allowed excitation levels are
$$
|0\rangle,\ |1\rangle,\ |2\rangle,\ \ldots
$$

In photonics we call the excitation number the **photon number**. The same mathematical ladder appears in the quantum harmonic oscillator because a single electromagnetic mode is mathematically a harmonic oscillator.

> **Foundation:** Creation and annihilation operators do not create or destroy "light in general." They add or remove one quantum of excitation from a **specified mode**.

---

## 1. Why a Light Mode Looks Like an Oscillator

A classical harmonic oscillator stores energy by trading between two forms:
- a mass and spring trade kinetic and potential energy
- an LC resonator trades magnetic and electric energy
- an electromagnetic field mode trades magnetic-field and electric-field energy

After quantization, each optical mode has the same energy ladder as a quantum harmonic oscillator:
$$
\hat{H} = \hbar\omega\left(\hat{n} + \frac{1}{2}\right)
$$

where:
- $\omega$ is the angular frequency of the mode
- $\hbar\omega$ is the energy spacing between adjacent levels
- $\hat{n}$ is the number operator
- $\frac{1}{2}\hbar\omega$ is the zero-point energy

So moving from $|n\rangle$ to $|n+1\rangle$ increases the mode energy by exactly
$$
\Delta E = \hbar\omega.
$$

That energy packet is what photon counting calls **one photon in that mode**.

### A useful picture

Picture a staircase where every step is separated by the same height $\hbar\omega$:

| State | Photon number | Energy |
|---|---:|---|
| $|0\rangle$ | 0 | $\frac{1}{2}\hbar\omega$ |
| $|1\rangle$ | 1 | $\frac{3}{2}\hbar\omega$ |
| $|2\rangle$ | 2 | $\frac{5}{2}\hbar\omega$ |
| $|n\rangle$ | $n$ | $\left(n+\frac{1}{2}\right)\hbar\omega$ |

The operators $\hat{a}$ and $\hat{a}^\dagger$ are the rules for stepping down and up this staircase.

---

## 2. Creation and Annihilation Operators

For one optical mode:
- $\hat{a}$ is the **annihilation operator**
- $\hat{a}^\dagger$ is the **creation operator**

Their core actions are
$$
\hat{a}|n\rangle = \sqrt{n}\,|n-1\rangle
$$
$$
\hat{a}^\dagger|n\rangle = \sqrt{n+1}\,|n+1\rangle.
$$

So:
$$
\hat{a}|0\rangle = 0
$$
$$
\hat{a}|1\rangle = |0\rangle
$$
$$
\hat{a}^\dagger|0\rangle = |1\rangle
$$
$$
\hat{a}^\dagger|1\rangle = \sqrt{2}|2\rangle.
$$

The vacuum cannot be lowered below zero photons. That is why
$$
\hat{a}|0\rangle = 0
$$
is foundational.

### What does the square root factor mean?

At first glance the factor $\sqrt{n}$ looks like an annoying mathematical detail. It is not optional. It keeps the ladder algebra consistent with normalized number states and gives bosons their correct counting rules.

If $|n\rangle$ is normalized, then after removing a photon:
$$
\|\hat{a}|n\rangle\|^2 = n.
$$

The factor $n$ is also physically meaningful. If a mode already has more photons, processes proportional to field amplitude can be enhanced. This is one route into the intuition behind **stimulated emission** and bosonic bunching.

### Relatable example: shelves with identical books

Suppose a shelf is labeled "this optical mode." If it contains $n$ identical books, removing one changes the shelf from $n$ books to $n-1$ books. Quantum mechanics also tracks the amplitude associated with that change. For indistinguishable bosonic excitations, there are $n$ equivalent ways for "one of the photons" to be removed, which produces the amplitude factor $\sqrt{n}$ and probability factor $n$.

Do not over-literalize the shelf: photons in one mode are not individually tagged books. The point is that occupation number matters.

---

## 3. The Commutator: Order Matters

The operators obey
$$
[\hat{a},\hat{a}^\dagger]
= \hat{a}\hat{a}^\dagger - \hat{a}^\dagger\hat{a}
= 1.
$$

This says:
$$
\hat{a}\hat{a}^\dagger \neq \hat{a}^\dagger\hat{a}.
$$

Try both orders on $|n\rangle$:
$$
\hat{a}^\dagger\hat{a}|n\rangle = n|n\rangle
$$
$$
\hat{a}\hat{a}^\dagger|n\rangle = (n+1)|n\rangle.
$$

Why the difference?  
In the second order, creation happens first, so annihilation acts on a state with one extra photon.

### Vacuum example

On the vacuum:
$$
\hat{a}^\dagger\hat{a}|0\rangle = 0
$$
but
$$
\hat{a}\hat{a}^\dagger|0\rangle = |0\rangle.
$$

This is one of the cleanest places to see that quantum operators are actions, and **the order of actions matters**.

---

## 4. The Number Operator

The photon number operator is
$$
\hat{n} = \hat{a}^\dagger\hat{a}.
$$

It asks: "How many excitations are in this mode?"

Its eigenstates are the number states:
$$
\hat{n}|n\rangle = n|n\rangle.
$$

For example:
$$
\hat{n}|3\rangle = 3|3\rangle.
$$

If the state is definitely $|3\rangle$, an ideal photon-number-resolving measurement of that mode returns 3 every time.

The Hamiltonian is then
$$
\hat{H} = \hbar\omega\left(\hat{a}^\dagger\hat{a}+\frac{1}{2}\right).
$$

The same $\hat{a}^\dagger\hat{a}$ that counts photons also determines the excitation energy.

---

## 5. Fock States: Definite Photon Number

A **Fock state** or **number state** is a state with a definite number of photons in a mode:
$$
|n\rangle.
$$

It can be built from vacuum by applying creation operators:
$$
|n\rangle = \frac{(\hat{a}^\dagger)^n}{\sqrt{n!}}|0\rangle.
$$

Examples:
$$
|1\rangle = \hat{a}^\dagger|0\rangle
$$
$$
|2\rangle = \frac{(\hat{a}^\dagger)^2}{\sqrt{2}}|0\rangle
$$
$$
|3\rangle = \frac{(\hat{a}^\dagger)^3}{\sqrt{6}}|0\rangle.
$$

The $1/\sqrt{n!}$ keeps the state normalized after repeated ladder operations.

### Fock basis as a language

For one mode, the Fock states form a basis:
$$
|\psi\rangle = c_0|0\rangle + c_1|1\rangle + c_2|2\rangle + \cdots
$$
with
$$
\sum_{n=0}^{\infty}|c_n|^2 = 1.
$$

If we perform ideal photon counting, the probability to count $n$ photons is
$$
P(n) = |c_n|^2
$$
for a pure state written in this basis.

So a state such as
$$
|\psi\rangle = \frac{|0\rangle + |1\rangle}{\sqrt{2}}
$$
gives:
- 0 photons with probability $1/2$
- 1 photon with probability $1/2$

It is not "half a photon" in a photon-counting measurement. It is a quantum superposition whose counting outcomes are discrete.

### Photon counting in practice

Photon counting measurements care about occupation number. An ideal detector asking "how many photons arrived in this mode during this measurement window?" distinguishes the Fock components.

Examples:

| Input state | Ideal photon-count result |
|---|---|
| $|0\rangle$ | always 0 |
| $|1\rangle$ | always 1 |
| $|5\rangle$ | always 5 |
| $(|0\rangle+|1\rangle)/\sqrt{2}$ | 0 or 1 probabilistically |

Real detectors complicate this with loss, dark counts, dead time, mode mismatch, and sometimes no number resolution. The Fock-state picture is still the clean starting point.

---

## 6. Mean Photon Number Is Not the Whole State

Two states can have the same average photon number and behave very differently.

Compare:
$$
|1\rangle
$$
and a weak coherent state with
$$
\langle \hat{n}\rangle = 1.
$$

Both have mean photon number 1. But:
- $|1\rangle$ returns exactly one photon in ideal photon counting
- the coherent state returns 0, 1, 2, ... photons with a Poisson distribution

The average only tells you the center of the distribution. It does not tell you whether photon number is sharp, noisy, or correlated.

> **Foundation:** "How much light on average?" and "what quantum state of light?" are different questions.

---

## 7. Coherent States: The Quantum State Closest to a Classical Field

A **coherent state** $|\alpha\rangle$ is defined by
$$
\hat{a}|\alpha\rangle = \alpha|\alpha\rangle
$$
where $\alpha$ is a complex number.

This means a coherent state is an eigenstate of the annihilation operator.

That definition is strange at first: annihilation removes one photon, yet the state remains the "same kind" of state, only multiplied by $\alpha$. The reason is that a coherent state is not a definite-number state. It already contains a carefully weighted superposition of all photon numbers:
$$
|\alpha\rangle =
e^{-|\alpha|^2/2}
\sum_{n=0}^{\infty}
\frac{\alpha^n}{\sqrt{n!}}|n\rangle.
$$

Removing one photon shifts weights down the ladder in exactly the way that reproduces the original superposition.

### Intuition: a stable wave amplitude with quantum grain

In classical optics we describe one mode by an oscillating complex field amplitude. Coherent states are the quantum states whose average field behaves most like that classical amplitude.

Write
$$
\alpha = |\alpha|e^{i\phi}.
$$

Then:
- $|\alpha|^2$ sets the mean photon number
- $\phi$ sets the optical phase reference of the field

The mean photon number is
$$
\langle \hat{n}\rangle = |\alpha|^2.
$$

So $|\alpha|$ behaves like an amplitude, while $|\alpha|^2$ behaves like an intensity or photon-number scale.

---

## 8. Photon Counting a Coherent State

Because $|\alpha\rangle$ is a superposition of Fock states, photon counting has a distribution:
$$
P(n) =
|\langle n|\alpha\rangle|^2
= e^{-|\alpha|^2}\frac{|\alpha|^{2n}}{n!}.
$$

This is a **Poisson distribution** with
$$
\bar{n} = |\alpha|^2
$$
and
$$
(\Delta n)^2 = \bar{n}.
$$

For coherent light:
$$
\Delta n = \sqrt{\bar{n}}.
$$

The relative noise becomes smaller for bright fields:
$$
\frac{\Delta n}{\bar{n}} = \frac{1}{\sqrt{\bar{n}}}.
$$

### Example: weak laser pulse

Suppose a coherent pulse has
$$
\bar{n}=|\alpha|^2=0.1.
$$

Then approximately:
$$
P(0)=e^{-0.1}\approx 0.905
$$
$$
P(1)=e^{-0.1}(0.1)\approx 0.0905
$$
$$
P(2)=e^{-0.1}\frac{0.1^2}{2}\approx 0.0045.
$$

Most pulses are empty, some contain one photon, and a small fraction contain two. This is why an attenuated laser is **not** an ideal single-photon source even when its average photon number is far below 1.

### Example: bright laser mode

If
$$
\bar{n}=10^6,
$$
then
$$
\Delta n = 10^3.
$$

An uncertainty of a thousand photons sounds large, but the relative fluctuation is only
$$
10^3/10^6 = 0.1\%.
$$

That is why bright coherent light can look smooth and classical even though photon counts remain granular.

---

## 9. Fock States and Coherent States Feel Different

| Question | Fock state $|n\rangle$ | Coherent state $|\alpha\rangle$ |
|---|---|---|
| Photon number | definite | distributed |
| Photon-count statistics | exactly $n$ | Poissonian |
| Mean field amplitude $\langle\hat{a}\rangle$ | 0 | $\alpha$ |
| Optical phase intuition | no classical phase amplitude | phase carried by complex $\alpha$ |
| Classical-light resemblance | poor | strong |
| Typical role | single-photon resources, number basis | laser-like fields, local oscillators |

### Why does a Fock state have zero field amplitude?

For $|n\rangle$:
$$
\langle n|\hat{a}|n\rangle = 0.
$$

The operator $\hat{a}$ maps $|n\rangle$ to $|n-1\rangle$, which is orthogonal to $|n\rangle$. The overlap vanishes.

This does **not** mean the Fock state has no energy. It means it does not have a classical complex amplitude in the same way a coherent state does.

---

## 10. A Simple Calculation That Connects Everything

Take the one-photon state:
$$
|1\rangle.
$$

### Count it

$$
\hat{n}|1\rangle
= \hat{a}^\dagger\hat{a}|1\rangle
= \hat{a}^\dagger|0\rangle
= |1\rangle.
$$

The eigenvalue is 1, so the mode has one photon.

### Remove its photon

$$
\hat{a}|1\rangle = |0\rangle.
$$

### Add one more photon

$$
\hat{a}^\dagger|1\rangle = \sqrt{2}|2\rangle.
$$

After normalization, the new number state is $|2\rangle$. The $\sqrt{2}$ belongs to the transition amplitude produced by the operator.

---

## 11. Multiple Modes: Counting Needs Labels

In photonics, we almost never have only one possible mode. A state like
$$
|1\rangle_A|0\rangle_B
$$
means one photon in mode A and vacuum in mode B.

Often we abbreviate it as
$$
|1,0\rangle.
$$

The mode operators carry labels:
$$
\hat{a}_A^\dagger|0,0\rangle = |1,0\rangle
$$
$$
\hat{a}_B^\dagger|0,0\rangle = |0,1\rangle.
$$

For distinct modes:
$$
[\hat{a}_A,\hat{a}_B^\dagger]=0
$$
if $A\neq B$.

For the same mode:
$$
[\hat{a}_A,\hat{a}_A^\dagger]=1.
$$

### Path-superposition example

A single photon after a 50:50 beam splitter can be in a state like
$$
\frac{|1,0\rangle + i|0,1\rangle}{\sqrt{2}}.
$$

It is not "half a photon in each detector" in the photon-counting outcome. A detector click occurs in one path or the other, while the amplitudes across paths determine interference if the paths are recombined.

---

## 12. Common Confusions to Clear Early

### "Annihilation means the photon physically vanished everywhere."

Not exactly. $\hat{a}$ is an operator acting on the state of a specified mode. In modeling absorption or detection, annihilation operators appear because the process lowers the field occupation by one, but a full physical process also includes the detector, atom, environment, and probabilities.

### "A coherent state has a precise photon number because a laser looks stable."

No. A coherent state has a precise complex-amplitude structure but Poissonian photon-number uncertainty.

### "A Fock state with $n=1$ is just a very weak classical wave."

No. A weak coherent wave still has vacuum and multiphoton components. An ideal $|1\rangle$ has one and only one photon in the mode.

### "Zero photons means nothing is left."

The vacuum $|0\rangle$ has no countable photons in that mode, but it is still a quantum state with vacuum fluctuations and zero-point structure.

### "$\hat{a}^\dagger$ is the Hermitian conjugate of $\hat{a}$, so they should measure observables."

They are operators, but neither $\hat{a}$ nor $\hat{a}^\dagger$ alone is Hermitian, so neither is directly an observable. Hermitian combinations such as quadratures and $\hat{n}=\hat{a}^\dagger\hat{a}$ correspond to observables.

---

## 13. Foundation Checklist

You should be able to say these without hesitation:

1. A single optical mode is quantized like a harmonic oscillator.
2. $|n\rangle$ means exactly $n$ photons in that mode.
3. $\hat{a}$ lowers number and $\hat{a}^\dagger$ raises number.
4. $\hat{a}|n\rangle=\sqrt{n}|n-1\rangle$ and $\hat{a}^\dagger|n\rangle=\sqrt{n+1}|n+1\rangle$.
5. $\hat{n}=\hat{a}^\dagger\hat{a}$ and $\hat{n}|n\rangle=n|n\rangle$.
6. $[\hat{a},\hat{a}^\dagger]=1$ means the raising/lowering order matters.
7. Fock states have definite photon number.
8. Coherent states are superpositions of all Fock states with Poisson photon counts.
9. $|\alpha|^2$ is the mean photon number of $|\alpha\rangle$.
10. A weak coherent state is not the same as a single-photon Fock state.

---

## 14. Minimal Formula Sheet

$$
[\hat{a},\hat{a}^\dagger]=1
$$

$$
\hat{a}|n\rangle=\sqrt{n}|n-1\rangle
$$

$$
\hat{a}^\dagger|n\rangle=\sqrt{n+1}|n+1\rangle
$$

$$
\hat{n}=\hat{a}^\dagger\hat{a}
$$

$$
\hat{n}|n\rangle=n|n\rangle
$$

$$
|n\rangle=\frac{(\hat{a}^\dagger)^n}{\sqrt{n!}}|0\rangle
$$

$$
\hat{H}=\hbar\omega\left(\hat{n}+\frac{1}{2}\right)
$$

$$
\hat{a}|\alpha\rangle=\alpha|\alpha\rangle
$$

$$
|\alpha\rangle=e^{-|\alpha|^2/2}\sum_{n=0}^{\infty}\frac{\alpha^n}{\sqrt{n!}}|n\rangle
$$

$$
P_{\alpha}(n)=e^{-|\alpha|^2}\frac{|\alpha|^{2n}}{n!}
$$

$$
\langle \hat{n}\rangle_{\alpha}=|\alpha|^2
$$

---

## References

1. C. Gerry and P. Knight, *Introductory Quantum Optics*, Chapters 1-3.
2. R. Loudon, *The Quantum Theory of Light*, Chapters 4-5.
3. M. O. Scully and M. S. Zubairy, *Quantum Optics*, Chapters 1-3.

---

**Prev:** [[13 - Quantization of the EM Field]] | **Next:** [[14 - Coherent and Squeezed States]] | **Related:** [[15 - Photon Statistics and Correlations]]
