---
name: remove-ai-slops
description: >-
  Cleans AI-generated code smells from branch changes or an explicit file list
  while locking behavior with regression tests first. Adapts depth and
  subagent delegation by change size and risk. Does not split oversized files
  or perform architectural restructuring (defer those to cohesion-locality or
  modularity-review). Use when asked to clean up, deslop, or prune AI-slop
  code and junk tests from recent changes.
argument-hint: "[file ...]"
---

<!--
Modified from code-yeongyu/oh-my-openagent's `remove-ai-slops` skill (SUL-1.0).
Adapted to be harness-agnostic, self-contained (no external OmO scripts),
tiered by scope/purpose, and without arbitrary file-LOC splitting rules.
-->

# Remove AI Slops

Clean AI-generated slop from a bounded set of changed files while strictly
preserving observable behavior.

**Core safety invariant:** lock behavior with green tests *before* deleting
load-bearing code, and never revert pre-existing branch work when rolling back
a bad cleanup edit.

---

## Scope

- **Default:** branch diff vs merge-base with the repo's default branch
  (`git diff $(git merge-base <base> HEAD)..HEAD --name-only`).
- **Explicit:** file list passed by the user/caller.
- Filter out deleted, binary, generated, vendored, and lock files.
- Never edit files outside scope; note out-of-scope issues under
  `Remaining Risks / Deferred`.

---

## Tiering & Subagent Guidance

Pick the lightest tier that matches the scope and risk, and route work by role
using whatever native subagent/reviewer capability the current harness provides
(if no subagents are available, run the same steps sequentially):

| Tier | When to use | Execution & delegation |
| :--- | :--- | :--- |
| **Light** | ≤3 low-risk files, or purely stylistic/dead-code cleanup | Main agent edits directly. Run existing tests, lint, and typecheck. Skip test-deletion proofs unless asked. |
| **Standard** | Typical PR branch (4–10 files) or mixed logic/defensive cleanup | Lock baseline tests first. Delegate disjoint file slices (up to ~5 in parallel) to implementation/cleanup workers. Finish with an independent higher-reasoning reviewer pass over the cleanup diff + full quality gates. |
| **Deep** | Large branch, core/boundary logic, or test-suite pruning | Lock/add missing boundary tests first (including adversarial inputs before touching trust-boundary guards). Batch parallel workers for implementation cleanup, while keeping high-risk items (boundary/abstraction edits, performance equivalences, and any test-deletion verification) serial under the main agent or a high-reasoning reviewer. |

**Role split principle:** keep mechanical per-file cleanup separate from final
verification — the worker making cleanup edits should not be the sole judge
of safety on Standard/Deep runs.

---

## Phase 1: Behavior Lock

Before editing production logic (mandatory for Standard/Deep; verify existing
green baseline for Light):

1. Identify observable behavior exposed by in-scope files (public functions,
   handlers, CLI commands, exported classes).
2. Run existing relevant tests to establish baseline status.
   - Any test already red on the untouched base goes on the **baseline-red**
     list: report it, exclude it from proofs, and neither fix nor delete it.
   - If the test runner itself is broken, STOP and report.
3. For uncovered behavior that planned edits could alter, add the narrowest
   regression test asserting observable output at the real boundary (never
   implementation shape). Prose/markdown/prompt files are exempt unless a
   runtime parses structured fields from them.
4. Before deleting any validation or error guard at a trust boundary, ensure an
   adversarial test (malformed/hostile input) exists to prove whether the guard
   is truly redundant. No proof → keep the guard.

---

## Phase 2: Deletion Ladder (Existence First)

Before trimming line-level smells, evaluate each changed unit top-down:

1. **Delete entirely** — YAGNI, speculative code, unreachable paths, or proven
   junk tests.
2. **Reuse** — an existing helper or pattern in this repository already does
   the job; call it instead of reimplementing.
3. **Platform / stdlib / installed dependency** — replace hand-rolled utilities
   with standard library or already-installed dependencies.
4. **Simplify in place** — only code that must exist proceeds to the smell
   categories below.

For bug-fix diffs touching a shared function, inspect sibling callers: prefer
one root-cause fix at the shared seam over repeated per-caller patches.

---

## Phase 3: Slop Categories & KEEP Rules

Apply changes from safest to riskiest:
**comments → dead code → defensive → duplication → complexity → abstraction/boundary → performance → tests**.

### 1. Obvious comments
- **Remove:** comments restating *what* the code does, trivial docstrings,
  banner/section dividers, commented-out code, vague TODOs/Notes.
- **KEEP:** comments explaining *why* (business constraints, edge cases,
  workarounds), ticket/issue links, regex/algorithm notes, BDD section markers.

### 2. Over-defensive code
- **Remove/narrow:** null checks on guaranteed non-null values, `try/catch`
  around code that cannot throw, redundant runtime type checks on statically
  typed internal params, unused backward-compat shims, duplicated validation
  already enforced at the entry boundary, broad catch-alls (`except Exception`,
  empty `catch {}`, or log-and-swallow without narrowing/rethrowing).
- **KEEP:** validation at trust/system boundaries (user input, external APIs,
  untrusted files), I/O error handling, nullable persistence fields, top-level
  boundary handlers that log and rethrow or map errors intentionally.

### 3. Excessive complexity
- **Simplify:** deep nesting (>3 levels → early returns / guard clauses),
  nested ternaries, tangled multi-predicate booleans, overly clever one-liners,
  bloated parameter lists where a local struct/object already fits the codebase.
- **KEEP:** existing repo conventions, language-version idioms (never force
  style rewrites like `if/elif` → `match/case` unless the repo already uses
  that pattern), and intentional hot-path idioms.

### 4. Needless abstraction
- **Remove:** pass-through wrappers, single-use helpers that obscure flow,
  speculative single-implementer interfaces adding no test seam, trivial
  constructor-wrapping factories.
- **KEEP:** abstractions providing a real test seam, multiple implementations,
  or framework-required boundaries.

### 5. Boundary violations
- **Fix when clear and local:** wrong-layer imports, side effects inside
  pure-named helpers, leaking private module state across siblings.
- **KEEP / defer:** pragmatic shortcuts established in the codebase; flag
  larger cross-module coupling under `Remaining Risks / Deferred` instead of
  forcing a wide refactor.

### 6. Dead code
- **Remove:** unused imports, unused private functions/methods, unreachable
  branches, stale flags, debug leftovers (`console.log`, `print`, `dbg!`).
- **KEEP:** symbols invoked via reflection, dynamic dispatch, entrypoints, or
  intentional rollback flags.

### 7. Duplication
- **Consolidate:** copy-pasted branches or helpers serving the exact same
  intent within the changed scope.
- **KEEP:** incidental duplication where two similar blocks serve distinct
  intents that may diverge independently.

### 8. Performance equivalences (strictly behavior-preserving)
- **Apply only when obviously equivalent:** $O(n^2) \to O(n)$ set lookup,
  hoisting loop-invariant work, removing redundant copies or eager intermediate
  collections, string join instead of loop concat, batching obvious N+1 calls.
- **Hard rule:** if semantic equivalence is subtle or needs proof, **SKIP**.

### 9. Tests: missing or junk
Evaluate in-scope tests with four marks: **Keep (`K`)**, **Fix (`F`)**,
**Consolidate (`C`)**, **Delete (`D`)**.

Common junk-test classes to watch for:
- **Mock echo / tautology:** only asserts mocks were called or tautological
  conditions that cannot fail on broken production logic.
- **Source grep / prose pin:** greps source text or pins non-machine-consumed
  wording/docs instead of testing behavior.
- **Duplicate contract:** tests the exact same behavior already guarded by a
  clearer keeper test.
- **Dead test-only seam:** tests an export/flag/hook that has no production
  caller.
- **Change certificate:** pins an incidental implementation detail of a past
  diff rather than an enduring contract.

**Safety rule for test cuts:**
- Never delete a test based on its name, slowness, or hunch alone.
- Keep public API, protocol, migration, storage, security, and issue-regression
  tests.
- For Standard/Deep runs, list candidate `D`/`C` tests first; before actually
  deleting a behavioral candidate, run a quick serial **mutation check** on the
  production owner (apply one minimal behavior-breaking edit, run candidate +
  named keeper, confirm keeper turns red while candidate stays green or both
  turn red, then restore the production file byte-for-byte). If only the
  candidate turns red, it is load-bearing — **Keep** it.

### Out of Scope: Large Modules / File Splitting
- **Do NOT enforce an arbitrary LOC limit** (such as 250 lines) and do NOT
  split large files as part of slop cleanup. Cohesive domain modules,
  parsers, UI pages, or state machines legitimately exceed a few hundred lines.
- If a touched file clearly mixes multiple unrelated responsibilities, note it
  in `Remaining Risks / Deferred` for a dedicated structural refactor (e.g.,
  `cohesion-locality` / `modularity-review`).

---

## Phase 4: Verify, Review & Safe Rollback

### Quality Gates
Run every applicable gate and report actual status (mark unconfigured gates
`N/A` explicitly; never skip silently):
- Regression & unit/integration tests
- Project linter
- Typecheck / LSP diagnostics on changed files
- Static/security scan (if configured)

### Critical Review Checklist
- **Safety:** no functional logic removed; boundary error handling intact; types
  and imports valid; public API signatures unchanged.
- **Behavior:** return values, side effects, exceptions, and edge cases
  preserved and proven by tests.
- **Quality:** every cut is genuine slop; diff stays minimal and matches local
  conventions; no new abstractions or unrelated reformatting introduced.

### Rollback Rule
Before starting edits on a dirty/multi-commit branch, snapshot a baseline diff
or work carefully per hunk so you can revert **only the slop-cleanup delta** if
a gate fails. **Never** run `git checkout -- <file>` blindly on files with
pre-existing uncommitted work.

If a file fails verification after 3 fix attempts, revert the cleanup delta for
that file, stop editing it, and escalate to the user with the failure details.

---

## Output Format

Keep the final report concise and evidence-backed:

```text
AI SLOP REMOVAL REPORT
======================
Tier: Light | Standard | Deep
Scope: <branch diff vs base | explicit file list> (<N> files)

Behavior Lock:
- Existing tests: <pass/fail summary, baseline-red list if any>
- Tests added: <none | paths + contracts>

Changes (by file):
- <path>: <category> — <what changed & why safe>
- Skipped: <what was intentionally preserved>

Tests Ledger (if test files were evaluated):
| Test | Mark (K/F/C/D) | Reason / Keeper | Verification |

Quality Gates:
- Tests: PASS/FAIL
- Lint: PASS/FAIL/N/A
- Typecheck/LSP: PASS/FAIL/N/A
- Security scan: PASS/FAIL/N/A

Remaining Risks / Deferred:
- <out-of-scope issues, intentional debt, or oversized mixed-responsibility files>

Final Status: CLEAN | ISSUES FIXED | REQUIRES ATTENTION
```

---

## Anti-Patterns
- Skipping baseline tests before editing logic.
- Bundling unrelated refactors or file splits into a slop-cleanup pass.
- Deleting WHY comments or trust-boundary checks without proof of redundancy.
- Reporting a gate as PASS without actually running it after the last edit.
- Leaving temporary mutation edits un-reverted.
