# Erdős #520 Lean status

## Outcome

Erdős #520 is now disproved unconditionally in Lean.  The active headline
theorems are

```lean
erdos520Disproof_unconditional : Erdos520Disproof

erdos520NoPositiveConstant_unconditional : Erdos520NoPositiveConstant
```

in `Erdos/Problem520/Unconditional.lean`.  The first proves almost surely

```text
|sum_{n ≤ N} f(n)| / sqrt(N log log N) → 0.
```

The companion theorem therefore rules out every positive signed limsup
constant at Erdős's normalization.  Neither theorem has a mathematical
premise.

## Former Harper premise: closed

The former endpoint

```lean
erdos520Disproof_of_harper
  (hHarper : HarperRademacherInitialMomentStatement) :
  Erdos520Disproof
```

left Harper's low `2/3` moment estimate as an explicit input.  That input is
now proved internally as

```lean
harperRademacherInitialMomentStatement_unconditional :
  HarperRademacherInitialMomentStatement
```

The proof combines a uniform moving-height estimate for every retained
noncentral shell with a summable shrinking-band decomposition of the central
unit interval, then applies the fully formal Parseval and tail assembly.

The former effective-prime-number-theorem premise has been removed.  A
kernel-checked Selberg-sieve proof of Brun--Titchmarsh is vendored under
`Erdos/Problem520/External`, and
`Erdos/Problem520/CaichBrunTitchmarsh.lean` proves the exact uniform
short-window estimate needed by the Caich schedule.  Thus a zero-premise
kernel theorem now requires formalizing only Harper's published analytic
result.

The strong PNT component inside that Harper argument is no longer a missing
input either.  A minimal port of the kernel-checked `MediumPNT` proof is now
vendored under `Erdos/Problem520/External/PNT`.
`HarperOscillatoryPrime.lean` and `HarperPrimeBlockArithmetic.lean` derive its
two concrete schedule consequences: an explicit uniform oscillatory cosine
sum, and the unconditional eventual bound

```text
1/4 <= sum_{p in scheduled block} 1/p <= 3/2.
```

The sharper asymptotic layer is now also internal.
`HarperPrimeBlockAsymptotic.lean` proves unconditionally that the scheduled
reciprocal mass tends to `log 2`, the cosine mass and tilted bias correction
vanish uniformly on every fixed noncentral frequency window, and hence

```text
harper scheduled diagonal variance -> log(2)/2
```

uniformly there.  It also supplies the fully numerical eventual interval
`1/3 < variance < 3/8` for direct use by the Gaussian/barrier argument.

`HarperPrimeBlockMeanAsymptotic.lean` closes the matching drift interface.
The quadratic block mean and the exact tilted expectation of the true
logarithmic block both converge uniformly to `log 2`; the second-harmonic
correction and cubic Taylor budget are discharged explicitly.  Both means
eventually lie in the numerical interval `1/2 < mean < 1`.

The Gaussian/barrier comparison, vertical discretization, translated-unit
moment iteration, central core, and local-to-global assembly are therefore
all closed in the kernel.

The Harper model, normalization, cutoff, and exponent conversion are audited
in `notes/520/harper_specialization.md`; the active effort to close that last
kernel premise is tracked in `notes/520/harper_kernel_route.md`.  The older
effective-PNT interfaces remain available for backwards compatibility but
are not used by the active headline theorem.

## Proof-specific route: closed

Lean now proves all of the following internally:

- the squarefree Rademacher product model and largest-prime decomposition;
- the concrete smoothing and predictable-quadratic-variation reductions;
- the honestly scaled aligned block schedule, using the uncapped least
  overshoot endpoint;
- Harper-energy schedule arithmetic and the block maximum estimate;
- the corrected literal near-family budget, with scale `D0 = 1200 K`;
- the unconditional Brun--Titchmarsh short-window main estimate, including
  the sharp additive floor loss and uniform polylogarithmic absorption;
- the complete `W/x` residual tail;
- the upper boundary `L2` residual, using only elementary interval width;
- the far-core `L12` residual, using a floor-safe Rankin estimate and
  Mathlib's unconditional Chebyshev prime-counting bound;
- the finite test unions, Markov estimates, summability, and
  Borel--Cantelli steps at the original Caich thresholds;
- stopped concentration and the `1/4 + eta` exponent bookkeeping;
- Lau--Tenenbaum--Wu interpolation, proved internally from the fourth-moment
  mesh argument rather than assumed as a published premise;
- passage from the test mesh to every integer and then to zero LIL.

The final concentration assembly chooses, for each `eta > 0`, an integer
`K` satisfying the critical exponent gap and the moment degree

```lean
selectedCaichAuxiliaryMomentDegree K ltwRootExpDenominator.
```

That single degree simultaneously pays the honest `W/x` finite-test entropy
and the `L2` smoothing-width entropy.  The much stronger Rankin decay closes
`L12` for every fixed degree.

## Source-audit repairs incorporated

The formal route does not copy several problematic literal formulas from
the source draft:

- it uses the reciprocal sign required by the initial-energy event rather
  than the inconsistent positive-power display;
- it uses the negative exponential decay proved in the `L12` argument;
- it omits the spurious extra `T(ell)^(-r)` in the first `W` display;
- it pays the actual `O(K ell log ell)` near-family cardinality instead of a
  coefficient-one budget;
- it avoids capping the final endpoint at `x`, which would invalidate the
  Harper initial-energy comparison.  Overshooting primes contribute zero to
  the original largest-prime sum.

## Trust audit

There are no `sorry`, `admit`, or project-specific axioms in the dependency
chain of the public result.  Targeted `#print axioms` checks for the
unconditional Harper moment, critical upper bound, zero LIL, and
no-positive-constant endpoint all report exactly:

```text
propext, Classical.choice, Quot.sound
```

The complete aggregate build succeeds with 8,551 jobs.

## Verification

```sh
lake build Erdos.Problem520
```

The aggregate #520 target builds successfully.  Unrelated in-progress
#1144 files remain outside this audit.
