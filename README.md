# 🃏 Italian Card-Game AI — One Mind, Two Games

> **A controlled study in whether a single imperfect-information "bot mind"
> transfers across two different Italian card games.** The same decision
> architecture — Perfect-Information Monte Carlo over determinized worlds,
> depth-limited alpha-beta, and a heuristic leaf, all behind one `Player`
> interface — is built for **Scopa** (a capture game) and **Briscola** (a
> trick-taking, trump game), and the *same measurement discipline* is applied to
> both. The interesting part is where the two answers **diverge**.

<p align="left">
  <img alt="Python" src="https://img.shields.io/badge/python-3.12-blue">
  <img alt="Method" src="https://img.shields.io/badge/method-paired%20seat--swapped%20A%2FB-success">
  <img alt="Typing" src="https://img.shields.io/badge/typing-strict-success">
  <img alt="Style" src="https://img.shields.io/badge/style-ruff-black">
</p>

---

## 🎯 The research question

Both games are played with the **same 40-card Italian deck**, both hide the
opponent's hand and the deck order, and both therefore demand *reasoning about
what you cannot see*. That makes them an unusually clean natural experiment:

> **If you hold the engineering rails and the decision architecture fixed, and
> change only the game, do the same design choices keep paying off?**

This umbrella repo exists to answer that in one place. The two engines are **not
redundant reimplementations of the same idea** — they are the *same idea run
twice as an experiment*, with each game's conclusions measured independently and
then compared head to head.

- 📂 **[`scopa/`](scopa)** — the Scopa engine + AI (submodule → [`scopa-engine`](https://github.com/Tartaluca21/scopa-engine))
- 📂 **[`briscola/`](briscola)** — the Briscola engine + AI (submodule → [`briscola-engine-ai`](https://github.com/Tartaluca21/briscola-engine-ai))
- 📄 **[`docs/COMPARISON.md`](docs/COMPARISON.md)** — the side-by-side result: what transferred, what diverged, and why
- 📄 **[`docs/METHOD.md`](docs/METHOD.md)** — the shared method both bots are held to

---

## 🧠 The shared "mind"

Both bots are the *same* stack, rebuilt per game behind one interface:

```text
PIMC  →  determinize hidden cards into plausible worlds
        →  depth-limited negamax alpha-beta per world (signed margins)
        →  heuristic leaf at the depth cap
        →  average over worlds, play the most robust move
```

And both are held to the **same engineering budget**: ≤ 250 lines per file, full
static typing (`mypy --strict`), English-only source, a broad test suite, and —
the part that makes the comparison trustworthy — **paired, seat-swapped A/B
evaluation** with effect sizes and confidence intervals, nulls and negatives
recorded rather than buried. See **[`docs/METHOD.md`](docs/METHOD.md)**.

What deliberately does **not** transfer is the game logic. Scopa's engine
(subset-sum captures, scopa sweeps, primiera/denari scoring) cannot legally play
a trick with a trump suit, and Briscola's cannot capture a subset off a table.
The **rails and the method** carry over; the **engine, rules, and heuristic** are
rebuilt from scratch each time. That separation is exactly what lets the study be
controlled: identical brain, different world.

---

## 🔬 The headline result: same mind, opposite answer on depth

Each project ran the same battery of experiments — search budget, leaf-weight
tuning, opponent-belief modeling, an alternative MCTS engine, an exact endgame
solver — and the two games agree on almost everything **except the one lever that
matters most**:

| Lever probed (same experiment both games) | 🟦 Scopa (capture) | 🟥 Briscola (trick + trump) |
| ----------------------------------------- | ------------------ | --------------------------- |
| **Search depth** | **Saturates** at a tiny budget; deeper is null-to-**negative** (strategy fusion) | **Helps monotonically** to ~8 plies — deploy `8:20` |
| Deployed operating point | PIMC `12 × 5` (~10 ms/move), uniform weights | PIMC `heuristic:8:20` (`pimc-v3`), tuned leaf |
| Leaf-weight tuning (GA) | Evolved genome slightly **worse** than uniform | Helps only shallow; **washes out** at deployed depth |
| Opponent-belief modeling | Well-powered **null** (and exploitable) | **Null** — independently confirmed |
| Alternative engine (ISMCTS) | Only **ties** PIMC at 50× time | PIMC **wins** at matched time |
| Exact endgame solver | Correct but a strength **null** | **Not needed** — depth 8 already solves it |

**The through-line.** The bot mind is the same; the *game structure* decides
whether depth is worth anything. Scopa is tactically shallow (3-card hands, and
alpha-beta on a determinized world over-exploits information the bot doesn't
really have), so classical methods hit a **practical plateau** at ~10 ms.
Briscola's trump-and-points structure rewards deeper tactical lookahead, so the
*same* alpha-beta keeps paying off up to ~8 plies. **Same skeleton, opposite
conclusion — measured, not assumed.** The full analysis, with numbers, is in
**[`docs/COMPARISON.md`](docs/COMPARISON.md)**.

---

## 📚 The extensive research behind each bot (read these in full)

The comparison above is a summary. The depth of each project lives in its own
repo — every hypothesis, method, effect size, confidence interval, and the
mechanistic theory behind each result:

### 🟦 Scopa — *a practical plateau for classical methods*
- **[`scopa/EMPIRICAL_FINDINGS.md`](scopa/EMPIRICAL_FINDINGS.md)** — the rigorous
  writeup: abstract, methodology, six experiments (search saturation, a
  correctness audit that found and fixed a real bug, evolved-vs-uniform weights,
  exact endgame solver, a learned value leaf, Bayesian belief), cross-cutting
  theory, and threats-to-validity / variance lessons.
- **[`scopa/README.md`](scopa/README.md)** — the development journey: vectorized
  `(N_ZONES, N_CARDS)` engine, Zobrist hashing + transposition tables, the PIMC +
  alpha-beta stack, and a parallel genetic tournament — *plus the honest reality
  check* that the "learned strategy" is a near-flat lever.

### 🟥 Briscola — *depth is where the strength comes from*
- **[`briscola/EMPIRICAL_FINDINGS.md`](briscola/EMPIRICAL_FINDINGS.md)** — ten
  findings (F1–F10), including the depth sweep that reverses Scopa's conclusion,
  a profiling result that replaced a transposition table with a 2.8× hot-primitive
  rewrite, held-honor leaf pricing (`pimc-v3`), and an **external benchmark against
  a human-tested RL net (BriscolaBot-v3)**.
- **[`briscola/README.md`](briscola/README.md)** — the engine (`uint64`
  bitmask-per-zone + ordered stock), the decision stack, and the explicit account
  of which Scopa reflexes were dropped and why.

Each repo also carries its own design notes (Briscola adds a `CONTRIBUTING.md`
working agreement), test suite, CLI + Pygame GUI, and paired-A/B tooling. **Neither bot is a toy** — both are
measured, deployed operating points chosen by evidence.

---

## ▶️ Getting the code

Both games live here as **git submodules** — the umbrella pins each at an exact
commit, with zero code duplication. Clone recursively:

```bash
git clone --recursive https://github.com/Tartaluca21/italian-card-game-ai.git
# already cloned without --recursive?
git submodule update --init --recursive
```

Each submodule is a self-contained project (Python ≥ 3.12, [uv](https://docs.astral.sh/uv/)):

```bash
cd scopa    && uv sync && uv run pytest      # the Scopa engine + AI
cd briscola && uv sync && uv run pytest      # the Briscola engine + AI
```

To advance the umbrella to each game's latest commit later:

```bash
git submodule update --remote --merge
git commit -am "Bump submodules to latest"
```

---

## 🧠 In one sentence

Two Italian card-game AIs built from the *same* imperfect-information mind and the
*same* measurement discipline, deliberately kept as separate engines so that the
**one place they disagree — whether search depth is worth anything — is a
measured result about the games, not an artifact of the code**.

## 📄 License

The umbrella and both submodules are released under the [MIT License](LICENSE).
Everything runs locally: no backend, network, telemetry, or analytics.
