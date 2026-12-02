---
title: Spin Precession in a Uniform Magnetic Field
course: Quantum Mechanics I
topic: Quantum Dynamics and Larmor Precession
primary_reference: "Sakurai, Ch. 2, Section 2.1"
tags:
  - quantum-mechanics
  - spin
  - larmor-precession
  - sakurai
  - extra-credit
status: reviewed
---

# Spin Precession in a Uniform Magnetic Field

> [!info] Extra Credit Assignment Requirements (P2)
> - **Topic:** Spin Precession in a uniform magnetic field (Sakurai, Ch. 2, Section 2.1 + supplementary references).
> - **Format:** Handwritten (with student identification, clarity, and justification of every algebraic step).
> - **Submission:** Scanned as a PDF, strictly via SIGAA.

**Spin precession** (or *Larmor precession*) in a uniform magnetic field describes the time-dependent rotation of the spin angular momentum vector around the direction of the magnetic field lines. Below, the physical and mathematical development of the problem is presented step by step, justifying each algebraic transition in both the Schrödinger and Heisenberg pictures.

---

## 1. System Definition and Interaction Hamiltonian

> [!note] Unit Convention
> The entire derivation below adopts the **Gaussian (CGS) system**, following the convention of *Modern Quantum Mechanics* (Sakurai), in which the factor $1/c$ appears explicitly in the magnetic moment. In the International System (SI), as used by Griffiths or Cohen-Tannoudji, the factor $c$ is omitted.

### Magnetic Moment and Spin
The magnetic moment operator of a spin-$1/2$ particle (such as the electron) is related to its spin vector operator $\mathbf{S}$ by the gyromagnetic ratio $\gamma$:

$$\boldsymbol{\mu} = \gamma \mathbf{S} = g \left( \frac{q}{2mc} \right) \mathbf{S}$$

For the electron, the charge is $q = -e$ (with $e > 0$) and the gyromagnetic factor in the Dirac limit is $g \approx 2$. Therefore:

$$\boldsymbol{\mu} = -\left( \frac{e}{mc} \right) \mathbf{S}$$

### Applied Magnetic Field
We choose the coordinate reference frame such that the uniform, static magnetic field points along the $z$-axis:

$$\mathbf{B} = B_0 \hat{\mathbf{z}}$$

### Construction of the Hamiltonian ($H$)
The dipole-field interaction energy (Zeeman effect) is given by:

$$H = -\boldsymbol{\mu} \cdot \mathbf{B} = -\left( -\frac{e}{mc} \mathbf{S} \right) \cdot (B_0 \hat{\mathbf{z}}) = \left( \frac{e B_0}{mc} \right) S_z$$

- **Algebraic justification:** The dot product $\mathbf{S} \cdot \hat{\mathbf{z}}$ selects the $S_z$ component of the spin vector operator.

We define the **Larmor precession angular frequency** $\omega$:

$$\omega \equiv \frac{e B_0}{mc}$$

which allows us to write the Hamiltonian compactly as:

$$H = \omega S_z$$

---

## 2. Eigenstates and Energy Spectrum

Since the Hamiltonian operator $H = \omega S_z$ differs from $S_z$ only by a multiplicative constant, the two operators commute ($[H, S_z] = 0$) and share the same eigenbasis:

- **Eigenbasis:** $\{|+\rangle, |-\rangle\}$, where $|+\rangle \equiv |S_z; +\hbar/2\rangle$ and $|-\rangle \equiv |S_z; -\hbar/2\rangle$.

Applying the eigenvalue equation for $S_z$:

$$H |+\rangle = \omega S_z |+\rangle = \omega \left(+\frac{\hbar}{2}\right) |+\rangle = +\frac{\hbar\omega}{2} |+\rangle \equiv E_+ |+\rangle$$

$$H |-\rangle = \omega S_z |-\rangle = \omega \left(-\frac{\hbar}{2}\right) |-\rangle = -\frac{\hbar\omega}{2} |-\rangle \equiv E_- |-\rangle$$

- **Energy levels:** $E_+ = +\frac{\hbar\omega}{2}$ and $E_- = -\frac{\hbar\omega}{2}$.
- **Energy splitting:** $\Delta E = E_+ - E_- = \hbar\omega$.

---

## 3. Dynamics in the Schrödinger Picture: Evolution of the State Ket

### A. The Time-Evolution Operator
The unitary time-evolution operator $U(t, 0)$ satisfies the Schrödinger equation for operators:

$$i\hbar \frac{\partial}{\partial t} U(t, 0) = H U(t, 0), \quad \text{with } U(0, 0) = \mathbb{I}$$

Since the Hamiltonian **does not depend explicitly on time** ($\partial H / \partial t = 0$), direct integration yields the exponential form:

$$U(t, 0) = \exp\left( -\frac{i H t}{\hbar} \right) = \exp\left( -\frac{i \omega t}{\hbar} S_z \right)$$

> [!tip] Physical Interpretation (Connection to Rotations)
> In quantum mechanics, the finite rotation operator of a state by an angle $\phi$ around the $z$-axis is:
> $$\mathcal{R}_z(\phi) = \exp\left( -\frac{i S_z \phi}{\hbar} \right)$$
> Identifying $\phi = \omega t$, the time-evolution operator acts formally as a rotation in state space around the $z$-axis with angular velocity $\omega$.

### B. Initial State Preparation and Evolution
Suppose that at $t = 0$ the particle is prepared with its spin oriented along the positive $x$-axis, i.e., in the eigenstate $|S_x; +\rangle$:

$$|\psi(0)\rangle = |S_x; +\rangle = \frac{1}{\sqrt{2}} |+\rangle + \frac{1}{\sqrt{2}} |-\rangle$$

The time evolution of the state ket is obtained by applying the linearity of $U(t, 0)$ over the energy eigenbasis:

$$|\psi(t)\rangle = U(t, 0) |\psi(0)\rangle = \frac{1}{\sqrt{2}} U(t, 0)|+\rangle + \frac{1}{\sqrt{2}} U(t, 0)|-\rangle$$

- **Algebraic justification (Taylor series):** By the definition of a function of an operator via series expansion, the action of $U(t, 0)$ on an eigenstate of $H$ replaces the operator with its eigenvalue:
$$e^{-iHt/\hbar}|\pm\rangle = \sum_{n=0}^{\infty} \frac{1}{n!}\left(-\frac{it}{\hbar}\right)^n H^n |\pm\rangle = \sum_{n=0}^{\infty} \frac{1}{n!}\left(-\frac{it}{\hbar}\right)^n E_\pm^n |\pm\rangle = e^{-iE_\pm t/\hbar}|\pm\rangle$$

Applying this result to the state $|\psi(t)\rangle$:

$$|\psi(t)\rangle = \frac{1}{\sqrt{2}} \exp\left(-\frac{i E_+ t}{\hbar}\right) |+\rangle + \frac{1}{\sqrt{2}} \exp\left(-\frac{i E_- t}{\hbar}\right) |-\rangle$$

Substituting $E_\pm = \pm \frac{\hbar\omega}{2}$:

$$|\psi(t)\rangle = \frac{1}{\sqrt{2}} e^{-i\omega t / 2} |+\rangle + \frac{1}{\sqrt{2}} e^{+i\omega t / 2} |-\rangle$$

The magnetic field causes the accumulation of a relative dynamical phase difference of $\Delta \theta = \omega t$ between the *spin-up* and *spin-down* components.

---

## 4. Transition Probabilities (Sakurai, Section 2.1)

From $|\psi(t)\rangle$, we compute the probability of finding the system in the eigenstates $|S_x; +\rangle = \frac{1}{\sqrt{2}}(|+\rangle + |-\rangle)$ or $|S_x; -\rangle = \frac{1}{\sqrt{2}}(|+\rangle - |-\rangle)$ at a later time $t$.

### Probability of measuring $S_x = +\hbar/2$:
$$\langle S_x; + | \psi(t) \rangle = \frac{1}{\sqrt{2}}(\langle + | + \langle - |) \left( \frac{1}{\sqrt{2}} e^{-i\omega t/2} |+\rangle + \frac{1}{\sqrt{2}} e^{+i\omega t/2} |-\rangle \right) = \frac{1}{2}\left( e^{-i\omega t/2} + e^{+i\omega t/2} \right) = \cos\left(\frac{\omega t}{2}\right)$$

$$P(S_x = +\hbar/2; t) = \left|\langle S_x; + | \psi(t) \rangle\right|^2 = \cos^2\left(\frac{\omega t}{2}\right)$$

### Probability of measuring $S_x = -\hbar/2$:
$$\langle S_x; - | \psi(t) \rangle = \frac{1}{\sqrt{2}}(\langle + | - \langle - |) \left( \frac{1}{\sqrt{2}} e^{-i\omega t/2} |+\rangle + \frac{1}{\sqrt{2}} e^{+i\omega t/2} |-\rangle \right) = \frac{1}{2}\left( e^{-i\omega t/2} - e^{+i\omega t/2} \right) = -i\sin\left(\frac{\omega t}{2}\right)$$

$$P(S_x = -\hbar/2; t) = \left|\langle S_x; - | \psi(t) \rangle\right|^2 = \sin^2\left(\frac{\omega t}{2}\right)$$

> [!check] Conservation of Probability
> $P(S_x = +\hbar/2; t) + P(S_x = -\hbar/2; t) = \cos^2(\omega t/2) + \sin^2(\omega t/2) = 1$, confirming the unitarity of $U(t, 0)$.

---

## 5. Expectation Values of Spin Observables

To determine the time trajectory of the vector $\langle \mathbf{S} \rangle_t = (\langle S_x \rangle_t, \langle S_y \rangle_t, \langle S_z \rangle_t)$, we compute the expectation value of each component in the state $|\psi(t)\rangle$, whose corresponding bra is:

$$\langle \psi(t)| = \frac{1}{\sqrt{2}} e^{+i\omega t / 2} \langle+| + \frac{1}{\sqrt{2}} e^{-i\omega t / 2} \langle-|$$

### A. Component $S_z$
Applying $S_z$ to the ket $|\psi(t)\rangle$:

$$S_z |\psi(t)\rangle = \frac{1}{\sqrt{2}} e^{-i\omega t / 2} \left(+\frac{\hbar}{2}\right) |+\rangle + \frac{1}{\sqrt{2}} e^{+i\omega t / 2} \left(-\frac{\hbar}{2}\right) |-\rangle$$

Taking the inner product $\langle S_z \rangle_t = \langle \psi(t) | S_z | \psi(t) \rangle$ and using orthonormality ($\langle + | + \rangle = \langle - | - \rangle = 1$ and $\langle + | - \rangle = \langle - | + \rangle = 0$):

$$\langle S_z \rangle_t = \left( \frac{1}{\sqrt{2}} e^{+i\omega t / 2} \right)\left( \frac{\hbar}{2\sqrt{2}} e^{-i\omega t / 2} \right) + \left( \frac{1}{\sqrt{2}} e^{-i\omega t / 2} \right)\left( -\frac{\hbar}{2\sqrt{2}} e^{+i\omega t / 2} \right)$$

$$\langle S_z \rangle_t = \frac{\hbar}{4} e^{0} - \frac{\hbar}{4} e^{0} = 0$$

- **Physical justification:** $\langle S_z \rangle$ is a constant of motion because $[S_z, H] = 0$.

### B. Component $S_x$
Using the Pauli representation ($\mathbf{S} = \frac{\hbar}{2}\boldsymbol{\sigma}$, with $\sigma_x = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$), the operator $S_x$ acts on the $\{|+\rangle, |-\rangle\}$ basis by flipping the states:

$$S_x |+\rangle = \frac{\hbar}{2} |-\rangle, \quad S_x |-\rangle = \frac{\hbar}{2} |+\rangle$$

Applying $S_x$ to $|\psi(t)\rangle$:

$$S_x |\psi(t)\rangle = \frac{\hbar}{2\sqrt{2}} e^{-i\omega t / 2} |-\rangle + \frac{\hbar}{2\sqrt{2}} e^{+i\omega t / 2} |+\rangle$$

Taking the inner product $\langle \psi(t) | S_x | \psi(t) \rangle$:

$$\langle S_x \rangle_t = \left( \frac{1}{\sqrt{2}} e^{+i\omega t / 2} \langle+| + \frac{1}{\sqrt{2}} e^{-i\omega t / 2} \langle-| \right) \left( \frac{\hbar}{2\sqrt{2}} e^{+i\omega t / 2} |+\rangle + \frac{\hbar}{2\sqrt{2}} e^{-i\omega t / 2} |-\rangle \right)$$

$$\langle S_x \rangle_t = \frac{\hbar}{4} \left( e^{i\omega t} + e^{-i\omega t} \right)$$

Using Euler's formula for the cosine, $\cos(\theta) = \frac{e^{i\theta} + e^{-i\theta}}{2}$:

$$\langle S_x \rangle_t = \frac{\hbar}{2} \cos(\omega t)$$

### C. Component $S_y$
From the Pauli matrix $\sigma_y = \begin{pmatrix} 0 & -i \\ i & 0 \end{pmatrix}$, the operator $S_y$ acts on the basis as:

$$S_y |+\rangle = \frac{i\hbar}{2} |-\rangle, \quad S_y |-\rangle = -\frac{i\hbar}{2} |+\rangle$$

Applying $S_y$ to $|\psi(t)\rangle$:

$$S_y |\psi(t)\rangle = \frac{i\hbar}{2\sqrt{2}} e^{-i\omega t / 2} |-\rangle - \frac{i\hbar}{2\sqrt{2}} e^{+i\omega t / 2} |+\rangle$$

Taking the inner product $\langle \psi(t) | S_y | \psi(t) \rangle$:

$$\langle S_y \rangle_t = \left( \frac{1}{\sqrt{2}} e^{+i\omega t / 2} \langle+| + \frac{1}{\sqrt{2}} e^{-i\omega t / 2} \langle-| \right) \left( -\frac{i\hbar}{2\sqrt{2}} e^{+i\omega t / 2} |+\rangle + \frac{i\hbar}{2\sqrt{2}} e^{-i\omega t / 2} |-\rangle \right)$$

$$\langle S_y \rangle_t = \frac{\hbar}{4} (-i) \left( e^{i\omega t} - e^{-i\omega t} \right) = \frac{\hbar}{4} \frac{1}{i} \left( e^{i\omega t} - e^{-i\omega t} \right)$$

Using Euler's relation for the sine, $\sin(\theta) = \frac{e^{i\theta} - e^{-i\theta}}{2i}$:

$$\langle S_y \rangle_t = \frac{\hbar}{2} \sin(\omega t)$$

---

## 6. Alternative Derivation in the Heisenberg Picture

In the Heisenberg picture, operators evolve in time according to the Heisenberg equation of motion:

$$\frac{d A_H}{dt} = \frac{1}{i\hbar} [A_H, H]$$

With $H = \omega S_z$ and using the fundamental angular momentum commutation relations $[S_i, S_j] = i\hbar \epsilon_{ijk} S_k$:

1. **Evolution of $S_x(t)$:**
   $$\frac{d S_x}{dt} = \frac{1}{i\hbar} [S_x, \omega S_z] = \frac{\omega}{i\hbar} (-i\hbar S_y) = -\omega S_y$$

2. **Evolution of $S_y(t)$:**
   $$\frac{d S_y}{dt} = \frac{1}{i\hbar} [S_y, \omega S_z] = \frac{\omega}{i\hbar} (i\hbar S_x) = +\omega S_x$$

3. **Evolution of $S_z(t)$:**
   $$\frac{d S_z}{dt} = \frac{1}{i\hbar} [S_z, \omega S_z] = 0 \implies S_z(t) = S_z(0)$$

### Solving the Coupled System
Differentiating the equation for $S_x$ once more:

$$\frac{d^2 S_x}{dt^2} = -\omega \frac{d S_y}{dt} = -\omega (\omega S_x) \implies \frac{d^2 S_x}{dt^2} + \omega^2 S_x = 0$$

The general harmonic oscillator solution for the operator is $S_x(t) = A\cos(\omega t) + B\sin(\omega t)$. Determining the constant operators $A$ and $B$ from the initial conditions at $t = 0$:
- $S_x(0) = A$
- $\left.\frac{dS_x}{dt}\right|_{t=0} = \omega B = -\omega S_y(0) \implies B = -S_y(0)$

Therefore:

$$S_x(t) = S_x(0) \cos(\omega t) - S_y(0) \sin(\omega t)$$

$$S_y(t) = S_y(0) \cos(\omega t) + S_x(0) \sin(\omega t)$$

Taking expectation values in the initial state $|\psi(0)\rangle = |S_x; +\rangle$ (where $\langle S_x(0) \rangle = \hbar/2$, $\langle S_y(0) \rangle = 0$, and $\langle S_z(0) \rangle = 0$):

$$\langle S_x(t) \rangle = \frac{\hbar}{2} \cos(\omega t), \quad \langle S_y(t) \rangle = \frac{\hbar}{2} \sin(\omega t), \quad \langle S_z(t) \rangle = 0$$

In vector form, **Ehrenfest's Theorem** manifests itself exactly as the classical Larmor precession equation:

$$\frac{d\langle \mathbf{S} \rangle}{dt} = \gamma \langle \mathbf{S} \rangle \times \mathbf{B}$$

---

## 7. Quantum Asymmetry: Observable Period vs. Ket Period

The quantum evolution of spin $1/2$ exhibits a fundamental periodicity discrepancy between physical observables and the state vector:

1. **Period of Measurable Observables:**
   The functions $\cos(\omega t)$ and $\sin(\omega t)$ repeat over the interval:
   $$\tau_{\text{precession}} = \frac{2\pi}{\omega}$$
   in which the vector $\langle \mathbf{S} \rangle$ completes a $360^\circ$ rotation in the $xy$-plane.

2. **Period of the State Vector $|\psi(t)\rangle$:**
   Substituting $t = \tau_{\text{precession}} = \frac{2\pi}{\omega}$ into the state ket:
   $$|\psi(2\pi/\omega)\rangle = \frac{1}{\sqrt{2}} e^{-i\frac{\omega}{2}\left(\frac{2\pi}{\omega}\right)} |+\rangle + \frac{1}{\sqrt{2}} e^{+i\frac{\omega}{2}\left(\frac{2\pi}{\omega}\right)} |-\rangle = \frac{1}{\sqrt{2}} e^{-i\pi} |+\rangle + \frac{1}{\sqrt{2}} e^{+i\pi} |-\rangle$$
   Since $e^{\pm i\pi} = -1$:
   $$|\psi(2\pi/\omega)\rangle = -\left( \frac{1}{\sqrt{2}} |+\rangle + \frac{1}{\sqrt{2}} |-\rangle \right) = -|\psi(0)\rangle$$

For the ket to return to its original value with a positive sign, the elapsed time must be:

$$\tau_{\text{ket}} = \frac{4\pi}{\omega} = 2 \tau_{\text{precession}}$$

> [!abstract] Physical Conclusion
> A full spatial rotation of $2\pi$ ($360^\circ$) multiplies the ket of any spin-$1/2$ fermion by a phase factor of $-1$. Although unobservable in isolated measurements of $\langle \mathbf{S} \rangle$, this sign generates measurable destructive quantum interference in **neutron interferometry** experiments.

---

## References
- **SAKURAI, J. J.; NAPOLITANO, J.** *Modern Quantum Mechanics*. 3rd ed. Cambridge: Cambridge University Press, 2020. (Ch. 2, Sections 2.1 and 2.2; Ch. 3, Section 3.2).
- **COHEN-TANNOUDJI, C.; DIU, B.; LALOË, F.** *Quantum Mechanics*, Vol. 1. 2nd ed. Weinheim: Wiley-VCH, 2020. (Ch. IV, Section C — Larmor Precession).
- **GRIFFITHS, D. J.; SCHROETER, D. F.** *Introduction to Quantum Mechanics*. 3rd ed. Cambridge: Cambridge University Press, 2018. (Ch. 4, Section 4.4.2 — Electron in a Magnetic Field).