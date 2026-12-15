# puzzle-frontier

Certified-unique logic puzzles at sizes **beyond the published frontier**, plus a
**contamination-free evaluation protocol** for LLM reasoning.

**436 solver-certified puzzles. Zero LLM calls.** Every item is re-certified unique by
MiniSat and OR-Tools CP-SAT through the upstream pipeline, is minimal (every clue
necessary), carries its difficulty ladder level (L1 unit propagation ... L5 search),
solver metrics, and minimal-unsatisfiable-core explanations per fact.

## Scope and data boundary

The repository provides 436 solver-certified logic puzzles and an evaluation protocol for LLM reasoning. Whether it is non-clinical, whether it accepts patient data or PHI, and whether it is synthetic-only are UNKNOWN; the excerpt states no clinical or data-acceptance policy.

## Why it matters

- The upstream paper names larger instances as the open axis: minimal puzzles rarely sit
  at L1 and top ladder levels are rare at released sizes. This bank pushes Zebra to
  7 houses x 5 categories, Futoshiki to 7x7, Sudoku to 12x12 and Killer Sudoku to the
  classic 9x9 - shifting the difficulty distribution upward.
- Models trained on the released 242-puzzle benchmark (or curricula derived from it) can
  be evaluated on fresh-seed instances that were never in any training corpus.

## Assets

| Asset | Link |
|---|---|
| Certified dataset (Hugging Face, MIT) | https://huggingface.co/datasets/SZLHOLDINGS/certified-puzzles-frontier-bank-v1 |
| Upstream contribution PR | https://github.com/sarabehnamian/Puzzle-generation-with-guaranteed-uniqueness/pull/8 |
| Upstream pipeline (MIT, Sara Behnamian) | https://github.com/sarabehnamian/Puzzle-generation-with-guaranteed-uniqueness |
| PyPI package | puzzle-frontier 0.1.0 is on PyPI as of 2026-12-14: https://pypi.org/project/puzzle-frontier/ (pip install puzzle-frontier) |

## Quickstart (dev)

    pip install -e ".[service]"
    uvicorn frontier_puzzles.service:app --port 8000
    # open http://127.0.0.1:8000

## Python API

    from frontier_puzzles import load_bank, grade_run
    items = load_bank("zebra_f7")            # pulls the certified dataset from the Hub
    result = grade_run(items, answers_by_id) # deterministic certified scoring

## REST API

- GET /health, GET /banks, GET /puzzle/{id}, GET /random, POST /validate
- Premium (x402-gated) endpoints under /premium/

## Deploy (Cloudflare)

See docs/DEPLOY_CLOUDFLARE.md - the Worker serves the web app at the edge and proxies the
API with an x402 payment gate.

## For investors

See docs/INVESTOR.md (traction receipts) and docs/MONETIZATION.md (revenue model).

## What this is NOT

- puzzle-frontier 0.1.0 is on PyPI (https://pypi.org/project/puzzle-frontier/) as of 2026-12-14; it was uploaded with an API token, not yet through PyPI Trusted Publishing.
- Premium endpoints under `/premium/` are x402-gated, not ungated.
- The stated bank contains 436 puzzles; coverage beyond the named Zebra, Futoshiki, Sudoku, and Killer Sudoku sizes is UNKNOWN.
- Clinical suitability and acceptance of patient data or PHI are UNKNOWN, not established by the excerpt.

## License

Apache-2.0. The certified puzzle pipeline is (c) 2026 Sara Behnamian (MIT upstream); this repository's
code is Apache-2.0, with attribution to the upstream MIT-licensed pipeline. The Hugging Face dataset keeps its own license (MIT, as listed above). See LICENSE.
