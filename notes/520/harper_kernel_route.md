# Zero-premise Harper route for Erdős #520

## Status: closed

The route is complete.  Lean now proves

```lean
harperRademacherInitialMomentStatement_unconditional :
  HarperRademacherInitialMomentStatement
```

and the public terminal module derives the premise-free theorems
`erdos520Disproof_unconditional` and
`erdos520NoPositiveConstant_unconditional`.  The full aggregate target builds,
and all three public endpoint audits contain only `propext`,
`Classical.choice`, and `Quot.sound`.

## Target (achieved)

The former Harper premise was

```lean
HarperRademacherInitialMomentStatement
```

from `Erdos/Problem520/HarperSpecialization.lean`.  Its mathematical content
is the eventual estimate

```text
E[(2π smoothEnergy(y) / log y)^(2/3)]
  ≤ C / (1 + log log y)^(1/3).
```

The parameter matching, conversion to the concrete Caich schedule, and use
of this estimate in the final disproof were already formalized.  The present
route proves the estimate itself, so the endpoint no longer takes it as an
argument.

## Kernel infrastructure now in Lean

`Erdos/Problem520/HarperEulerProduct.lean` defines the real nonnegative
Rademacher density

```text
|prod_{p ≤ y} (1 + epsilon_p p^(-1/2-it))|^2
```

without using complex real powers.  It proves:

- the exact one-prime expansion;
- finite-coordinate measurability and integrability;
- independence of the factors;
- exact expectation
  `E density(y,t) = prod_{p ≤ y} (1 + 1/p)`;
- exact mean one after division by `primeEnergyNormalizer y`.

`Erdos/Problem520/ExactEnergyMartingale.lean` independently proves that
`smoothEnergy / primeEnergyNormalizer` is an exact nonnegative martingale
across arbitrary prime cutoffs.  `HarperWeightedAssembly.lean` proves the
elementary two-sided unit-shell assembly: the Cauchy kernel contributes
`(n+1)^(-2)`, Harper's Rademacher translate loss contributes
`(n+1)^(1/6)` after taking the `2/3` moment, and the remaining
`(n+1)^(-7/6)` series is summable.

These results close the algebraic normalization and the final
local-to-global summation.  They do not contain the critical fractional
moment saving.

`Erdos/Problem520/HarperParseval.lean` now closes the full
Harman--Parseval layer, without premises.  In particular it proves the exact
Fourier transform

```text
integral_R cos(t u)/(1/4+t^2) dt = 2*pi*exp(-|u|/2),
```

expands the finite Euler product as its squarefree Dirichlet polynomial,
identifies the pointwise density with the corresponding double cosine sum,
and proves

```text
integral_R harperEulerDensity(y,omega,t)/(1/4+t^2) dt
  = 2*pi*smoothEnergy(omega,y).
```

`Erdos/Problem520/HarperParsevalAssembly.lean` supplies the concrete bridge
to `HarperWeightedAssembly`.  It defines the actual normalized Euler-density
masses on `[n,n+1)` and `(-(n+1),-n]`, defines the actual two-sided omitted
tail, proves the exact finite interval partition, and proves the pointwise
decomposition

```text
harperInitialNormalizedEnergy(y,omega)
  <= truncatedHarperTwoSidedAssembly(M, actualLocalEnergy, omega)
       + actualTailRemainder(y,M,omega).
```

Thus the Parseval identity, interval bookkeeping, and shell-kernel loss are
no longer conditional inputs.

`Erdos/Problem520/HarperParsevalTail.lean` also closes the explicit omitted
tail, without premises.  It proves joint measurability and integrability of
the Euler density against the Cauchy kernel, applies Fubini to obtain the
exact mean tail from

```text
E density(y,t) = primeEnergyNormalizer(y),
```

uses the formalized explicit Mertens bound and the elementary two-sided
kernel estimate

```text
integral_{|t| >= M} dt/(1/4+t^2) <= 2/M,
```

and applies Jensen at exponent `2/3`.  The resulting concrete tail moment is
at most

```text
(2 * harperExplicitMertensConstant / M)^(2/3).
```

This bound is wired directly into the concrete weighted assembly.  No tail
limit, tail premise, or external analytic citation remains.

`Erdos/Problem520/HarperTiltedLaw.lean` through
`HarperBlockGaussian.lean` now close the finite-product probability layer:
the exact tilted product law, one-prime means and variances, uniform Taylor
bounds, scheduled prime blocks, characteristic functions, cubic accumulation,
and the blockwise Gaussian characteristic approximation are all formalized.

The strong prime-number input is also now internal.  A minimal Lean 4.30 port
of the kernel-checked `MediumPNT` development is vendored under
`Erdos/Problem520/External/PNT`, with its LeanArchitect dependency and exact
upstream provenance recorded beside it.  `HarperOscillatoryPrime.lean` proves
the two Abel-summation identities needed to turn that theorem into an explicit
oscillatory reciprocal-prime estimate.  `HarperPrimeBlockArithmetic.lean`
then specializes the result to the exact schedule.  In particular Lean proves,
without premises, that for every sufficiently late scheduled block and every
ambient cutoff containing it,

```text
1/4 <= sum_{p in block} 1/p <= 3/2,
```

and exposes the corresponding uniform cosine-sum bound on that same subtype
block.  Targeted axiom audits report only `propext`, `Classical.choice`, and
`Quot.sound`.

`HarperPrimeBlockWindow.lean` and `HarperPrimeBlockAsymptotic.lean` now sharpen
that interface to the exact asymptotic constants needed by the barrier step.
An Abel-summation proof from the same strong-PNT theta error gives

```text
sum_{A < p <= A^2} 1/p -> log 2.
```

The oscillatory estimate is uniform with an arbitrary positive tolerance on
each fixed noncentral frequency window, and the tilted variance loss is shown
to be `o(1)` uniformly in the frequency and ambient cutoff.  Consequently,
for every fixed `M` and every `epsilon > 0`, every sufficiently late scheduled
block satisfies

```text
abs(variance(j,t) - log(2)/2) < epsilon
```

simultaneously for `1 <= |t| <= M`.  A numerical corollary exposes the handy
interval `1/3 < variance(j,t) < 3/8`.  These results are unconditional and
their targeted axiom audits again report only `propext`, `Classical.choice`,
and `Quot.sound`.

`HarperPrimeBlockMeanAsymptotic.lean` applies the same sharp prime-mass layer
to the diagonal logarithmic drift.  The `p^(-2)` second-harmonic correction
and the scheduled cubic Taylor remainder are proved to vanish uniformly, so
both the quadratic drift and the exact tilted mean of the true logarithmic
block converge uniformly to `log 2` for `1 <= |t| <= M`.  Concrete corollaries
give `1/2 < mean < 1` for both versions.  These endpoints are also
zero-premise and have the same three standard axioms in their audit.

## Exact published proof chain (closed)

For the one exponent and scale actually used here (`q = 2/3`, `k = 0`), the
faithful kernel proof comprises the following closed layers.

1. **Harman--Parseval (closed).**  `HarperParseval.lean` identifies
   `2π * smoothEnergy y` with the full Cauchy-weighted vertical integral of
   the finite Rademacher Euler product.
2. **Prime-scale increments (closed).**  `HarperPrimeBlocks.lean` and
   `HarperBlockSchedule.lean` provide the exact finite block sums, means,
   variances, disjointness, and doubly-exponential schedule.
3. **Tilted Rademacher law (closed).**  `HarperTiltedLaw.lean` constructs the
   product probability measure and proves the exact change-of-measure and
   independence identities.
4. **Characteristic-function estimates (closed).**
   `HarperCharacteristic.lean`, `HarperCubicTail.lean`, and
   `HarperBlockGaussian.lean` give uniform one-prime Taylor estimates and the
   scheduled block Gaussian characteristic comparison and its propagation
   through the multi-block barrier argument.
5. **Oscillatory prime sums and sharp block variance (closed).**
   `HarperOscillatoryPrime.lean` and `HarperPrimeBlockArithmetic.lean` derive
   the reciprocal-mass and cosine-sum bounds from the vendored strong PNT;
   `HarperPrimeBlockAsymptotic.lean` proves reciprocal mass converges to
   `log 2`, oscillatory mass and tilt loss vanish uniformly, and diagonal
   variance converges uniformly to `log(2)/2`, all with no theorem premise.
   `HarperPrimeBlockMeanAsymptotic.lean` additionally proves the quadratic
   and true logarithmic block means converge uniformly to `log 2`.
6. **Gaussian replacement and ballot estimate (closed).**  The finite
   Gaussian-mixture envelope, positive-log ballot theorem, and actual tilted
   product-law transfer give the required `O((x+1)/sqrt n)` probability
   uniformly on the scheduled variance range.
7. **Vertical discretization (closed).**  The nested meshes, adjacent-point
   control, global slicing, and fixed-cutoff moving-height construction make
   the good event simultaneous over every retained interval.
8. **Good and bad events (closed).**  The positive-log recursion and direct
   exponent iteration implement the Rademacher good/bad decomposition while
   preserving the small central-band volume through the terminal step.
9. **Unit intervals and tails (closed).**
   `HarperParsevalAssembly.lean` instantiates the actual intervals, proves
   their shell comparison, and exposes the exact tail remainder;
   `HarperParsevalTail.lean` proves its explicit vanishing `2/3`-moment bound.
   `HarperUnconditionalFinalAssembly.lean` and
   `HarperCentralEconomicalAssembly.lean` close the translated-unit and
   shrinking-central-band fractional moments.

Only upper-bound material is needed; none of Harper's lower-moment or maxima
arguments is relevant to #520.

## Why the obvious shortcuts did not close the target

The exact mean-one identity and Jensen give only

```text
E[normalizedEnergy^(2/3)] ≤ 1.
```

The required right side tends to zero like `(log log y)^(-1/3)`.  Thus the
formerly missing statement was precisely a quantitative failure of uniform
integrability at critical multiplicative chaos.  Ordinary finite-cube
hypercontractivity, a second-moment estimate, or the martingale identity
alone cannot create this decay.

A sparse-cutoff redesign would need, at minimum, a proof that the normalized
energy tends to zero in `L^(2/3)` (with no rate), followed by a new schedule
selection argument.  Qualitative nonnegative-martingale convergence only
gives existence of a limit; it does not identify that limit as zero.  That
identification is itself a critical-chaos extinction theorem, so the sparse
route does not presently remove the analytic core.

Even granting critical extinction, it would only let one extract arbitrary
moment budgets along a freely chosen subsequence.  The current aligned proof
needs the polynomial budget at its prescribed initial cutoff for every outer
scale.  Skipping outer scales leaves macro intervals uncovered, while moving
the endpoints to an uncontrolled subsequence makes the thin-block count grow
like the logarithmic gap between consecutive endpoints and can destroy the
polynomial entropy bound.  There is also no rescue from a constant
`2/3`-moment bound by retuning the exponents: for arbitrarily small final
`eta`, the summability lower bound on the schedule exponent conflicts with
the stopped-concentration upper bound.  A bypass would therefore need a
quantitative extinction estimate at the aligned cutoffs, or a comparably
quantitative gap-controlled subsequence theorem.

## Practical conclusion

The former published Harper premise has been removed from the Lean theorem.
The algebraic product law, block schedule, characteristic approximation,
reciprocal-prime mass, oscillatory PNT input, Gaussian/barrier comparison,
vertical mesh, Parseval identity, central-band iteration, and global weighted
assembly are all closed.  The public result is now a zero-premise theorem.
