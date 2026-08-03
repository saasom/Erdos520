# Harper low-moment specialization for the #520 energy

## Exact match of probabilistic models

Harper's Rademacher random multiplicative function is supported on
squarefree integers and has independent fair signs on primes.  This is the
model in `Erdos/Problem520/Model.lean`: `Omega = ℕ → Bool`, the product
measure `μ`, and `f(omega,n) = ∏_{p|n} ε(omega,p)` for squarefree `n` and
zero otherwise.

## Harper parameters

In Harper's notation,

```text
F_k(s) = ∏_{p ≤ x^(exp(-(k+1)))} (1 + f(p) / p^s)
```

in the Rademacher case.  Set `q = 2/3`, `k = 0`, and, for the desired
integer cutoff `y ≥ 2`, set the real Harper parameter `x = y^e`.  Then

```text
x^(1/e) = y,
log x = e log y,
log log x = 1 + log log y,
```

so Harper's `F_0` is exactly the finite Euler product over the primes at most
`y`.

## From Harper's unit intervals to Caich's full weighted integral

The conclusion proved from Harper's Key Propositions 3 and 4 is, uniformly
for integers `N`, large `x`, `0 ≤ k ≤ floor(log log log x)`, and
`2/3 ≤ q ≤ 1`,

```text
(|N|+1)^(-q/4) E[(∫_{N-1/2}^{N+1/2} |F_k(1/2-k/log x+it)|² dt)^q]
  ≤ C ( (log x/e^k) min(1, 1/((1-q) sqrt(log log x))) )^q.
```

For `q=2/3`, `k=0`, the right side is an absolute constant times
`(log x / sqrt(log log x))^(2/3)`.

Let `A_N` be the unweighted integral on the `N`th unit interval.  On that
interval,

```text
|1/2+it|^(-2) ≤ 8 (|N|+1)^(-2).
```

Since `0 < q < 1`, subadditivity gives

```text
(∫_ℝ |F_0(1/2+it)/(1/2+it)|² dt)^q
  ≤ Σ_N [8 (|N|+1)^(-2) A_N]^q.
```

After expectation and Harper's interval bound, the numerical series is

```text
Σ_N (|N|+1)^(-(2-1/4)q)
  = Σ_N (|N|+1)^(-7/6),
```

which converges.  Therefore

```text
E[(∫_ℝ |F_0(1/2+it)/(1/2+it)|² dt)^(2/3)]
  ≤ C' (log x / sqrt(log log x))^(2/3).
```

Harman/Parseval identifies the weighted integral with
`2π * smoothEnergy(omega,y)`.  Dividing by `log y = (log x)/e` yields

```text
E[harperInitialNormalizedEnergy(y)^(2/3)]
  ≤ C'' / (1 + log log y)^(1/3).
```

At the initial cutoff Caich's damping is exactly one, so this is precisely
the moment of `caichNormalizedEnergy ell K y y`; it is independent of
`ell` and `K` before the schedule is substituted.

## Lean boundary and discharged schedule arithmetic

`Erdos/Problem520/HarperSpecialization.lean` defines
`HarperRademacherInitialMomentBound C Y` as the exact eventual scalar
statement above.  It is a `Prop` interface, not an axiom.  From it Lean proves
the complete conversion to Caich's budget.

For the concrete integer schedule, Lean proves for `ell ≥ 2` that

```text
(ell+1)^K ≤ 1 + log log(integerThinEndpoint B K ell 0),
```

and consequently derives the exact bound

```text
E[I_0^(2/3)] ≤ C / (ell+1)^(K/3).
```

The only deep unformalized part in this module is Harper's low-moment
estimate itself, including the passage through Key Propositions 3 and 4.
The parameter matching, model matching, exponent conversion, and concrete
schedule substitution are no longer hypotheses.

## Citation status

`HarperRademacherInitialMomentStatement` is not a new conjecture and is not
an assumption about the repaired #520 argument.  It is the exact short
corollary above of Harper's peer-reviewed low-moment theorem:

- A. J. Harper, *Moments of random multiplicative functions, I: Low
  moments, better than squareroot cancellation, and critical multiplicative
  chaos*, Forum of Mathematics, Pi 8 (2020), e1,
  <https://doi.org/10.1017/fmp.2019.7>.

Thus it is legitimate to discharge this proposition by citation in an
ordinary mathematical proof.  Its continued appearance as a Lean argument
records only that Harper's deep multiplicative-chaos proof has not itself
been ported into Mathlib.
