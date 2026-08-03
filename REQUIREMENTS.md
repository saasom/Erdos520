# Verification requirements

This is a pure Lean 4 project. It has no Python, Node.js, or system-library
package requirements.

## Required software

- Git
- Elan, the Lean toolchain manager
- Internet access for the initial Mathlib checkout and cache download

The exact compiler is pinned in `lean-toolchain`:

```text
leanprover/lean4:v4.30.0-rc2
```

The direct Lean dependency is Mathlib `v4.30.0-rc2`. Its resolved commit and
all inherited package revisions are pinned in `lake-manifest.json`.

## Recommended resources

The first setup downloads Mathlib and its compiled cache. Allow several
gigabytes of free disk space. Building the project-specific proof modules is
CPU-intensive but requires no external theorem prover.

## Install Lean and verify

Install Elan using the instructions at <https://lean-lang.org/lean4/doc/setup.html>,
then run from the repository root:

```sh
lake exe cache get
lake build
lake env lean Erdos/Problem520/Unconditional.lean
```

The last command prints the axiom dependencies of the three public endpoints.
The expected list is exactly:

```text
propext, Classical.choice, Quot.sound
```

`Classical.choice`, `propext`, and quotient soundness are standard Lean
foundations; there is no problem-specific axiom or unproved analytic premise.

