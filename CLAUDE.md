# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

PutnamBench is a multilingual benchmark for evaluating theorem-proving algorithms on the William Lowell Putnam Mathematical Competition (1962-2025). It contains 1,724 manually-crafted formal problem statements across three proof assistants: Lean 4, Isabelle, and Coq.

**Important**: Do not write formal proofs for problems to reduce contamination. If you must write proofs, discuss with maintainers first.

## Build Commands

### Lean 4
```bash
cd lean4
lake exe cache get    # Download Mathlib cache (required before first build)
lake build            # Build all problems
lake exe check_docstrings  # Validate docstrings match informal statements
```

### Solution Variants
Problems with numerical answers have two forms. To generate the "with solutions" variant:
```bash
cd lean4
python scripts/rewrite_solutions.py    # Creates solutions_replaced_new/
lake build putnam_with_solutions       # Build the solution-inlined version
```

## Architecture

### Directory Structure
- `lean4/src/` - Lean 4 formalizations (672 problems), one file per problem
- `isabelle/` - Isabelle formalizations (640 problems) as `.thy` files
- `coq/src/` - Coq formalizations (412 problems) as `.v` files
- `informal/putnam.json` - Central database of all problems with human-readable statements
- `docs/` - Website and leaderboard (results.json contains AI model evaluations)

### Problem File Format
Each problem is named `putnam_{year}_{a|b}{number}` (e.g., `putnam_1962_a1`).

Lean 4 files follow this structure:
```lean
import Mathlib

/-- [Docstring matching informal/putnam.json entry] -/
theorem putnam_1962_a1
  (S : Set (ℝ × ℝ))
  (hS : S.ncard = 5)
  ...
  := sorry
```

The `sorry` placeholder marks where proofs should go. Problems requiring numerical answers use `abbrev` definitions for the answer.

### Key Dependencies
- **Lean 4**: v4.22.0 with Mathlib v4.22.0 (see `lean4/lean-toolchain` and `lakefile.lean`)
- **Coq**: Uses Mathcomp, Coquelicot, and standard library
- **Isabelle**: Uses HOL library

### Utility Scripts
- `lean4/scripts/rewrite_solutions.py` - Inlines numerical answers into theorem statements
- `lean4/scripts/extract_to_json.py` - Extracts formal statements to JSON
- `isabelle/scripts/convert_to_json.py` - Converts Isabelle to JSON format

### CI Validation
GitHub Actions validates:
1. `lake build` succeeds
2. Docstrings in Lean files match entries in `informal/putnam.json`
3. Solution-rewritten files build successfully

### Docstring Sync Requirement
Docstrings in formal files must exactly match the `informal_statement` field in `informal/putnam.json`. The CI `lake exe check_docstrings` command enforces this. When updating a problem statement, update both locations.

## Licenses
- Lean 4 and Isabelle: Apache 2.0
- Coq: MIT
