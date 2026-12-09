# Mpemba effects and anomalous relaxation: further results

Author: Thomas Doherty, with computational and theory assistance from Claude (Anthropic)

None of this has been checked by an expert yet. Each section ends with its status and its relation to the literature. Code and data are available on request.

Notation. a₂(β) is the overlap of the Gibbs start at inverse temperature β with the slowest relaxation mode. A **weak** Mpemba effect is a hotter start with a smaller abs(a₂); a **strong** effect is a zero of a₂ away from the bath. A **measure-independent** Mpemba effect (thermomajorization Mpemba effect [1]) is a reversal of the order between two relaxing states in every monotone distance at once.

Contents
1. Driven cycles reverse their measure-independent order forever
2. A qubit can do the same, and phase covariance is what forbids it
3. Heating vs cooling: no universal law, and a criterion that predicts the winner
4. Quantum-dot Mpemba effects only inside Coulomb blockade
5. Classical nonlocal energy jumps do not unlock the single-well Mpemba effect
6. Kovacs memory: the hump can go the wrong way

---

## 1. Driven cycles reverse their measure-independent order forever

The thermomajorization Mpemba effect [1] is defined for relaxation to a Gibbs state, with detailed balance. Here the target is the nonequilibrium steady state (NESS) π of a driven cycle, as in a molecular motor or a colloid pushed around a ring.

- **Order.** p₁ ⪰ p₂ means the Lorenz curve of (p₁, π) lies above that of (p₂, π) (relative majorization). For probability vectors this holds iff every f-divergence D_f(p‖π) is at least as large for p₁ (KL, χ², total variation, all Rényi divergences).
- **Result.** Two distributions relaxing in the same driven cycle can swap which one is farther in every f-divergence, twice per oscillation period, forever. Three-state example (forward rates 3, 1, 2; backward rates 0.3, 0.5, 0.1): the order alternates for every period computed, exactly periodically from t = 0, because a three-state chain has a single complex pair of relaxation modes.
- **When it cannot happen.** With detailed balance the spectrum is real and the order eventually freezes. A uniform driven ring (equal rates on every link) also never reverses: its cyclic symmetry plays the role that phase covariance plays in section 2. Every asymmetric three-state chain with oscillating relaxation that was tested allows it (26/26).
- **Natural protocol.** Rings with Arrhenius rates over barriers and a driving force F per cycle (local detailed balance); two thermal starts prepared with the drive off, then relaxed with the drive on. Such hot/cold pairs swap order forever in 65 of 81 oscillating three-state rings; the less common order can hold for up to 44% of each period.
- **Visibility.** For an n-state generator the oscillation is bounded, ω/γ ≤ cot(π/n), so a three-state cycle loses a factor of at least ≈ 230 in distance between reversals: only one or two are measurable. Larger rings do better. In 480 rings (n = 3–6, F = 10–40 kT per cycle), up to three reversals occur while the total-variation distance is still above 1% of its initial value, and up to four above 0.1%; three-state rings never exceed two. Checked in exact arithmetic: a six-site ring with F = 28 kT, thermal starts at β = 13.4 and 20 relaxing at β = 1, reverses its order in every f-divergence at γt = 1.57, 3.25, 4.75, 6.47, 7.98, … while the distance is 24%, 3.3%, 1.0%, 0.13%, 0.04% of the initial one.
- **Experiment.** A colloid in a six-well ring trap with a constant torque, prepared in two thermal states: site occupations from about 10⁴–10⁵ trajectories resolve the 1% level, i.e. three measure-independent reversals.

Status: numerical, with exact-arithmetic checks of the examples. Literature: oscillatory crossings of single distances in non-equilibrium Markov chains are known [2]; reversals in every f-divergence at once, and the symmetry obstruction, were not found.

## 2. A qubit can do the same, and phase covariance is what forbids it

Chatterjee, Takada & Hayakawa [3] found that observables of a driven qubit can cross many times while the relative entropy crossed only once, and asked whether this is generic because the relative entropy is monotone.

- **Single distances.** It is not generic. In their model and protocol the relative entropies of two copies can cross infinitely often (example: d = 0.9988, Γ = 3.8581, initial drives 5.8809 and 0.2276: 9 crossings within 30 relaxation times, continuing; 60-digit arithmetic). Trace, Bures and Hilbert–Schmidt distances do the same. About 2% of random pairs show it, which makes it easy to miss. Endless single-distance crossings in a qubit were reported independently in a PT-symmetric model [4].
- **Every contractive distance at once.** For qubits the channel order relative to σ is fixed by two max-relative entropies (Buscemi & Gour [5]). In Bloch coordinates, with δ = r − r_σ, s₀ = |r_σ|, c = 1 − s₀² and ℓ± = [√(δ∥² + c|δ⊥|²) ± s₀δ∥]/c, ρ₁ ⪰ ρ₂ iff ℓ₊(δ₁) ≥ min(ℓ₊(δ₂), 1) and ℓ₋(δ₁) ≥ ℓ₋(δ₂). This reads as the causal order of 1+1-dimensional Minkowski space, with the trace distance as proper time and the direction of the deviation as rapidity.
- **If and only if.** At late times both copies trace the same slow eigen-ellipse with amplitudes A₁, A₂ and a phase lag. Their order in every contractive distance alternates forever iff ln(A₁/A₂) lies in an explicit window set by the ellipse; a model admits such pairs iff a margin computed from the slowest mode is positive.
- **Consequences.** Phase-covariant (Davies, secular) dynamics never does it: the ellipse is a circle. If the slow plane is perpendicular to r_σ, the order becomes the trace-distance order and alternates whenever the ellipse is not a circle. A tilt does not forbid it: 137 of 207 random qubit Lindbladians with oscillating relaxation admit such pairs.
- **Models.** The unbiased spin–boson model at weak coupling (Bloch–Redfield) admits it, through its non-secular terms; an explicit pair swaps order in every contractive distance every quarter period. The driven two-level atom of [3] does not at zero temperature, and does with a thermal bath. Endless measure-independent reversals are therefore a signature of non-secular relaxation.
- **Side result.** The late-time formula for the relative entropy in Summer et al. [6], Eq. (C14), omits a cross term oscillating at twice the mode frequency. It vanishes for phase-covariant maps (all examples there) but not in general.

Status: the qubit order is a known theorem [5]; the late-time if-and-only-if is derived, and the examples are checked in 50–80-digit arithmetic. Related: finitely many reversals across the Petz-divergence family [7].

## 3. Heating vs cooling: no universal law, and a criterion that predicts the winner

The claim "heating is faster than cooling" (Lapolla & Godec 2020; Ibáñez et al., Nat. Phys. 2024) was shown for smooth traps. Discrete systems (Van Vu & Hasegawa 2021) and anharmonic wells (Meibohm et al. 2021) are known to allow either outcome.

- **Mirror rule.** E → −E, β → −β swaps heating and cooling exactly, so no universal "heating is faster" law can hold for bounded spectra.
- **Late-time criterion.** For thermodynamically equidistant starts, heating wins at late times iff g_dyn > ⅔ g_stat, where g_stat is the skewness of the energy at the bath and g_dyn the same ratio with the slow mode. It matches the observed winner in 14 795 of 14 825 tests.
- **From equilibrium fluctuations.** g_dyn is the late-time limit of the equilibrium correlation ⟨e(0)² e(t)⟩/(σ⟨e(0)e(t)⟩), so the winner can be read off without any quench.
- **Ising ferromagnets cool faster.** For the Glauber ring, √N g_stat = 2 sinh βJ and √N g_dyn = −4 cosh βJ (derived from independent bonds), so a long ring cools faster at every positive temperature in the late-time, small-quench criterion. Exact races on rings of 10 and 12 spins show cooling faster at all times.
- **Reversal at the critical point.** With the same criterion, 2D Ising, 3D Ising and the 2D 3-state Potts model cool faster above T_c and heat faster below, with the switch approaching T_c as the lattice grows.
- **Hard walls** can turn a harmonic trap from heating-faster to cooling-faster.

Status: the mirror rule and the criterion are derived; the critical-point reversal rests on the late-time criterion, and direct races on 2D lattices are still being checked.

## 4. Quantum-dot Mpemba effects only inside Coulomb blockade

Model: the Anderson dot of Chatterjee, Takada & Hayakawa [8], sequential tunnelling.

- **The hidden spin mode.** The slowest mode is usually the spin imbalance, which spin-symmetric states cannot excite (1497 of 1786 parameter sets). This explains why a₂ = 0 in [8].
- What remains is a three-state chain in particle number, 0 ↔ 1 ↔ 2.
- **Chemical-potential quenches of an equilibrium dot never give a Mpemba effect** (proof; 0 of 1786).
- **Temperature quenches give one if and only if the dot is in Coulomb blockade**, ε₀ < μ < ε₀ + U: 240 of 240 inside the window, 0 of 1546 outside. The "only if" is proved.
- **Bias quenches** through the equilibrium state give a strong zero in 26% of random dots.
- **Robustness.** A direct 0 ↔ 2 (pair co-tunnelling) rate with a bounded energy dependence never creates the effect outside the window, but removes it inside once it exceeds a few percent of the tunnelling rate: the window rule needs Γ ≪ U. In any Zeeman field the spin mode becomes visible and the late-time rule flips to a weak effect outside blockade; the zero-field effect inside blockade dominates for t ≲ ln(1/B)/(λ₃ − λ₂).

Status: proofs for the μ-quench and "only if" parts; the rest is numerical.

## 5. Classical nonlocal energy jumps do not unlock the single-well Mpemba effect

Liu et al. [9] attribute the classical absence of the Mpemba effect in single wells to the locality of energy diffusion, and its appearance under quantization to direct transitions between distant energy levels. The classical comparison assumes a diffusive (Gaussian) bath.

- **Test.** A particle in a 1D well weakly coupled to a dilute gas of mass ratio μ (Rayleigh gas, elastic collisions, detailed balance). For μ ≳ 1 a single collision can stop the particle, a direct jump from high to low energy.
- **Result.** No Mpemba effect at any μ from 0.1 to 10 (harmonic and quartic wells). The only apparent dip (quartic well, μ = 1) shrinks from 0.9% to 0.3% as the discretisation is refined, together with the detailed-balance residual.
- **Reading.** The collision kernel is nonlocal but stochastically monotone in energy, and a monotone generator gives a monotone slow mode. What protects the classical constraint is monotonicity, not locality; quantization breaks monotonicity. A buffer-gas experiment with heavy or light gas should show no single-well effect either way.

Status: numerical; monotonicity of the kernel is not proved, and the Morse and tanh² wells of [9] were not resolved near dissociation.

## 6. Kovacs memory: the hump can go the wrong way

- **Detailed balance does not guarantee a normal hump.** Linear response guarantees one for small jumps (Prados & Brey); for large jumps at positive temperature the hump can have the wrong sign.
- **Textbook example.** A nearest-neighbour three-level ladder, E = (0, 0.8618, 1), Glauber rates with prefactors (1.9646, 4.6462), standard cooling protocol β₀ = 0.1 → β₁ = 10 → β₂ = 0.3: the hump lies on the wrong side with depth 3.55% of the jump (50-digit arithmetic).
- **How often.** On random ladders (adjacent transitions only), wrong-way humps above 0.1% of the jump occur in about 1–1.5% of cooling protocols under each of three rate rules; on complete graphs they occur mostly in heating protocols, up to 15% of the jump. Local energy diffusion therefore does not protect the hump.
- **For three levels the sign of the hump is the sign of the slow-mode overlap at the switch time** (exact).

Status: numerical, with the three-level sign as an exact statement.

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
