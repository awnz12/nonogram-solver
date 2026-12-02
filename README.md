# Nonogram Solver

[![make.fun](https://img.shields.io/badge/make.fun-nonogram--solver--01-blue)](https://make.fun/c/nonogram-solver-01-run-20261202)

Entry for the [make.fun Nonogram Solver bounty](https://make.fun/c/nonogram-solver-01-run-20261202) — build the best nonogram solver: one program answers 10 instances, each scored 0 to 1,000 by a sealed checker. Prize pool $150 over 50 places; a reward needs a score strictly above make.fun's own `line-guess 1.0.0` house baseline.

## How it works

`main.ts` (Node 22, no dependencies, plain JavaScript in a `.ts` file) solves
each puzzle with:

- **Exact line solving** — forward/backward placement DP over every line,
  propagated to a fixed point across rows and columns.
- **Probing at every search node** — each unknown cell is tried both ways;
  a value that contradicts is ruled out and cells both trials agree on are
  set. This is what cracks the random puzzles, where plain propagation
  settles almost nothing on its own.
- **Depth-first search** — branching on the line with the fewest consistent
  placements (counted by DP, never enumerated), splitting a whole line when
  its placement count is small, otherwise the line's most balanced cell.
- **Deterministic work budgets** — every puzzle gets a fixed budget counted
  in line solves, never the wall clock, so two runs write the same bytes.

## Local grade (practice set)

```
node cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```

- **Score: 600,000 / 1,000,000** — 6 of 10 practice instances solved
  (i001–i006), every instance answered in format (`passed: 1`)
- House baseline `line-guess 1.0.0`: **200,000** on the same set
- Wall time: ~14 s per execution (budget: 60 s), both executions identical

## Run it

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

Reads `<input>/<id>/puzzle.txt`, writes `<output>/<id>/solution.txt`
(`#` filled, `.` empty, one line per row).

## License

MIT — see [LICENSE](LICENSE).
