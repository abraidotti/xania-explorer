# Xania Explorer

Tools for assessing and balancing Xania; the docs are a working balance reference (formulas and source pointers)
for Sandro and Claude, not for players. Cross-tool rules live in the workspace `CLAUDE.md` one folder up.

- **Read-only.** Explorer never modifies `../xania`. It reads `.are` files and extracts C++ tables directly.
- **Stdlib-only pure Python** for all analysis: it runs in the browser under Pyodide, within its load budget.
- **Assessments follow the levelling curve:** every assessment gives per-level (or level-band) distributions for
  levels 1-91, per class where class matters, and calls out gaps and spikes.
- **Recommendations are stateless:** regenerated from the data on every build and ranked by impact x effort. No
  decisions or status file, no accepted/rejected tracking. Each finding with a concrete fix carries a rule.
- Code checks (`checks.py`) should be tested against the past cases they target: a check must flag the pre-fix code.

## Commands

- `python -m pytest -q -n auto` runs the tests in parallel (193, ~20 s), from `.venv` (`pip install -e ".[dev,site]"`).
  They read a real Xania: `XANIA_DIR`, else the sibling `../xania`, so results follow whatever branch that
  checkout is on. CI tests against upstream `main`.
- `python -m xania_explorer [--xania PATH] <cmd>` with `check` (exit 1 if the MUD wouldn't boot), `assess`
  (reports into `build/assessments/`), `serve` / `site` (MkDocs, one `--target name=path` per Xania version),
  `bundle` (the Pyodide runtime into `docs/runtime/`) and `custom-build`.
- The Pyodide budget is checked in CI by `tests/pyodide/budget.mjs` (Node, 60 s, wheels up to 1 MB) and by
  `compare_cpython.py`, which checks the browser and CPython give the same results. Run them after
  `bundle` if a change touches what the in-browser explorer loads.

## Architecture

- `areafile/` parses `.are` files into a `World` (rooms, mobs, objects, resets) and its graph (paths,
  reachability). `source/` extracts C++ tables (classes, races, skills, spells, specials) from `src/` with
  regexes, without compiling.
- **`systems.py` is the registry.** Each system (combat, levelling, ...) has `assess/<slug>.py` (`render`,
  `write_csv`) and `site/stories/<slug>.py` (its page). The CLI, the site navigation and the version overview
  all read this list, so a new system starts there. `bugs/checks.py` has the code and data checks.
- `findings.py` defines the finding: a stable id, a headline metric and an impact rating. Stories build their
  pages from findings, and `site/recommendations.py` ranks the fixes by impact x effort.
- `site/` builds the MkDocs site. `hooks.py` (a MkDocs hook) generates the pages and compares targets. `docs/0*-*.md` are the hand-written balance reference; `docs/runtime/`,
  `build/` and `site/` are generated and git-ignored.
- **Other tools import more than `api.py`.** `api.py` is the declared interface (pinned by `tests/test_api.py`),
  but Sim imports `assess.{combat,mobs,equipment,weapons}`, `areafile.{flags,graph}`, `paths.XaniaPaths` and
  `source.{cpp_tables,character_tables}`. Builder imports `bugs.run_checks` and `systems.SYSTEMS`. Before
  renaming or changing those, grep `../xania-sim` and `../xania-builder`, and run their tests.
  Companions installs Explorer from GitHub `main` next to Sim v0.1, so a push here can break it too.
