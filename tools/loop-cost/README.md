# loop-cost

Estimate daily token spend for [loop engineering](https://github.com/cobusgreyling/loop-engineering) patterns by cadence and readiness level (L1–L3).

Uses cost metadata from `patterns/registry.yaml`.

## Install & Run

```bash
npx @cobusgreyling/loop-cost --pattern ci-sweeper --cadence 15m --level L2
npx @cobusgreyling/loop-cost --pattern daily-triage --level L1 --json
npx @cobusgreyling/loop-cost --list
```

**From this repo:**

```bash
cd tools/loop-cost
npm install
npm test
```

## Example Output

Illustrative example — running `npx @cobusgreyling/loop-cost --pattern daily-triage --level L1` produces output similar to this:

```
Loop Cost Estimate — Daily Triage (daily-triage)
══════════════════════════════════════════════════
Cadence: 1d-2h  →  12 runs/day
Level: L1  ·  Registry tier: low
Suggested daily cap: 100k tokens

Daily token estimates:
  Early-exit / no-op:  60k  (5k/run)
  Full triage:         600k  (50k/run)
  Action every run:    2.4M  (200k/run)
  Realistic blend:     276k  (L1: 60% no-op, 40% full triage)

Warnings:
  ! Worst case (action every run) exceeds suggested cap (100k/day).
  ! Realistic estimate exceeds suggested daily cap — slow cadence or tighten scope.

Docs: docs/operating-loops.md · Scaffold: npx @cobusgreyling/loop-init
```

Exact numbers vary with registry cost metadata and cadence overrides; use `--json` for machine-readable output.

## Options

| Flag | Description |
|------|-------------|
| `--pattern` | Pattern id (see `--list`) |
| `--cadence` | Override cadence (e.g. `15m`, `1d`) |
| `--level` | `L1`, `L2`, or `L3` (default `L1`) |
| `--conservative` | Use slower cadence from ranges |
| `--json` | Machine-readable output |

## Scenarios

Each estimate includes:

- **Early-exit / no-op** — empty watchlist, minimal tokens
- **Full triage** — every run does a full scan
- **Action every run** — implementer + verifier every time (worst case)
- **Realistic blend** — level-based mix (documented in output)

Pair with `loop-budget.md` (scaffolded by `loop-init`) and `loop-audit` cost observability checks.

See [docs/operating-loops.md](../../docs/operating-loops.md).