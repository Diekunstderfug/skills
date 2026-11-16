---
name: sync-project-docs
description: >
  Keep project documentation truthful and consistent. Use when about to commit code that
  adds, removes, or renames files, changes API endpoints, modifies service boundaries, or
  alters architectural structure. Also when concept renamed, metric changed, findings need
  propagation, or consistency check needed. Triggers: "update docs", "sync docs",
  "commit", "提交", "更新文档", "同步文档", "文档一致性".
---

# Sync Project Docs

**Core principle:** Structural commits and terminology changes must leave documentation truthful. Stale docs mislead agents and humans alike.

Three-phase loop: **Discover → Verify → Update**. Two entry points: **commit-driven** (git diff) or **concept-driven** (terminology/consistency check).

## When to Sync

| Trigger | Mode | Example |
|---------|------|---------|
| About to commit structural changes | commit-driven | File added/removed/renamed, endpoints changed, new services, dependency direction changed, new DB tables |
| User says "update docs" / "sync docs" / "提交" | commit-driven or concept-driven | Resolve the current change set or requested module; read its current implementation |
| Concept renamed or metric changed | concept-driven | API name changed, threshold updated, module repurposed |
| Consistency check needed | concept-driven | "文档一致性", "sync documentation" |
| Pure bugfix, typo, comment-only | **Skip** | No structural impact |

## Phase 1 — Discover

Establish the documentation inventory once per task; reuse it and prior checks while their inputs remain unchanged.

### Step 1: Find All Documentation

Start at the resolved project root and discover documentation at every depth. Follow the project's file-discovery rules: prefer the Git file inventory (`git ls-files --cached --others --exclude-standard`) or `rg --files --hidden` with documentation filters. In Git repositories, include tracked documents even if ignore rules match them, plus relevant non-ignored untracked documents. Exclude dependency and generated trees; classify historical and external reference material separately rather than treating it as current project guidance.

Keep a complete inventory of current `AGENTS.md` files, including deeply nested packages. A depth limit must never determine which package rules get maintained. If preferred discovery tools are unavailable, use this unrestricted-depth fallback:

```bash
find . -type f \( -name "AGENTS.md" -o -name "CLAUDE.md" -o -name "GEMINI.md" -o -name "README.md" -o -name "ARCHITECTURE.md" -o -name "*.drawio" -o -name "*.puml" -o -name "*mermaid*" -o -name "*diagram*" -o -name "RELEASE_NOTES*" -o -name "CHANGELOG*" -o -name "CHANGE_LOG*" \) \
  ! -path "*/node_modules/*" ! -path "*/.git/*" ! -path "*/.venv/*" | sort
```

Also scan for other doc formats if the project uses them:

```bash
find . -type f \( -name "*.rst" -o -name "*.adoc" -o -name "*.texi" -o -name "*.org" \) \
  ! -path "*/node_modules/*" ! -path "*/.git/*" ! -path "*/.venv/*" | sort
```

Carry the current `AGENTS.md` inventory into the per-file coverage ledger in Step 8. Refresh it when documentation is added, removed or moved during the task.

### Step 2: Classify Dynamically

For each file found, assign a role based on **actual content and location**, not a hardcoded list:

| Path/name signal | Likely role | Update caution |
|-----------------|-------------|----------------|
| `CLAUDE.md`, `AGENTS.md`, `GEMINI.md` | Agent instructions | Agents act on stale info immediately — high priority |
| `README.md` | Entry point | High visibility |
| `CHANGELOG*`, `RELEASE_NOTES*` | Change history | Usually append-only |
| `docs/`, `doc/` | Reference docs | Check all that mention the topic |
| `SPEC*`, `DESIGN*`, `ARCHITECTURE*` | Contracts | Changes here affect implementations |
| `DECISION*`, `decision*` | Decision records | Historical entries stay; add new ones |
| `output/`, `results/`, `reports/` | Generated artifacts | Check if auto-generated before editing |
| `archive/`, `attic/`, `legacy/` | Historical | Only update if explicitly requested |

**Key rule:** If a file exists in the inventory and mentions the relevant concept, it's in scope. No file gets skipped just because it wasn't in a predefined list.

### Step 2A: Audit the Root Documentation Surface

Apply this check when creating or relocating documents, or changing root entry points or the documentation index; other changes follow the existing document ownership.

Treat the repository root as a small public interface, not a storage location for every Markdown note.

- Read the project-level `AGENTS.md` or equivalent and derive the allowed root-document set from its explicit conventions. Do not impose one universal filename list across repositories.
- Keep only discovery files, human entry points, and explicitly canonical project records at root. Put research plans, method notes, terminology reviews, literature evidence, report-design notes, and other topic material under `docs/<domain>/` or the project's existing documentation directory.
- Maintain one documentation index such as `docs/README.md`. Every topic document must be reachable from that index; supporting evidence may sit behind a canonical topic page when that keeps the index smaller.
- Before creating a new root-level Markdown file, classify its role. If it is not part of the project's root contract, place it in the documentation directory and register it in the index.
- When relocating documents, update current entry points and live references. Preserve historical `CHANGELOG*` and `DECISION*` text, and append a migration entry instead of rewriting old paths.

### Step 3: Determine Scope

Use changes to locate the modules to inspect, then reconcile their documentation against the current implementation. Existing documentation is a claim to verify, not a trusted baseline; correct older factual drift found in the selected modules as well as facts introduced by the latest diff.

**Resolve the entry scope:** reuse the user's requested scope and the active task. For uncommitted work, include staged and unstaged changes and relevant untracked files. For a commit, range, branch or PR, use the resolved revisions rather than assuming `HEAD~1`. For module or consistency requests, inspect the named area even without a code diff. Ask only when material scope information is still missing. Renames, moves and deletions include both the old and new owners and live references to the old location.

**Read current modules and the complete instruction chain:**

1. Map changed paths or concepts to the modules that own their behavior. Read root instructions and every applicable ancestor `AGENTS.md` through the nearest module rules; also identify relevant descendant rules from the complete inventory. Directory ancestry determines instruction inheritance. Code dependencies are a separate relationship used to expand the impact scope.
2. Follow the project's code-location guidance. When `.codegraph/` exists, reach for an available CodeGraph MCP tool (such as `codegraph_explore`) or `codegraph explore` before grep or source-file reads to inspect responsibilities, public entry points, callers, dependencies and data flows. Without an index, skip CodeGraph. If tools are unavailable or an index is stale/incomplete, read the specific current files needed to fill the gaps and use the project's fallback tools; record unresolved relationships. Installing tools or initializing/rebuilding an index follows project authorization rules.
3. Read the selected modules' current implementation and relevant callers, tests and configuration to establish their responsibilities, public contracts, dependency direction, data flow, persistence and failure behavior. Check the whole module `AGENTS.md` against that evidence, including unchanged factual descriptions. Report implementation violations of safety or accepted architectural rules separately; do not rewrite a hard rule merely to legitimize violating code.
4. Expand to related modules when a shared contract, dependency, data flow or ownership change reaches them. A parent-rule change requires checking all inheriting descendant instruction files. Module-local changes require checking the nearest rules and every ancestor that describes the affected facts; update only documents whose claims or contracts need correction.

Use this impact map to find additional projections, not as a substitute for reading the current module:

| Code changed | Docs likely affected |
|---|---|
| Routes / handlers / tools | Transport-layer AGENTS.md, API reference in README |
| Services / modules (new/removed) | Module AGENTS.md + parent AGENTS.md, architecture doc |
| Database / ORM models | ER diagram, data-layer docs |
| Config / settings | CLAUDE.md / GEMINI.md facts, README setup section |
| Composition root / DI | Architecture doc, diagrams |
| New directory | Parent navigation or file trees that cover that area |
| Schema / entity files | Data contract docs, architecture doc |

**Concept-driven** — search all variants of the concept in Step 4, then apply the same current-module and instruction-chain checks to the owners found. Search hits alone do not establish what the modules currently do.

The number of affected files alone does not require renewed approval. Continue work within the established scope. For generated documentation, use its known authoritative source when that work is authorized; otherwise report the artifact as excluded or the missing source decision as pending.

## Phase 2 — Verify

Compare current implementation and documents in the impact scope; inventory alone does not require reading unrelated documents.

### Step 4: Search All Variants (concept-driven mode)

Grep for every reasonable variant of the concept/term:

```
Grep pattern="variant1|variant2|variant3" glob="*.md" output_mode="content" -n
```

Include:
- Exact term and common misspellings/typos
- Abbreviations and full forms
- Translated equivalents (if multilingual project)
- Hyphenated / spaced / camelCase variants

### Step 5: Cross-Reference Check

For each document in the impact scope, verify:

1. **Terminology** — same concept, same name across files?
2. **Facts** — do claims, examples, numbers, dates, paths and commands match current evidence?
3. **References** — do file paths and cross-references still exist on disk?
4. **Contradictions** — does one doc say X while another says Y about the same thing?
5. **Completeness** — does current implementation reveal missing responsibilities, public contracts, boundaries or important flows that belong in this document? Assess coverage by its purpose and explicit promises: a complete API reference or inventory must be complete; an overview or navigation tree may be selective. Verify existing counts against the same defined set rather than adding counts or exhaustive private-file/helper lists by default.

Output a verification report:

```
一致性检查:
✅ 一致: {concept} 在 {n} 个文件中使用相同表述
⚠️ 不一致: {file_A} 用 "{term_A}", {file_B} 用 "{term_B}" (行 {line_A}, {line_B})
❌ 矛盾: {file_A}:{line_A} 说 X, {file_B}:{line_B} 说 Y
❓ 失效引用: {file}:{line} 引用了 {path}, 该路径不存在
```

### Step 6: Present Findings — Resolve Open Decisions

Report the findings and continue factual corrections covered by the current or prior authorization. Reuse accepted scope and decisions; a review-only request remains report-only.

Ask only when a necessary decision remains unresolved: conflicting authoritative rules, a proposed contract change outside the accepted task, or work outside the authorized scope or protected-record permissions. Explain the evidence and concrete options. Do not ask again merely because verification finished or many files are affected.

Complete independent authorized work while recording dependent items as pending. Apply no edit that depends on an unresolved decision, and do not claim the pending scope is complete.

## Phase 3 — Update

### Step 7: Edit

**Order:** high-visibility files first (agent configs, entry points), reference docs second, generated artifacts and history last.

Use Step 5's evidence to make the smallest correction or addition needed for each document's role:

| Document | Coverage to maintain |
|---|---|
| Agent instructions (`AGENTS.md` / `CLAUDE.md` / `GEMINI.md`) | Calibrate the whole selected module document as established in Step 3; preserve inherited/local contracts and useful navigation. |
| Architecture | Responsibilities, ownership, allowed dependencies, boundaries and important data flows at the stated architectural level. |
| API / configuration reference | Public fields, options, defaults, behavior and failure contracts within its stated scope; update examples and migration guidance when affected. |
| Diagrams | Components, relationships and steps needed to explain the stated layer or flow; ER diagrams cover their declared schema. Update an existing maintained date when the diagram changes. |
| README | User-facing capabilities, setup, entry points and architecture summary; keep overview trees selective unless explicitly exhaustive. |
| Changelog / release notes | Append structural or user-visible changes when authorized by the task or project rules; preserve historical entries. |

#### Editing principles

1. **Remove duplication before adding text** — if two docs say the same thing, keep it in the canonical one and add a pointer in the other
2. **Prefer pointers to canonical docs over copied detail** — "See `docs/ARCHITECTURE.md` for details" beats copying the full table
3. **Keep root-level docs readable in one screen** — if a section grows into a manual, move it deeper
4. Apply minimal, precise changes — don't rewrite entire sections for a single fact update
5. Use `replace_all: true` for mechanical replacements across a file
6. For nuanced changes, edit specific sections to preserve context

**Hard exclusions — never edit these without explicit user approval:**
- `DECISION*`, `CHANGELOG*`, `RELEASE_NOTES*` — historical records; terminology in past entries is part of the historical record, not an error to fix
- `archive/`, `attic/`, `legacy/` — retained for provenance
- Auto-generated output files (`output/`, `results/`) — edit the pipeline, not the artifact

Report inconsistencies in these files and preserve protected content unless the specific edit is already explicitly authorized and consistent with project rules. Reuse that authorization rather than asking again. Mark untouched artifacts as "excluded (historical)" or "excluded (auto-generated)" with the reason; update an authorized generating source instead of editing its output.

### Step 8: Verify

Maintain a per-file coverage ledger for every current `AGENTS.md` in the discovery inventory and every other document in the affected scope. Each path has exactly one status:

- **Updated:** corrected and verified against current evidence.
- **Checked unchanged:** relevant implementation and document claims were checked; no correction was needed.
- **Not affected:** outside this task's impact scope, with the reason recorded; this is not a claim that its contents were verified.
- **Excluded:** protected or explicitly excluded by the user, with the reason recorded.
- **Pending:** unread, unverified, blocked by an open decision, or affected by an unsuccessful check.

Reconcile the final discovery and impact sets with the ledger: no missing or duplicate paths, and added, removed or moved documents accounted for. Every edited document must have a corresponding updated entry. Evidence is required for updated/checked entries; reasons are required for not-affected/excluded entries. Derive report counts from this same ledger. Pending entries prevent a completion claim for their scope; report exclusions explicitly rather than implying whole-project correctness.

Reuse Step 3–5 evidence whose inputs are unchanged; recheck edited claims and affected references, examples, counts and diagram coverage against the criteria already established there. Inspect every changed document's diff for unintended changes. For terminology changes, rerun Step 4's search outside protected exceptions; for creation or relocation, verify navigation and the applicable Step 2A conventions. Use available focused link, documentation-build or example checks when relevant to the change.

An empty lookup, failed tool, missing file or unexecuted check is not evidence of success; resolve it against the expected scope or mark the entry pending.

### Step 9: Report

```
文档同步报告:
- 触发模式: {commit-driven / concept-driven}
- 变更类型: {what changed}
- 扫描文件: {n} 个
- 逐份覆盖: {file → updated / checked unchanged / not affected / excluded / pending; evidence or reason}
- 涉及更新: {n} 个文件
  - 已编辑: {list}
  - 跳过(自动生成): {list}
  - 跳过(历史记录): {list}
  - 跳过(用户排除): {list}
- 验证: {pass / incomplete / fail — list pending files, open decisions and unsuccessful checks; state the completed scope}
- 各关注点的规范文档: {which doc is now canonical for each concern}
```

## Project-Specific Customization

If the project has a local `repo-docs` skill or project-level documentation conventions in `AGENTS.md`, **those conventions take precedence** over this generic skill. Specifically:

- If the project defines a canonical split (which doc owns what), follow it strictly
- If the project says "root AGENTS.md stays under N lines", respect that limit
- If the project has specific file naming or section ordering, match it
- Always check `AGENTS.md` for project-specific documentation rules before editing
