# The Shared Method — Why the Comparison Is Trustworthy

A comparison across two games only means something if both bots were built and
measured the *same* way. This is the discipline both submodules are held to; it is
the reason the divergence in [`COMPARISON.md`](COMPARISON.md) can be attributed to
the games rather than to sloppiness in one codebase.

## The decision architecture (identical in both games)

```text
PIMC  (Perfect-Information Monte Carlo)
  1. Determinize — keep every known fact fixed (own hand, table/piles, trump),
     randomly redistribute the hidden cards into a legal "possible world".
  2. Search — run depth-limited negamax alpha-beta over that now-perfect world,
     scoring signed margins from the side to move (one symmetric search serves
     both players).
  3. Average & choose — sum each candidate move's value across sampled worlds and
     play the move that is strongest across what cannot be seen.
Leaf nodes at the depth cap fall back to a linear game-specific heuristic.
```

Everything above is shared behind a single `Player` interface. Only the engine and
the leaf heuristic are rebuilt per game.

## The measurement rules (applied to every strength claim)

- **Paired, seat-swapped A/B.** Every A/B plays each deal from both seats to
  cancel deck luck; strength is reported as a per-deal margin.
- **Effect sizes with confidence intervals, not p-hacked wins.** Each result
  carries a mean effect and a 95% CI; a claim is only believed when the CI
  excludes zero.
- **Nulls and negatives are recorded, not buried.** Most of the findings in both
  projects are nulls — and they are written up as first-class results, because a
  measured "this lever does nothing" is the whole point.
- **Variance is respected.** Both projects document cases where a small-N effect
  *failed to replicate* at larger N, and require `N ≥ 150`, fresh seeds, and
  multi-seed replication before trusting a strength claim.
- **Deterministic, reproducible experiments.** Seeded self-play means results are
  identical regardless of worker count — only wall-clock changes.

## The engineering budget (identical in both repos)

- **≤ 250 lines per file** — a hard cap that forces modular, single-responsibility
  design.
- **Full static typing** — `mypy --strict`, no implicit `Any`; NumPy arrays carry
  typed dtypes.
- **English-only source** — Italian card names live only in human-facing strings.
- **Tests gate everything** — engine rules, search correctness, determinization
  legality, and the decision layers are covered before behavior is trusted;
  `ruff` + `mypy --strict` must pass.

## Why this matters for the study

Because the architecture and the measurement rules are held fixed, the experiment
has exactly one independent variable: **the game**. When Scopa says "depth doesn't
help" and Briscola says "depth helps to 8 plies", that contrast is a property of
capture vs. trick-taking play — not an artifact of two different teams, methods, or
standards of evidence. The shared method is what turns two repos into one
controlled experiment.
