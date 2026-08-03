# Erdős Problem #520 — resolved in the negative in Lean 4

This repository contains a premise-free, kernel-checked Lean 4 proof that the
answer to [Erdős Problem #520](https://www.erdosproblems.com/520) is **no**.
For the squarefree Rademacher random multiplicative function, Erdős's proposed
law-of-the-iterated-logarithm normalization is too large: the normalized
partial sums converge almost surely to zero.

## The problem

Independently assign a fair sign `f(p) ∈ {−1, 1}` to every prime `p`. Extend
these signs multiplicatively to squarefree integers and set `f(n) = 0` when
`n` is not squarefree. Writing

```text
M_f(N) = Σ_{n ≤ N} f(n),
```

Erdős asked whether there is a constant `c > 0` such that, almost surely,

```text
limsup_{N → ∞} M_f(N) / sqrt(N log log N) = c.
```

## The result

Lean proves the stronger quantitative upper bound: for every `η > 0`, almost
surely there is a constant `C ≥ 0` such that, for all sufficiently large `N`,

```text
|M_f(N)| ≤ C sqrt(N) (log log N)^(1/4 + η).
```

This is the theorem
[`criticalUpperBound_unconditional`](Erdos/Problem520/Unconditional.lean).
Taking, for example, `η = 1/8` makes the exponent `3/8 < 1/2`. Dividing by
Erdős's scale therefore gives

```text
|M_f(N)| / sqrt(N log log N) → 0
```

almost surely. In particular, the signed limsup is zero and cannot equal a
positive constant.

The public zero-premise endpoints are:

```lean
theorem criticalUpperBound_unconditional :
    CriticalUpperBound μ partialSum

theorem erdos520Disproof_unconditional :
    Erdos520Disproof

theorem erdos520NoPositiveConstant_unconditional :
    Erdos520NoPositiveConstant
```

The result disproves the normalization in Problem #520. It does not claim a
matching lower bound or determine the exact almost-sure envelope at a smaller
normalization.

## Audit the statement first

A proof checker verifies formal statements, so the definitions are deliberately
easy to locate:

- [`Model.lean`](Erdos/Problem520/Model.lean) constructs the product probability
  space, proves independence of the fair signs, defines the squarefree-supported
  multiplicative function `f`, and defines `partialSum`.
- [`Basic.lean`](Erdos/Problem520/Basic.lean) defines the `1/4 + η` critical
  scale, Erdős's LIL scale, `CriticalUpperBound`, `ZeroLIL`, and
  `NoPositiveLILConstant`. It also proves deterministically that the critical
  upper bound implies the zero-LIL conclusion.
- [`Final.lean`](Erdos/Problem520/Final.lean) identifies the problem-specific
  propositions `Erdos520Disproof` and `Erdos520NoPositiveConstant` with those
  probability-theoretic statements.
- [`Unconditional.lean`](Erdos/Problem520/Unconditional.lean) closes every
  remaining input and exposes the three public theorems above without premises.

The formal partial sum is exactly

```lean
partialSum omega N = ∑ k ∈ Finset.range N, f omega (k + 1)
```

so it runs from `1` through `N`, matching the stated problem.

## Trust audit

The three public endpoints depend only on Lean's standard foundations:

```text
propext, Classical.choice, Quot.sound
```

There is no `sorry`, `admit`, project-specific axiom, assumed published-theorem
hypothesis, or external oracle in their dependency chain. The analytic inputs
used by the endpoint are proved in Lean, either in this development, in
Mathlib, or in the vendored kernel-checked source closures described below.

To reproduce the audit, elaborate the endpoint file:

```sh
lake env lean Erdos/Problem520/Unconditional.lean
```

The file ends with targeted `#print axioms` commands for all three public
theorems.

## Verify the proof

The project is pinned to Lean and Mathlib `v4.30.0-rc2`; all resolved package
revisions are fixed in `lake-manifest.json`. After installing the tools listed
in [REQUIREMENTS.md](REQUIREMENTS.md), run:

```sh
lake exe cache get
lake build
lake env lean Erdos/Problem520/Unconditional.lean
```

A clean verification build of this repository completes 8,547 jobs. Linter
warnings do not affect kernel checking; the build must finish successfully and
the final command must report exactly the three standard axioms listed above.

## Proof architecture

The formal proof closes the full chain from the random model to the
all-integer almost-sure bound:

1. **Harper low moment.** Euler-product normalization, tilted product laws,
   Gaussian and ballot comparison, central and moving-height barriers,
   Parseval, tail control, and local-to-global assembly prove the required
   low `2/3` moment estimate.
2. **Prime inputs.** Kernel-checked prime-number-theorem and Selberg-sieve
   developments supply the scheduled prime-block asymptotics and the uniform
   Brun–Titchmarsh estimate.
3. **Caich reduction.** Largest-prime decomposition, smoothing, residual
   estimates, finite test unions, concentration, and Borel–Cantelli yield the
   `1/4 + η` bound on the selected test mesh.
4. **Lau–Tenenbaum–Wu interpolation.** A formal fourth-moment mesh argument
   passes from the test points to every integer.
5. **Deterministic endpoint.** The `1/4 + η` estimate implies convergence to
   zero at Erdős's `sqrt(N log log N)` scale.

The names describe the mathematical ancestry of the route. No theorem from
the literature is inserted as an unproved premise of the public result.

## Repository scope

This is the exact transitive Lean import closure of the unconditional theorem,
not the larger workspace in which it was developed. It contains 233 Lean
modules together with the pinned toolchain, dependency lock, provenance, and
verification notes.

Development drafts, generated documents, build products, unrelated Erdős
problems, and unused historical #520 modules are intentionally absent.

## Navigation

- [`Unconditional.lean`](Erdos/Problem520/Unconditional.lean): premise-free
  public conclusions and axiom audits
- [`HarperUnconditionalInitialMoment.lean`](Erdos/Problem520/HarperUnconditionalInitialMoment.lean):
  final Harper local-to-global assembly
- [`HarperCentralEconomicalAssembly.lean`](Erdos/Problem520/HarperCentralEconomicalAssembly.lean):
  shrinking central bands and terminal core
- [`HarperUnconditionalFinalAssembly.lean`](Erdos/Problem520/HarperUnconditionalFinalAssembly.lean):
  moving-height noncentral shells and Parseval assembly
- [`lean_status.md`](notes/520/lean_status.md): proof and trust-audit summary
- [`harper_kernel_route.md`](notes/520/harper_kernel_route.md): detailed Harper
  proof route

## Vendored sources

Minimal vendored import closures for the prime-number and sieve results live
under [`Erdos/Problem520/External/`](Erdos/Problem520/External/). Their
upstream commits, copyright notices, licenses, and compatibility changes are
recorded there and in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
