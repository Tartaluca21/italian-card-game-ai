# The Comparison — What Transferred, What Diverged

This is the payoff of running the *same* imperfect-information bot mind across two
different games. Every claim here is drawn from the two projects' own paired,
seat-swapped A/B evaluations; follow the links into each submodule's
`EMPIRICAL_FINDINGS.md` for the full statistics.

- 🟦 Scopa: [`../scopa/EMPIRICAL_FINDINGS.md`](../scopa/EMPIRICAL_FINDINGS.md)
- 🟥 Briscola: [`../briscola/EMPIRICAL_FINDINGS.md`](../briscola/EMPIRICAL_FINDINGS.md)

---

## 1. The controlled variable: an identical decision architecture

| Held fixed across both games | Rebuilt per game (the independent variable) |
| ---------------------------- | ------------------------------------------- |
| `Player` interface | The engine: state representation, rules, legality |
| PIMC → determinize → alpha-beta → heuristic leaf | The heuristic (capture-scoring vs. trump/point positional) |
| Negamax with signed score margins | The scoring model (end-of-deal features vs. 120-point margin) |
| Paired, seat-swapped A/B harness | The game itself: Scopa (capture) vs. Briscola (trick + trump) |
| ≤ 250 LOC/file · `mypy --strict` · English-only · broad tests | — |

Because everything on the left is shared, any difference in the *conclusions*
below is attributable to the game structure, not to the code or the method.

---

## 2. The divergence that matters: search depth

This is the headline. The two games give **opposite** answers to the single most
important question — is deeper search worth the compute?

### 🟦 Scopa — depth saturates, then hurts
- The deployed `12 × 5` config decides in ~10 ms and already agrees ~82% with a
  23×-larger "oracle" search, rising only to ~87% and plateauing.
- Deeper search *leaned worse*: `40 × 12` vs `12 × 5` = **−0.80 ± 0.42** pts/deal.
- **Mechanism — PIMC strategy fusion.** Alpha-beta solves each *determinized*
  world as if the exact deck and opponent hand were known, so more depth exploits
  information the bot does not really have → brittle, over-confident play. With
  3-card hands the game is tactically shallow, so ~10 ms is a *practical plateau*.

### 🟥 Briscola — depth helps monotonically
- The depth/budget sweep found strength rising with depth up to ~8 plies →
  deployed **`heuristic:8:20`**.
- Running *Scopa's exact budget* (`12 × 5`) inside Briscola produced a strong bot
  that still **loses ~60/40** to `8:20` — it is simply under-provisioned.
- **Mechanism.** Briscola's trump-and-points structure rewards deeper tactical
  lookahead; depth 8 even solves the perfect-information endgame outright (so no
  separate endgame solver is needed).

**Same alpha-beta, opposite verdict.** The one place the study diverges is the
one place the games structurally differ — exactly the result the setup was
designed to isolate.

---

## 3. Where the two games agree (the nulls that replicated)

Just as informative: several levers returned the *same* answer in both games,
which strengthens confidence that these are properties of the paradigm, not of one
codebase.

| Lever | 🟦 Scopa | 🟥 Briscola | Shared reason |
| ----- | -------- | ----------- | ------------- |
| **Leaf-weight tuning (GA)** | Evolved genome **worse** than uniform (`+0.298 ± 0.141` for uniform) | Helps only shallow; **washes out** at deployed depth (F6/F6b) | Alpha-beta usually reaches terminal states and scores them exactly → the leaf is largely washed out |
| **Opponent-belief modeling** | Well-powered **null**, and *exploitable* by a deceptive human | **Null** (F5), independently confirmed | Determinizing from a conservative hard-facts prior is already robust; soft inference assumes a greedy opponent |
| **Alternative engine (ISMCTS)** | Only **ties** PIMC at 50× the time | PIMC **wins** at matched time (F7/F7b) | PIMC + exact alpha-beta is a strong baseline the anytime MCTS does not beat |
| **Exact endgame solver** | Correct but a strength **null** (`−0.013 ± 0.240`) | **Not needed** — depth 8 already solves it (F8) | The main search already reaches and solves the perfect-information endgame region |

The belief-modeling null replicating across *both* games is a notable point:
neither trick-taking nor capture play rewarded soft opponent inference over a
conservative prior.

---

## 4. One method difference worth calling out: the transposition table

The two projects even diverge on *engineering*, and for a measured reason:

- 🟦 **Scopa builds Zobrist hashing + a transposition table** — many move orders
  revisit the same board, so an `O(1)` hash into a bounds-aware TT pays off.
- 🟥 **Briscola profiled first and deliberately did *not* build a TT** — profiling
  showed the bottleneck is per-node *leaf evaluation*, not node revisits, so the
  justified win was a **2.8× hot-primitive rewrite** instead (F2). The
  `zobrist.py` / `transposition.py` modules were held in reserve and left unbuilt.

Same instinct ("make search remember"), opposite decision — because one was
measured rather than assumed.

---

## 5. What the study says as a whole

1. **A single imperfect-information architecture transfers cleanly.** The PIMC +
   alpha-beta + heuristic-leaf mind, and the paired-A/B method, worked as rails
   for two structurally different games without redesign.
2. **The game structure — not the mind — sets the ceiling.** Whether depth,
   weights, or belief buy anything is a property of the game, and only rigorous
   measurement reveals it. Scopa hits a classical plateau at ~10 ms; Briscola
   keeps rewarding depth to ~8 plies.
3. **Nulls that replicate across games are results.** Belief modeling, weight
   tuning at depth, and the ISMCTS alternative underperformed in *both* games —
   evidence about the paradigm, not about one implementation.

The high-ROI next direction in both projects is therefore **not more raw
strength** but an explanation/coaching layer — see each repo's `docs/FUTURE_WORK.md`.
