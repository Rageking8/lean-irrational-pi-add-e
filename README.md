# Lean irrational π + e

A single-file Lean proof that π + e is irrational, with Mathlib as its only
dependency, adapted from
[OpenAI's math repository](https://github.com/openai/math).

OpenAI's Lean development proves something much stronger: the full
[Schanuel conjecture over ℂ](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/lean/docs/382.md).
In particular, π and e are algebraically independent, meaning they satisfy no
nonzero polynomial equation with rational coefficients. The irrationality of π +
e is a much weaker consequence, and it is the only result this repository is
concerned with. We therefore keep only the parts of the original development
needed to prove it.

## Proof statement

This is the theorem being proved, where `Real.exp 1` is e. Here `sorry` stands
in for the full proof in [`irrational_pi_add_e.lean`](irrational_pi_add_e.lean):

```lean4
theorem irrational_pi_add_e : Irrational (Real.pi + Real.exp 1) := by
  sorry
```

## Getting started

With [`elan`](https://github.com/leanprover/elan) installed, run the following
from the repository root:

```sh
lake exe cache get
lake build --wfail
```

The first command downloads the prebuilt Mathlib cache, and the second compiles
the proof. The `--wfail` flag makes the build fail on any warning. `elan`
installs the required Lean toolchain automatically.

On a low- to mid-range laptop, the build takes about 35 minutes, with peak
memory usage of about 12 GB. We recommend a machine with at least 16 GB.

## Style

Lines must not exceed 80 characters, except for URLs that cannot be wrapped. For
the Lean proof, the Mathlib linter warns about any line over this limit, and
`--wfail` turns those warnings into build failures.

## AI disclosure

The proof was produced entirely by AI, with a human directing and reviewing the
work.
