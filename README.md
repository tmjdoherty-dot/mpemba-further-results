# Mpemba effects and anomalous relaxation: further results

Author: Thomas Doherty, with computational and theory assistance from Claude (Anthropic)

None of this has been checked by an expert yet. Each section ends with its status and its relation to the literature. Code and data are available on request.

Notation. a₂(β) is the overlap of the Gibbs start at inverse temperature β with the slowest relaxation mode. A **weak** Mpemba effect is a hotter start with a smaller abs(a₂); a **strong** effect is a zero of a₂ away from the bath. A **measure-independent** Mpemba effect (thermomajorization Mpemba effect [1]) is a reversal of the order between two relaxing states in every monotone distance at once.

Contents
1. Tunnelling: the missing full-state crossing appears when a trap is opened
2. Endless reversals in every distance, at equilibrium: linear Gaussian relaxation
3. Driven cycles reverse their order forever, and what it costs
4. What the measurement resolution does: a driven ring seen in three sectors
5. Quantum relaxation: which dynamics can reverse forever
6. Heating vs cooling: no universal law, and a criterion that predicts the winner
7. Quantum-dot Mpemba effects only inside Coulomb blockade
8. Classical nonlocal energy jumps do not unlock the single-well Mpemba effect
9. Hot starts win the entanglement race under ordinary thermalization

**Common thread of sections 2–5.** Two relaxing states can swap which one is farther from the target in every monotone distance at once, not just once but forever. Such endless measure-independent reversals need an oscillating slowest mode. Driven systems pay for the oscillation in entropy production (section 3, at least ~4 kT per visible reversal); a reversible part of the dynamics provides it for free, even at equilibrium (velocity in section 2, a coherent commutator part in section 5). A symmetry removes it in every case: a uniform ring, a rotationally symmetric trap, phase covariance, modular covariance.

---

## 1. Tunnelling: the missing full-state crossing appears when a trap is opened

Hayakawa & Takada [14] study thermal starts in a double well whose wavefunction leaks out through absorbing layers (no-jump evolution, normalized conditional state). They find Mpemba crossings in a spectral measure but none in the trace distance of the full state to the quasi-stationary state, and call the effect specifically spectral.

- **Why there is no crossing.** At late times the normalized state relaxes through two channels: a coherence c₀₁ between the two slowest resonances, decaying at half their rate difference, and the population ratio c₁₁/c₀₀, decaying at the full difference. Reflection symmetry forces c₀₁ = 0, and c₁₁/c₀₀ grows with temperature in every geometry computed, so the hotter start stays farther. Their absence of a crossing is a parity selection rule.
- **First-order rule.** If the two lowest states are mixed by a Hermitian change of the potential (amplitude a_H) and by the loss (a_A), then c₀₁/c₀₀ ≈ a_H(1 − r) + a_A(1 + r), with r = e^{−ΔE/T}. Hermitian mixing makes coherence in proportion to the population difference, which shrinks as the start gets hotter; absorptive mixing makes it in proportion to the population sum. The hottest start ends closer than the coldest iff |a_H + a_A| > 2|a_A|. In [14] the thermal state belongs to the same Hermitian Hamiltonian that drives the dynamics (a_H = 0), so cold starts win at first order even when parity is broken.
- **Opening a trap.** Prepare the thermal state in [14]'s well with hard walls, then at t = 0 replace the right wall by a finite barrier onto free space (a weak absorber far away only removes outgoing flux). Hot starts overtake cold ones in 16 of 17 trapping geometries, with losses as weak as Γ₀/ΔE ≈ 10⁻⁵. Largest effect: a start at T = 2ΔE, initially 1.8× farther, overtakes one at T = 0.05ΔE after 3.3 relaxation times, at trace distance 4%. A 16-fold change in absorber strength or a doubled free region moves the crossing by less than 10%.
- **How large.** An opaque barrier acts as a hard wall moved out by the penetration depth δ = ħ/√(2m(V_b − E₀)). The wall-variation formula then gives the Hermitian mixing in closed form, |a_H| = δ|ψ₀′ψ₁′|/(2ΔE) at the wall (4δ/3L for a box), which matches the numerics to 0–4% for opaque barriers in the well of [14]. It does not depend on the leak rate: penetration into the barrier creates the coherence, and the loss only sets the time scale. The opening has to be where the low states have weight: in deeper wells (α = 1–10) released just outside the well, hot starts overtake in 10 of 10 geometries (trace distance up to 5% at the crossing); released at the box edge, where the states barely reach, the mixing and the effect vanish.
- **Strong absorbers.** With the absorber of [14] on one side only (or a small tilt), crossings also appear, but only for strong absorbers (η ≥ 20), where the mixing is non-perturbative. A late-time criterion, hot overtakes iff |c₀₁/c₀₀| is smaller for the hot start, matches 2424 of 2435 temperature pairs.
- **Experiment.** One-sided release from a trap, the usual way tunnelling decay is measured (cold atoms in an optical trap lowered on one side), with the conditional state reconstructed from the atoms that remain.

Status: numerical, with convergence checks in grid size, basis size, absorber strength and length; the first-order rule is derived. Literature: full-state crossings under one-sided release were not found.

## 2. Endless reversals in every distance, at equilibrium: linear Gaussian relaxation

Multiple Mpemba crossings in damped oscillators are known for individual distances [17–19]; Yoshii & Takada [17] build an envelope energy precisely to exclude "crossings caused merely by oscillation phase", and Aharony Shapira et al. [18] study underdamped dynamics with canonical starts.

- **One number decides every distance.** Under linear (Ornstein–Uhlenbeck) dynamics with Gaussian noise, a start that is a displaced copy of the stationary Gaussian, N(m₀, Σ), stays one: N(m(t), Σ) with m(t) = e^{At}m₀. Equal-covariance Gaussians are totally ordered: N(m₁, Σ) is farther from N(0, Σ) than N(m₂, Σ) in every f-divergence, and in the thermomajorization order, iff the Mahalanobis length |m₁|_{Σ⁻¹} exceeds |m₂|_{Σ⁻¹} (e.g. KL = |m|²/2, TV = 2Φ(|m|/2) − 1).
- **Equilibrium oscillator.** For an underdamped particle in a harmonic trap at one temperature, |m|²_{Σ⁻¹} = 2E/T, where E is the mechanical energy of the mean motion. Friction removes energy only while the mean moves, so a release at rest and a release from the centre lose energy in interleaved steps and swap order in every f-divergence twice per period, forever. The "phase crossings" set aside in [17] are, for thermal noise, measure-independent Mpemba reversals.
- **Numbers.** Release at rest vs from the centre with a higher energy (farther in every divergence): at γ/ω = 0.1 the order reverses 60 times while the distance is above 1% of its initial value (88 above 0.1%), for an energy excess up to 10%; at γ/ω = 0.3, 20 times for up to 30%; overdamped (real spectrum), once. Weak damping gives many reversals with a nearly equal start, stronger damping fewer with a farther one.
- **Detailed balance is not enough.** The rule "detailed balance gives a real spectrum, so only finitely many reversals" holds for jump processes and overdamped dynamics. With time-odd variables (velocity), an equilibrium system reverses its measure-independent order forever.
- **Symmetry.** An overdamped particle in a trap with a rotational (curl) force: in an isotropic trap there is no reversal (rotational symmetry); in an anisotropic trap there are 2–6 visible reversals for a 5% farther start.
- **In the two-mode model of [20].** With their parameters and displaced copies of the steady state released into either mode, quantum relative entropy and fidelity [21] both reverse 58 times (14 visible) for nearly equal releases, but they disagree on the order 21% of the time, and for slightly unequal releases one reverses and the other does not: the quantum displacement family is not totally ordered. The perfectly nonreciprocal channel of [20] sits at an exceptional point and removes the oscillation.
- **Limit.** The total order needs exactly Gaussian states. A Brusselator chemical master equation near its Hopf bifurcation (small volume) shows no full-order reversal: non-Gaussian tails make the states incomparable.
- **Experiment.** A levitated nanoparticle or a trapped particle in gas at weak damping, released twice with nearly equal energy (displaced at rest, kicked from the centre); position and velocity histograms.

Status: exact for linear Gaussian dynamics; the quantum part is numerical. Literature: not found (two searches).

## 3. Driven cycles reverse their order forever, and what it costs

The thermomajorization Mpemba effect [1] is defined for relaxation to a Gibbs state, with detailed balance. Here the target is the nonequilibrium steady state (NESS) π of a driven cycle, as in a molecular motor or a colloid pushed around a ring.

- **Order.** p₁ ⪰ p₂ means the Lorenz curve of (p₁, π) lies above that of (p₂, π) (relative majorization). For probability vectors this holds iff every f-divergence D_f(p‖π) is at least as large for p₁ (KL, χ², total variation, all Rényi divergences).
- **Result.** Two distributions relaxing in the same driven cycle can swap which one is farther in every f-divergence, twice per oscillation period, forever. Three-state example (forward rates 3, 1, 2; backward rates 0.3, 0.5, 0.1): the order alternates for every period computed, exactly periodically from t = 0, because a three-state chain has a single complex pair of relaxation modes.
- **When it cannot happen.** With detailed balance the spectrum is real and the order eventually freezes. A uniform driven ring (equal rates on every link) also never reverses: its cyclic symmetry plays the role that phase covariance plays in section 5. Every asymmetric three-state chain with oscillating relaxation that was tested allows it (26/26).
- **Natural protocol.** Rings with Arrhenius rates over barriers and a driving force F per cycle (local detailed balance); two thermal starts prepared with the drive off, then relaxed with the drive on. Such hot/cold pairs swap order forever in 65 of 81 oscillating three-state rings; the less common order can hold for up to 44% of each period.
- **Visibility.** For an n-state generator the oscillation is bounded, ω/γ ≤ cot(π/n), so a three-state cycle loses a factor of at least ≈ 230 in distance between reversals: only one or two are measurable. Larger rings do better. In 480 rings (n = 3–6, F = 10–40 kT per cycle), up to three reversals occur while the total-variation distance is still above 1% of its initial value, and up to four above 0.1%; three-state rings never exceed two. Checked in exact arithmetic: a six-site ring with F = 28 kT, thermal starts at β = 13.4 and 20 relaxing at β = 1, reverses its order in every f-divergence at γt = 1.57, 3.25, 4.75, 6.47, 7.98, … while the distance is 24%, 3.3%, 1.0%, 0.13%, 0.04% of the initial one.
- **Experiment.** A colloid in a six-well ring trap with a constant torque, prepared in two thermal states: site occupations from about 10⁴–10⁵ trajectories resolve the 1% level, i.e. three measure-independent reversals.
- **What it costs.** For a single-cycle generator with n states and cycle affinity F, Kolchinsky, Ohga & Ito [15] prove ω/γ ≤ tanh(F/2n) cot(π/n) for the slowest oscillating mode (≤ F/2π for a driven diffusion on a ring). Late-time reversals come about twice per period while the distance decays, so the number above a fraction ε of the initial distance is at most about 2 + (ω/γ) ln(1/ε)/π: at least ~4 kT of driving per visible reversal at the 1% level. All 468 rings above obey this; their oscillation ratio sits at a median 91% of the bound.
- **Quantum heat conductor.** Two exchange-coupled spins, each with its own bath at a different temperature, carry a heat current around their four-level cycle. In about 0.1% of random parameter sets their relaxation oscillates, and Gibbs starts then swap their full order (one or two visible reversals). With equal temperatures this never happens.

Status: numerical, with exact-arithmetic checks of the examples. Literature: oscillatory crossings of single distances in non-equilibrium Markov chains are known [2]; reversals in every f-divergence at once, and the symmetry obstruction, were not found.

## 4. What the measurement resolution does: a driven ring seen in three sectors

- **Setup.** A colloid on a ring with a periodic potential and a constant torque (work F per turn), released from different angles. A continuous ring escapes the n-state bound on oscillation: |Im λ₂/Re λ₂| reaches 12–22 at F = 80–160 kT, close to the F/2π limit of [15].
- **Full resolution.** Despite strong oscillation, the full distributions show at most one or two reversals of the measure-independent order: late-time deviations at different phases have nearly the same shape, so one start stays ahead.
- **Three sectors.** Recording only which third of the ring the particle is in, the sector occupations of two releases reverse their order in every f-divergence 4, 14, 30 and 41 times above the 1% level at F = 20, 40, 80, 160 kT (up to 62 above 0.1%), converged in grid size, time resolution and sector placement. With four to twelve sectors: zero or one. Two sectors are excluded on purpose: with two outcomes every divergence is a function of one number.
- **Why this is not a contradiction.** Coarse-graining shrinks each distance but does not preserve the order between two states: at t = 0 one release is farther in TV, χ², KL and Hellinger at full resolution and nearer in all four after binning.
- **Count.** About one reversal per sector boundary crossed by the rotating density: N ≈ (3/2π)(ω/γ) ln(1/ε): 5, 12, 26, 48 at F = 20, 40, 80, 160 kT, against 4, 14, 30, 41 observed.
- **Reading.** Whether a measure-independent Mpemba reversal is seen depends on the resolution of the measurement. The ordered windows are short (2–8% of the time), so the readout needs time resolution finer than ~2% of a turn.

Status: numerical.

## 5. Quantum relaxation: which dynamics can reverse forever

Chatterjee, Takada & Hayakawa [3] found that observables of a driven qubit can cross many times while the relative entropy crossed only once, and asked whether this is generic because the relative entropy is monotone.

- **Single distances.** It is not generic. In their model and protocol the relative entropies of two copies can cross infinitely often (example: d = 0.9988, Γ = 3.8581, initial drives 5.8809 and 0.2276: 9 crossings within 30 relaxation times, continuing; 60-digit arithmetic). Trace, Bures and Hilbert–Schmidt distances do the same. About 2% of random pairs show it, which makes it easy to miss. Endless single-distance crossings in a qubit were reported independently in a PT-symmetric model [4].
- **Every contractive distance at once.** For qubits the channel order relative to σ is fixed by two max-relative entropies (Buscemi & Gour [5]). In Bloch coordinates, with δ = r − r_σ, s₀ = |r_σ|, c = 1 − s₀² and ℓ± = [√(δ∥² + c|δ⊥|²) ± s₀δ∥]/c, ρ₁ ⪰ ρ₂ iff ℓ₊(δ₁) ≥ min(ℓ₊(δ₂), 1) and ℓ₋(δ₁) ≥ ℓ₋(δ₂). This reads as the causal order of 1+1-dimensional Minkowski space, with the trace distance as proper time and the direction of the deviation as rapidity.
- **If and only if.** At late times both copies trace the same slow eigen-ellipse with amplitudes A₁, A₂ and a phase lag. Their order in every contractive distance alternates forever iff ln(A₁/A₂) lies in an explicit window set by the ellipse; a model admits such pairs iff a margin computed from the slowest mode is positive.
- **Consequences.** Phase-covariant (Davies, secular) dynamics never does it: the ellipse is a circle. If the slow plane is perpendicular to r_σ, the order becomes the trace-distance order and alternates whenever the ellipse is not a circle. A tilt does not forbid it: 137 of 207 random qubit Lindbladians with oscillating relaxation admit such pairs.
- **Models.** The unbiased spin–boson model at weak coupling (Bloch–Redfield) admits it, through its non-secular terms; an explicit pair swaps order in every contractive distance every quarter period. The driven two-level atom of [3] does not at zero temperature, and does with a thermal bath. Endless measure-independent reversals are therefore a signature of non-secular relaxation.
- **Side result.** The late-time formula for the relative entropy in Summer et al. [6], Eq. (C14), omits a cross term oscillating at twice the mode frequency. It vanishes for phase-covariant maps (all examples there) but not in general.
- **Which quantum detailed balance forbids it.** Standard quantum detailed balance (SQDB: the generator minus its KMS dual is a commutator, L − L′ = 2i[K, ·]) is equivalent to zero entropy production [16]. Qubit generators sampled from this class (9000 per class, each checked for invariance and for the SQDB condition):
  - K = 0 (fully self-adjoint, the detailed-balance notion used for quantum Gibbs samplers): the spectrum is real, no oscillation, no reversals.
  - GNS / Davies (covariant under the modular group): oscillate in 6566 of 9000 cases, endless reversals in none.
  - Generic SQDB with K ≠ 0: oscillate in 3248 of 9000, endless reversals admissible in 3068 of those (94%).
  Zero entropy production does not forbid endless measure-independent reversals; they need the commutator part without modular covariance.

Status: the qubit order is a known theorem [5]; the late-time if-and-only-if is derived, and the examples are checked in 50–80-digit arithmetic. Related: finitely many reversals across the Petz-divergence family [7].

## 6. Heating vs cooling: no universal law, and a criterion that predicts the winner

The claim "heating is faster than cooling" (Lapolla & Godec 2020; Ibáñez et al., Nat. Phys. 2024) was shown for smooth traps. Discrete systems (Van Vu & Hasegawa 2021) and anharmonic wells (Meibohm et al. 2021) are known to allow either outcome.

- **Mirror rule.** E → −E, β → −β swaps heating and cooling exactly, so no universal "heating is faster" law can hold for bounded spectra.
- **Late-time criterion.** For thermodynamically equidistant starts, heating wins at late times iff g_dyn > ⅔ g_stat, where g_stat is the skewness of the energy at the bath and g_dyn the same ratio with the slow mode. It matches the observed winner in 14 795 of 14 825 tests.
- **From equilibrium fluctuations.** g_dyn is the late-time limit of the equilibrium correlation ⟨e(0)² e(t)⟩/(σ⟨e(0)e(t)⟩), so the winner can be read off without any quench.
- **Ising ferromagnets cool faster.** For the Glauber ring, √N g_stat = 2 sinh βJ and √N g_dyn = −4 cosh βJ (derived from independent bonds), so a long ring cools faster at every positive temperature in the late-time, small-quench criterion. Exact races on rings of 10 and 12 spins show cooling faster at all times.
- **Reversal at the critical point.** With the same criterion, 2D Ising, 3D Ising and the 2D 3-state Potts model cool faster above T_c and heat faster below, with the switch approaching T_c as the lattice grows.
- **Exact races in 2D.** On 4×4 and 3×6 Glauber tori (exact dynamics, thermodynamically equidistant pairs at positive temperatures, 1–90% of the reachable distance), cooling is faster at every time for every pair at βJ ≤ 0.30 (4×4) or 0.35 (3×6), and heating is faster at every time at βJ ≥ 0.40 (4×4) or 0.44 (3×6); in between there is a narrow band with one or two crossings. The switch sits just on the hot side of β_c = 0.4407.
- **Hard walls** can turn a harmonic trap from heating-faster to cooling-faster.

Status: the mirror rule and the criterion are derived; the critical-point reversal is confirmed by exact full-time races on small 2D lattices and rests on the criterion (Monte Carlo) for larger ones.

## 7. Quantum-dot Mpemba effects only inside Coulomb blockade

Model: the Anderson dot of Chatterjee, Takada & Hayakawa [8], sequential tunnelling.

- **The hidden spin mode.** The slowest mode is usually the spin imbalance, which spin-symmetric states cannot excite (1497 of 1786 parameter sets). This explains why a₂ = 0 in [8].
- What remains is a three-state chain in particle number, 0 ↔ 1 ↔ 2.
- **Chemical-potential quenches of an equilibrium dot never give a Mpemba effect** (proof; 0 of 1786).
- **Temperature quenches give one if and only if the dot is in Coulomb blockade**, ε₀ < μ < ε₀ + U: 240 of 240 inside the window, 0 of 1546 outside. The "only if" is proved.
- **Bias quenches** through the equilibrium state give a strong zero in 26% of random dots.
- **Robustness to co-tunnelling.** The second-order pair process 0 ↔ 2, computed with the regularised golden rule, has a rate of about 0.05 Γ²/T. It never creates the effect outside the window, and inside it leaves the effect intact in 99% of random dots for Γ ≤ 0.1 T (89% at Γ = 0.3 T); it only matters at Γ ~ T, where the sequential description fails anyway.
- **Zeeman field.** In any Zeeman field the spin mode becomes visible and the late-time rule flips to a weak effect outside blockade; the zero-field effect inside blockade dominates for t ≲ ln(1/B)/(λ₃ − λ₂).
- **No oscillations with ordinary leads.** Under any bias, Zeeman field or lead polarization, the mean occupations ⟨n↑⟩, ⟨n↓⟩ obey closed linear equations whose cross-couplings have the same sign (each spin makes the other harder to add), so the relaxation spectrum is real and the endless reversals of section 3 cannot occur (0 complex spectra in 1.6 million random dots). Energy-filtered leads, one feeding the middle and one the outer transition energies, turn the dot into a spin ratchet 0 → ↓ → 2 → ↑ → 0 with oscillating relaxation.

Status: proofs for the μ-quench and "only if" parts; the rest is numerical.

## 8. Classical nonlocal energy jumps do not unlock the single-well Mpemba effect

Liu et al. [9] attribute the classical absence of the Mpemba effect in single wells to the locality of energy diffusion, and its appearance under quantization to direct transitions between distant energy levels. The classical comparison assumes a diffusive (Gaussian) bath.

- **Test.** A particle in a 1D well weakly coupled to a dilute gas of mass ratio μ (Rayleigh gas, elastic collisions, detailed balance). For μ ≳ 1 a single collision can stop the particle, a direct jump from high to low energy.
- **Result.** No Mpemba effect at any μ from 0.1 to 10, in harmonic, quartic, and the Morse-type and tanh² wells of [9], at bath temperatures 0.1–1. Apparent dips in an early discretised version shrank with refinement and are absent with the exact kernel.
- **Reading.** Locality of energy exchange is not what protects the classical constraint: collisions that jump across the whole energy range leave it intact. In the harmonic well the protection is monotonicity of the kernel (see below); in the plateau wells it holds even without that. A buffer-gas experiment with heavy or light gas should show no single-well effect either way.
- **Link to the no-Mpemba theorem.** This is the setting of the no-Mpemba theorem of Ohga, Hayakawa & Ito [13]: a Markov process with a monotone coupling in energy order, started from ordered states, has no Mpemba effect. Energy diffusion is the special case where the coupling is built from adjacent moves only. [9] attributes the classical constraint to locality and does not cite [13]; in the harmonic well the gas-collision bath separates the two conditions (nonlocal, still monotone, still no effect). Nonadjacent transitions alone do not unlock the effect on the quantum side either: in [9]'s Fig. 2 the s = 2 bath has a direct 3 → 0 rate of 0.81 times the adjacent 3 → 2 rate, and a₂ stays monotone. Breaking monotonicity is necessary for the effect; it is not sufficient.
- **Monotonicity checked in the continuum.** For the harmonic well the orbit-averaged collision kernel reduces to a one-dimensional integral with a closed-form inner part. Massey's conditions for stochastic monotonicity (the rate of jumps above any level rises with the starting energy below it, the rate of jumps below any level falls with the starting energy above it) hold to numerical precision for mass ratios 0.05–30 and gas temperatures 0.3–3, with detailed balance satisfied to 10⁻¹⁰. For equal masses the downward rate is exactly independent of the starting energy.
- **The wells of [9].** In the Morse-type and tanh² wells of [9] the kernel is *not* monotone: just above the plateau the particle spends most of its time far out and slow, so the rate of large upward kicks drops by up to a factor of three as the energy crosses the plateau. The theorem therefore does not apply. A direct test from the exact kernel still finds no effect at mass ratios 0.1–10 and bath temperatures 0.1–1: the slow mode stays monotone in energy and its overlap with Gibbs starts grows steadily with the start temperature (e.g. 0.29, 0.48, 0.64, 0.76, 0.83 at 1.2, 1.5, 2, 3, 5 times the bath temperature), at three grid resolutions. What protects these wells is weaker than monotonicity of the kernel and is not yet identified.
- **Equal masses.** Near μ = 1 there is no isolated slow mode: the slowest rates form a continuum starting at the collision rate of a particle at rest, √(2T/πμ). Direct relaxation races show no crossing there either.

Status: numerical (continuum kernel, high precision), with exact pieces for equal masses. Open: an analytic proof for the harmonic well, and the mechanism that keeps the slow mode monotone in the plateau wells.

## 9. Hot starts win the entanglement race under ordinary thermalization

The entanglement Mpemba effect of Bao & Liu [10] (a less entangled state overtakes a more entangled one under the same open-system dynamics) is realized there with an engineered reservoir whose fast and slow pumps act on orthogonal initial supports. Here the reservoir is an ordinary thermal bath on each spin, and the only knob is the initial temperature.

- **Model.** Two spins with Heisenberg exchange J in a field B = J + g: the ground state |↓↓⟩ is a product state and the singlet lies g above it. Each spin has its own bath (coupling σˣ, Davies generator, spectral density S(ω) ∝ ω^s), and the starts are Gibbs states at β_i.
- **Shelf.** The only downhill channel out of the singlet has Bohr frequency g, so its rate scales as S(g) ∝ g^s. Hot starts feed the singlet from |↑↑⟩ much faster than it drains. A flat spectrum (s = 0) gives no effect; Ohmic (s = 1) a weak one; phonon-like (s = 3) a singlet that lives for 10³–10⁴ inverse couplings.
- **Result.** The maximally mixed start (T = ∞, no entanglement) overtakes the *most* entangled positive-temperature Gibbs state in 38 of 45 settings (s = 1–3, g = 0.05–0.8, β_b = 3–30), with the same outcome in concurrence and negativity. All exceptions are Ohmic. When the bath is cold enough that the equilibrium state is separable, a separable start still passes through concurrence 0.3–0.4.
- **Polarized starts.** A fully polarized product state |↑↑⟩ (spins against the field, e.g. after a field reversal) does better still, up to concurrence 0.87 and normalized negativity 0.75. The peak is the branching ratio of its first decay, S(2J+g)/[S(2J+g) + S(J+g)]: predicted 0.871, 0.848, 0.775, observed 0.870, 0.828, 0.762 in three settings.
- **Reading.** The usual Mpemba logic is reversed: the slow mode carries the resource, so a large slow-mode overlap helps. Entanglement thresholds above every thermal value are reachable only from hot or polarized starts, with no engineering.
- **Beyond the secular approximation.** The small splitting g does not limit the secular approximation: transitions that could convert populations into coherences differ in frequency by at least J. A Bloch–Redfield calculation (non-secular terms kept) reproduces the result: same 38 of 45 settings at weak coupling, 39 of 45 when the fastest decay rate is about 0.8 J, 31 of 45 at the edge of the Redfield regime.
- **Platform.** An exchange-coupled spin pair with a phonon bath, for example two electrons in a double quantum dot near the S–T₋ crossing.

Status: numerical; the generator was cross-checked against an independent implementation and against Bloch–Redfield dynamics. Literature: transient entanglement from separable starts through a slowly decaying antisymmetric state is known for collective spontaneous emission [11]; the engineered-dissipation entanglement Mpemba effects of [10, 12] use no thermal starts. Not found: the thermal-start comparison, and a shelf set by independent baths and the spectral density.

---

## References

1. T. Van Vu, H. Hayakawa, "Thermomajorization Mpemba effect", Phys. Rev. Lett. 134, 107101 (2025), arXiv:2410.06686.
2. A. Biswas, A. Pal, "Mpemba effect on nonequilibrium active Markov chains", Phys. Rev. E 111, 054136 (2025), arXiv:2403.17547.
3. A. K. Chatterjee, S. Takada, H. Hayakawa, "Multiple quantum Mpemba effect: exceptional points and oscillations", Phys. Rev. A 110, 022213 (2024), arXiv:2311.01347.
4. W. Ma, J. Liu, "Quantum Mpemba effect in parity-time symmetric systems", Phys. Rev. B 112, 214310 (2025), arXiv:2508.17575.
5. F. Buscemi, G. Gour, "Quantum relative Lorenz curves", Phys. Rev. A 95, 012110 (2017), arXiv:1607.05735.
6. A. Summer et al., "Resource-theoretical unification of Mpemba effects: classical and quantum", Phys. Rev. X 16, 011065 (2026), arXiv:2507.16976.
7. D. S. P. Salazar, "Divergence geometry of quantum multi-Mpemba effects", arXiv:2609.20320.
8. A. K. Chatterjee, S. Takada, H. Hayakawa, "Quantum Mpemba effect in a quantum dot with reservoirs", Phys. Rev. Lett. 131, 080402 (2023), arXiv:2304.02411.
9. Y. Liu, T. Van Vu, F. van Wijland, H. Hayakawa, "Quantization breaks classical Mpemba constraints", arXiv:2611.15349.
10. R. Bao, Y. Liu, "Entanglement Mpemba effect", arXiv:2608.07465.
11. Z. Ficek, R. Tanaś, "Entanglement induced by spontaneous emission in spatially extended two-atom systems", arXiv:quant-ph/0302124.
12. S. M. Benjadi, R. Egger, I. Gornyi, A. Nava, "Exponential speedup of entanglement generation by quantum Mpemba effects", arXiv:2608.05935.
13. N. Ohga, H. Hayakawa, S. Ito, "Microscopic theory of Mpemba effects and a no-Mpemba theorem for monotone many-body systems", arXiv:2410.06623.
14. H. Hayakawa, S. Takada, "Quantum tunneling Mpemba effect", arXiv:2607.03845.
15. A. Kolchinsky, N. Ohga, S. Ito, "Cycle affinity and winding localize eigenvalues of Markov generators", arXiv:2605.15884.
16. X.-H. Tong, K. Yoshimura, T. Van Vu, N. Ohga, "Interplay between standard quantum detailed balance and thermodynamically consistent entropy production", arXiv:2512.06707.
17. K. Yoshii, S. Takada, "Vibrational Mpemba relaxation in a linear damped elastic system", arXiv:2609.31268.
18. S. Aharony Shapira, G. Chen, M. Vucelja, O. Raz, "Extending the Mpemba effect to the underdamped realm", arXiv:2607.11797.
19. S. He, "Diagnostic-dependent lasting Mpemba effect in a parametrically driven oscillator", arXiv:2610.36663.
20. X. Zhang, Y. Ma, Y. Liu, N. A. Khan, C. Huang et al., "Nonreciprocal relaxation acceleration", arXiv:2607.13989.
21. L. Banchi, S. L. Braunstein, S. Pirandola, "Quantum fidelity for arbitrary Gaussian states", Phys. Rev. Lett. 115, 260501 (2015).
