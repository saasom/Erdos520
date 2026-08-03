# Erdős #520: unconditional Lean disproof

This repository contains a kernel-checked Lean 4 proof that the law of the
iterated logarithm normalization proposed in Erdős problem #520 is too large
for the squarefree Rademacher random multiplicative function.

## Main result

The public zero-premise endpoints are in
`Erdos/Problem520/Unconditional.lean`:

```lean
theorem erdos520Disproof_unconditional : Erdos520Disproof

theorem erdos520NoPositiveConstant_unconditional :
    Erdos520NoPositiveConstant
```

The first theorem proves almost surely

```text
|sum_{n ≤ N} f(n)| / sqrt(N log log N) → 0.
```

Consequently, no positive limiting LIL constant exists at Erdős's proposed
normalization.

## Verify the proof

After installing the software listed in [REQUIREMENTS.md](REQUIREMENTS.md),
run:

```sh
lake exe cache get
lake build
```

For the public theorem and its explicit axiom audit:

```sh
lake env lean Erdos/Problem520/Unconditional.lean
```

The three public endpoints depend only on Lean's standard foundations:

```text
propext, Classical.choice, Quot.sound
```

There is no `sorry`, `admit`, custom axiom, published-theorem hypothesis, or
external oracle in the dependency chain of the result.

## Repository scope

The repository contains the exact transitive Lean import closure of the
unconditional theorem, rather than the larger working directory in which it
was developed. It includes:

- the Rademacher model and zero-LIL definitions;
- the Harper low-moment proof, including Gaussian comparison, ballot,
  central-band, moving-height, Parseval, and tail arguments;
- the Caich reduction and residual estimates;
- the Lau--Tenenbaum--Wu interpolation;
- the internally verified prime-number and Brun--Titchmarsh inputs;
- the pinned Lean toolchain and complete Lake dependency lock.

Development drafts, generated PDFs, build outputs, unrelated Erdős problems,
and unused historical #520 modules are intentionally absent.

## Navigation

- `Erdos/Problem520/Unconditional.lean`: public premise-free conclusions
- `Erdos/Problem520/HarperUnconditionalInitialMoment.lean`: final Harper
  local-to-global assembly
- `Erdos/Problem520/HarperCentralEconomicalAssembly.lean`: shrinking central
  bands and terminal core
- `Erdos/Problem520/HarperUnconditionalFinalAssembly.lean`: moving-height
  noncentral shells and Parseval assembly
- `notes/520/lean_status.md`: proof and trust-audit summary
- `notes/520/harper_kernel_route.md`: detailed Harper proof route

## Vendored sources

The proof includes minimal vendored import closures for kernel-checked
prime-number and sieve results. Their copyright, license text, upstream
commits, and compatibility changes are recorded under
`Erdos/Problem520/External/` and in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

