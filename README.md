# Mpemba effects beyond infinite temperature: further results

Author: Thomas Doherty, with computational and Theory assistance from Claude (Anthropic)

Further results building on [mpemba-negative-temperature](https://github.com/tmjdoherty-dot/mpemba-negative-temperature) ([`classical/`](https://github.com/tmjdoherty-dot/mpemba-negative-temperature/blob/main/classical/README.md) and [`no_mpemba_theorems/`](https://github.com/tmjdoherty-dot/mpemba-negative-temperature/blob/main/no_mpemba_theorems/README.md)).

Every section follows the same idea. When the energy is bounded, the Gibbs family continues through T = ±∞ into negative temperature (inverted populations), and these starts behave differently from positive-temperature ones. Notation: a₂(β) is the overlap of the Gibbs start at inverse temperature β with the slowest relaxation mode. A **weak** Mpemba effect is a hotter start with a smaller abs(a₂); a **strong** effect is a zero of a₂ away from the bath.

None of this has been checked by an expert yet. Each section ends with its status. Code and data are available on request.

---

## Beyond infinite temperature: unlocking forbidden Mpemba effects

Rigorous no-Mpemba theorems (Liu, Vu, Chétrite, van Wijland & Hayakawa, arXiv:2606.03445; Ohga, Hayakawa & Ito, arXiv:2410.06623) forbid the effect at every positive temperature. They can break at negative temperature.

- **On a total order the exclusion survives every real temperature.** Covers symmetric single wells, birth–death ladders and mean-field spins.
- **On a partial order it can break.** A ferromagnet's Gibbs state at T < 0 is an antiferromagnet's, so the FKG property the proofs need fails.
- **Strong-field Ising and the cooperative 2D Brownian well:** weak effects appear at T < 0 in 17% and 10% of random instances, against 0% at every positive temperature.
- **The strong effect stays forbidden at every real temperature** inside that class (proof).
- **Mechanism:** screening, plus an edge of the class where T = −0 looks like T = ∞, which forces a turning point.

Status: proofs plus numerics; full write-up and code in [`no_mpemba_theorems/`](https://github.com/tmjdoherty-dot/mpemba-negative-temperature/blob/main/no_mpemba_theorems/README.md).

## How far the no-Mpemba theorems reach

- **A reduction theorem.** If every up-set of states is "colder than average" along the hot side, no weak or strong effect is possible. No FKG inequality is needed.
- **The subset condition** Σ_{i∈K} h_i ≥ Σ_{i<j∈K} J_ij. Proved necessary and sufficient at T = ∞ for every N; conjectured sufficient at finite temperature, with no violation found up to N = 12.
- **Three levels are enough.** A middle level on top gives no effect at any positive temperature and a strong zero at negative temperature, in closed form.
- **Ridges are forbidden at T > 0 and open at T < 0.** This holds in 1D traps, 2D wells, disks and balls. In a ball a strong negative-temperature zero start begins 9× farther away in KL and still arrives 13× sooner than the best positive-temperature start.
- **Field quenches can never give a Mpemba effect in a ferromagnet at positive temperature** (proof: a field change tilts the state by the magnetisation, which is increasing).
- **The protected cone.** For a ferromagnet, every combined temperature-and-field quench with abs(d(βh)) ≥ abs(dβ) · max_i Σ_j J_ij is Mpemba-free. This contains the field-quench result and Ohga's class as special cases (proof; 0 effects on 2696 test lines inside the cone).
- **Field quenches beyond infinite temperature.** In ferromagnets relaxing at a negative-temperature bath, field quenches give a strong zero in 472 of 1080 random systems, against 0 of 1080 at positive temperature. By the mirror E → −E this is the antiferromagnet case, so the mechanism is familiar; the reading is new.
- **Pumping toward inversion:** an intermediate positive start temperature can skip the slowest channel when relaxing toward an inverted or pumped steady state.

Status: proofs for the reduction, the T = ∞ subset theorem, the three-level model, the field-quench result and the cone; the rest is numerical.

## The Mpemba effect past infinite temperature

- **Sign rule.** a₂(β)·Z(β) is an exponential sum, so its real zeros are bounded by the sign changes of the energy-resolved slow mode. An odd number of zeros lies at β < 0 exactly when the slow mode has different signs on the top state and in total (checked on 96 000 random chains).
- **Hidden negative-temperature zeros are common.** 11–39% of random chains have a strong zero at T < 0, against 2–8% at positive T.
- **The wall model of arXiv:2604.01543** has a strong negative-temperature zero in 97% of the geometries where the far wall on the deep side is the highest point. Its positive-temperature weak effect is the Rolle shadow of that zero (167/167).
- **Phase diagrams are moving zeros.** In the antiferromagnetic Ising model, one zero enters through T = −0 and slides through T = ∞ and the bath.
- **In complex β**, Mpemba zeros interlace with Fisher zeros and pinch the real axis together at the Néel transition.

Status: numerical, with the sign rule as a proved bound; full write-up and code in [`classical/`](https://github.com/tmjdoherty-dot/mpemba-negative-temperature/blob/main/classical/README.md).

## Quantum-dot Mpemba effects from three-level theory

Model: the Anderson dot of Chatterjee, Takada & Hayakawa (PRL 131, 080402), sequential tunnelling.

- **The hidden spin mode.** The slowest mode is usually the spin imbalance, which spin-symmetric states cannot excite (1497 of 1786 parameter sets). This explains why a₂ = 0 in that paper.
- **What remains is a three-state chain in particle number**, 0 ↔ 1 ↔ 2.
- **Chemical-potential quenches of an equilibrium dot never give a Mpemba effect** (proof; 0 of 1786).
- **Temperature quenches give one if and only if the dot is in Coulomb blockade**, ε₀ < μ < ε₀ + U: 240 of 240 inside the window, 0 of 1546 outside. The "only if" is proved.
- **Bias quenches through the equilibrium state** give a strong zero in 26% of random dots (9% with symmetric leads, 45% with asymmetric).

Status: proofs for the μ-quench and "only if" parts; the rest is numerical.

## Kovacs memory beyond infinite temperature

- **The hump can run backwards with detailed balance.** Linear response guarantees a normal hump; for large jumps at positive temperature the hump can have the wrong sign.
- **Explicit cooling example, confirmed in 50-digit arithmetic:**
  - E = (0, 0.103528, 1);
  - rates k_ij e^{−β(E_j − E_i)/2} with k₁₂ = 7.96357, k₁₃ = 0.115722, k₂₃ = 1.172846;
  - β₀ = 0.3, β₁ = 10, β₂ = 1;
  - the hump lies entirely on the wrong side, depth 1.4% of the jump.
- **How often:** in random 3–6-level systems 4–5% of large-jump protocols have a wrong-way part above 0.1% of the jump, under three different rate rules. Heating-type protocols give up to 10%.
- **For three levels the sign of the hump is the sign of the slow-mode overlap at the switch time** (exact).
- **Inverted starts:** in uniform spin ladders and small Ising rings, no wrong-way hump appears at T > 0, while starts beyond a threshold inversion reverse the hump completely.

Status: numerical, with the three-level sign as an exact statement.

## Batteries beyond infinite temperature: charging and discharging

A charged finite-level battery in a Gibbs state is a negative-temperature state. Ergotropy vanishes at a finite time, when the populations become passive.

- **Theorem.** In a battery whose levels form a chain with energy increasing along it, a more charged battery never goes flat first, and a hotter passive start never begins charging later. Birth–death dynamics preserves likelihood-ratio order (total positivity).
- **Checks:** 0 violations of either statement in 1080 + 1080 runs on random chains with random rates.
- **On general level graphs both orders fail.**
  - A battery with 20% more charge goes flat at least 20% sooner in 8–20% of random systems.
  - A hotter start begins charging more than 2× later in 36–63%.
- **Charging from an inverted bath:** starting colder than T = ∞ shortens charging by more than 2× in 5–16% of random systems.

Status: the theorem has a proof; the rest is numerical. Novelty of the theorem not yet confirmed.

## Heating vs cooling beyond infinite temperature

The claim "heating is faster than cooling" (Lapolla & Godec 2020; Ibáñez et al., Nat. Phys. 2024) was shown for smooth traps. Discrete systems (Van Vu & Hasegawa 2021) and anharmonic wells (Meibohm et al. 2021) are known to allow either outcome.

- **The mirror rule.** E → −E, β → −β swaps heating and cooling exactly, so no universal "heating is faster" law can hold for bounded spectra. At negative temperature the roles swap.
- **A late-time criterion.** For thermodynamically equidistant starts, heating wins at late times iff g_dyn > ⅔ g_stat, where g_stat is the skewness of the energy at the bath and g_dyn the same ratio with the slow mode. It matches the observed winner in 14 795 of 14 825 tests.
- **The criterion from equilibrium fluctuations.** g_dyn is the late-time limit of the equilibrium three-point correlation ⟨e(0)² e(t)⟩/(σ⟨e(0)e(t)⟩), so the winner can be read off without any quench.
- **Ising ferromagnets cool faster.** For the Glauber ring, √N g_stat = 2 sinh βJ and √N g_dyn = −4 cosh βJ (derived from independent bonds), so a long ring cools faster at every positive temperature in the late-time, small-quench criterion. Exact races on rings of 10 and 12 spins show cooling faster at all times.
- **Reversal near the critical point.** With the same criterion, 2D Ising, 3D Ising and 2D 3-state Potts cool faster above T_c and heat faster below, with the switch approaching T_c as the lattice grows.
- **Hard walls** can turn a harmonic trap from heating-faster to cooling-faster.

Status: the mirror rule and criterion are derived; the critical-point reversal rests on the late-time criterion only, and direct races on 2D lattices are still being checked. The wall result is also under recheck.

## The thermomajorization Mpemba effect beyond infinite temperature

Thermomajorization (Van Vu & Hayakawa, PRL 134, 107101) asks that the hotter start be closer to equilibrium in every monotone distance at once.

- **Lemma.** If two starts overlap the slow mode with the same sign and the farther one overlaps less, the farther one wins in every monotone measure at late times (Jensen). A strong zero wins against any start.
- **Checks:**
  - same-sign pairs in random systems: 62 323 of 62 323 win in every measure;
  - opposite-sign pairs: 40% do.
- **Consequence for negative temperature.** Inside Ohga's monotone class, where every positive-temperature effect is forbidden, the weak effects at T < 0 all have same-sign pairs. They therefore hold in every monotone measure at late times (12 841 of 12 841 pairs).
- **Typical time:** the measure-independent crossing comes at about 2.7/(λ₃ − λ₂), a sample median over about 200 systems.

Status: the lemma has a short proof, and may follow from Result 3 of Van Vu & Hayakawa; the rest is numerical.
