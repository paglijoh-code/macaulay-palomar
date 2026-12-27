# MacAulay's conjecture on the groups of iterated run-length decoding

This is a Lean 4 proof of a conjecture of N. MacAulay on the finite groups that come from the Kolakoski
sequence, and of a theorem on their closures.

Take two letters `p`, `q` with `p + q` odd. Iterated run-length decoding makes every input word act on the
words of length `n`. These permutations form a finite group `K_n`. MacAulay (arXiv:2605.14234) defined a
group `J_n` that contains `K_n` by a recursion, computed its order, and conjectured `K_n = J_n`. The first
theorem proves the conjecture for all `n`. The second says that on the infinite binary tree the closures of
these groups are the same for all such `p`, `q`, up to conjugation.

## What is proved

`Challenge.lean` states fifteen theorems. `Solution.lean` proves them. All names are in the namespace
`MacaulayGroups`. Unless the table says otherwise, `p` and `q` are natural numbers with `p + q` odd.

| Declaration | Statement | In the paper |
| --- | --- | --- |
| `K_eq_J` | `K_n = J_n` for every `n`. | Theorem 2 |
| `card_K` | `K_n` has the order `2^⌈(2^n + 3n)/6⌉` for `n ≥ 1`. | Theorem 2 |
| `Delta_hom` | `Δ_n` is a homomorphism from `J_n` onto the dihedral group of order `2^(⌊n/2⌋ + 1)`. | Theorem 1(a), due to MacAulay |
| `card_J_succ`, `card_J` | The recursion for the order of `J_n`, and the order. | Theorem 1(c), due to MacAulay |
| `stabiliser_iff` | `(0; a, b)` is in `K_{n+1}` if and only if `a`, `b` are in `K_n` and `Δ_n(a) = Φ(Δ_n(b))`. | Corollary 7 |
| `Phi_letters` | `Φ` exchanges the images of the two letters. | Corollary 7 |
| `orderOf_y` | The element `(0; [p]_n, [q]_n)` has the order `2^⌊(n + 1)/2⌋`. | Corollary 7 |
| `existsUnique_letterPair`, `letterPair_isTreeAut` | The two letters have exactly one action on the infinite tree, by tree automorphisms (all `p`, `q`). | Section 1 |
| `letterPair_level` | The group of the two letters acts on the first `n` bits as `K_n` (all `p`, `q`). | Section 1 |
| `existsUnique_modelPair` | There is exactly one pair `s`, `x` with `x = (sx, s)`; it generates the model group. | Theorem 3 |
| `exists_conjugator` | A tree automorphism that commutes with `s` conjugates the closure for `p`, `q` to the closure of the model group. | Theorem 3 |
| `closures_conjugate` | The closures for any two such pairs are conjugate by a tree automorphism that commutes with `s`. | Theorem 3 |
| `exists_dense_model` | Each closure has a dense subgroup with two generators that is isomorphic to the model group. | Theorem 3, without the amenability |

MacAulay's results are quoted in the paper. Here they are proved too, so no result is assumed. That `J_n` is
a group and contains `K_n` is part of `K_eq_J`.

**What is not proved.**

- The paper says that the dense subgroup is amenable. It takes this from Bartholdi, Kaimanovich and
  Nekrashevych (Theorem 1.2 of *On amenability of automata groups*). The word "amenable" does not occur in
  the Lean statement.
- The closures are conjugate, but the paper remarks that they are not always equal. That remark rests on a
  computer enumeration and is not formalized.
- The computer checks of the paper are not part of this project. No proof uses them.
- Nothing follows for the frequencies of the letters in the Kolakoski sequence.

## The source

Johnny Paglino, *A proof of MacAulay's conjecture on the groups of iterated run-length decoding*, December
2026, [hexagon:2612.09388](https://hexagonmath.org/abs/2612.09388) (version 2). The paper is a rewritten version
of a note that has been public since 20 December 2026:
<https://github.com/paglijoh-code/kolakoski-results>, folder `results/structure/macaulay-conjecture`. In the
note, Theorems 2 and 3 of the paper have the numbers 1 and 2. The numbers here are those of the paper.

The groups, the sets `J_n`, the maps `ψ_n`, `Δ_n`, `Φ` and the conjecture are due to N. MacAulay (*Group
theory of the Kolakoski sequence*, arXiv:2605.14234). The automata of the two letters were described earlier
by B. Shen (*The Kolakoski sequence and related conjectures about orbits*, Exp. Math. 29 (2020), 54–65;
arXiv:1702.08156).

There is other Lean work on the same subject. It was not used here.

- Google DeepMind, [formal-papers-2026](https://github.com/google-deepmind/formal-papers-2026), folder
  `arxiv/2605.14234`: MacAulay's theorems, and the conjecture for `n ≤ 3`.
- Y. Liu, [oeis-conjectures-lean](https://github.com/wray-lee/oeis-conjectures-lean), folder
  `kolakoski-group`, for the preprint *The transformation groups of the Kolakoski sequence* of 26 December
  2026 (hexagon:2612.08443, doi:10.5281/zenodo.25659828; version 1: doi:10.5281/zenodo.25659594). It reports
  a different proof of the conjecture, found independently, and results on the limit group, and builds on
  the DeepMind files. We have not run it.

## Files

| File in `MacaulayGroups/` | Content | In the paper |
| --- | --- | --- |
| `Statement.lean` | The definitions of `Challenge.lean`, repeated | Section 1 |
| `TreeAut.lean` | Automorphisms of the finite binary tree | |
| `PairCount.lean` | The number of pairs in a fibre product | |
| `Dihedral.lean` | The common quotient is dihedral; the arithmetic of the orders | Lemma 6 |
| `Groups.lean` | The groups `K_n` and the lower bound for their orders | Lemmas 4 and 5 |
| `Homomorphisms.lean` | MacAulay's maps on `K_n`, the upper bound, the order | Theorem 1 |
| `Conjugator.lean` | The conjugator on finite levels | Proposition 13 |
| `Finite.lean` | The theorems on `K_n` and `J_n` for the definitions of `Challenge.lean` | Theorem 2, Corollary 7 |
| `Tree.lean` | The infinite tree | Theorem 3 |

## How it was made

The author is Johnny Paglino (ORCID [0009-0004-6768-9612](https://orcid.org/0009-0004-6768-9612)).
The results were discovered with AI research tools, directed by the author. Theorem 3 was proposed, with an
outline of a proof, by an outside reviewer that was an AI system. The text of the paper and the Lean files
were written mainly by AI tools. AI systems refereed the proofs in the paper. **No person has checked the
proof line by line, and there has been no peer review.**

The proof contains no `sorry` and no `native_decide`. It uses only Lean's three standard axioms:
`propext`, `Classical.choice` and `Quot.sound`. The fifteen `sorry`s in `Challenge.lean` are deliberate:
that file only states the theorems.

## Checking it

The project uses Lean and Mathlib v4.36.0.

```text
python3 scripts/check-lean-sources.py
ruby scripts/validate-formalization.rb
lake exe cache get
lake build
./scripts/verify-comparator.sh
```

The last command needs Linux and `bubblewrap`. GitHub Actions runs all of these checks. The layout and
the scripts come from the [Palomar](https://palomar-registry.org/) template; submissions to Palomar go
through <https://submit.palomar-registry.org/>.

## Licence

Apache License 2.0, see `LICENSE`. The paper has its own licence.
