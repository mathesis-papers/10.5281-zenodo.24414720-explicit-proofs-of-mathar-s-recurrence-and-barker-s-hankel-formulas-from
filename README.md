# Explicit proofs of Mathar's recurrence and Barker's Hankel formulas from Mathar's and Cigler's theorems

**Authors:** Haobo Ma, Wenlin Zhang

Using Mathar's inverse-root theorem (2021, Theorem 2 and Example 4) and Cigler's determinant theorem (2002 volume, Theorem 2), we give explicit proofs of Mathar's three-term conjecture in OEIS A128057, revision 11, FORMULA (2 December 2014), by coefficient pairing, and Barker's empirical Hankel generating function in OEIS A128056, revision 5, FORMULA (27 June 2013), by a block determinant, respectively. The A128057 recurrence holds for every n >= 2. A polynomial identity gives the corresponding three-term recurrence for (u+v*x)/sqrt(1+c*x^2) with arbitrary rational parameters. The same determinant argument proves Barker's quotient generating function, gives the unsigned and shifted Hankel transforms, and corrects related sign, parity and indexing statements.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.24414721](https://doi.org/10.5281/zenodo.24414721)
- Concept DOI: [https://doi.org/10.5281/zenodo.24414720](https://doi.org/10.5281/zenodo.24414720)
- License: CC-BY-4.0
- Version: 2
- Mathesis record: [mathar-square-root-quotient-recurrence](https://mathesis-omega-research.apps.chrono-ai.fun/papers/mathar-square-root-quotient-recurrence?version=2)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Explicit proofs of Mathar's recurrence and Barker's Hankel formulas from Mathar's and Cigler's theorems. Mathesis, version 2. https://doi.org/10.5281/zenodo.24414721

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/2f8421f6b90d37b4815b887f6c60987553831b20/D5/S1/Recurrence/Algebraic/MatharA128057ThreeTermRecurrence.lean) | No public receipt |
| Corollary (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/2f8421f6b90d37b4815b887f6c60987553831b20/D5/S1/Recurrence/Algebraic/MatharA128057ThreeTermRecurrence.lean) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/2f8421f6b90d37b4815b887f6c60987553831b20/D5/S1/Recurrence/Algebraic/MatharA128057ThreeTermRecurrence.lean) | No public receipt |
| Lemma (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/2f8421f6b90d37b4815b887f6c60987553831b20/D5/S1/Recurrence/Algebraic/MatharA128057ThreeTermRecurrence.lean) | No public receipt |
| Theorem (s5) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/2f8421f6b90d37b4815b887f6c60987553831b20/D5/S1/Recurrence/Algebraic/MatharA128057ThreeTermRecurrence.lean) | No public receipt |
| Corollary (s6) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/2f8421f6b90d37b4815b887f6c60987553831b20/D5/S1/Recurrence/Algebraic/MatharA128057ThreeTermRecurrence.lean) | No public receipt |
| Corollary (s7) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/2f8421f6b90d37b4815b887f6c60987553831b20/D5/S1/Recurrence/Algebraic/MatharA128057ThreeTermRecurrence.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
