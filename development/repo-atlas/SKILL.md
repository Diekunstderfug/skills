---
name: repo-atlas
description: Initialize or comprehensively refresh a repository's hierarchical AGENTS.md knowledge base using the OMO init-deep workflow. Use for repository-wide agent guidance, rather than routine local documentation edits.
---

# Repo Atlas

Use the four-stage workflow in [the pinned OMO init-deep reference](references/omo-init-deep.md): discovery and analysis, scoring and location decisions, generation, review. Read that reference and all applicable project instructions before starting. This entrypoint adapts the workflow across agent harnesses; it does not replace its four stages.

Source: `lazycodex-ai` **5.1.69**, [upstream](https://github.com/code-yeongyu/oh-my-openagent). The reference is an unchanged copy of the validated Codex init-deep skill. The complete upstream root license is [LICENSE.omo.md](references/LICENSE.omo.md) (Sustainable Use License). Packaging modification notice: repo-atlas adds this cross-harness wrapper and includes locally adapted role snapshots. On Codex, the explorer sets its model and reasoning effort in its role file and the writer inherits Codex subagent defaults; other harnesses adapt the same role contracts to their native subagent tools. The workflow reference and license are upstream copies.

## Scope and existing guidance

- User scope and applicable root/owner rules take precedence over upstream templates and size targets. Default to **update**. Inventory and read existing AGENTS.md at every depth, including beyond the proposed creation depth; account for each existing file in the outcome.
- Preserve hard rules, ownership, safety and data boundaries. When evidence is insufficient, retain existing guidance or mark the fact unknown. Trace moved or shortened rules to their destination; line limits never justify losing a rule. Use create-new only when explicitly requested, after reading existing guidance and preserving its constraints.
- Distinguish active source and owner documentation from historical, generated and tool-state trees. Record those trees separately; they do not automatically become generation targets. Follow the repository's CodeGraph rules when an index exists; creating an index requires authorization.
- Route ordinary local documentation maintenance through the project's existing owner workflow (such as repo-docs), without starting this repository-wide process.
- Permission to edit AGENTS.md covers the requested documentation scope only. Application changes, global configuration, role installation, commits and publication require their own authorization.

## Harness assembly

- Treat the bundled [explorer snapshot](roles/explorer.toml) (read-only discovery) and [worker snapshot](roles/lazycodex-worker-medium.toml) (scoped writing) as the two role contracts:
  - **Codex (`spawn_agent` / `multi_agent_v1.spawn_agent` with `agent_type`)**: use the exact installed roles **explorer** and **lazycodex-worker-medium**, synchronized as regular files (Skillshare extras `copy` mode; symlinked TOMLs can fail at spawn time). If either installed role is unavailable on Codex, report the integration gap before delegation rather than substituting generic `worker` or `default`.
  - **Other harnesses (Antigravity, Claude Code, OpenCode, Pi/OMP, etc.)**: map discovery and writing to native subagent tools—preferring read-only subagents or scoped dynamic definitions for discovery and write-capable scoped subagents for generation—passing the role instructions explicitly. If the harness exposes no subagent tool, run discovery and writing directly in the main session and disclose single-agent execution.
- Start children with fresh context (`fork_turns: "none"`, `fork_context: false`, or the harness equivalent). Give each child its task, owner paths, applicable rules, relevant source context and acceptance criteria explicitly. Inherit default or role-defined model and reasoning settings without per-call overrides; preserve the main session's settings and never alter global configuration or install roles unprompted.
- Translate upstream OpenCode/Codex tool examples to the active harness's native tools instead of calling absent APIs. For Codex's flat spawn tool, supply `task_name`, exact `agent_type`, `message` and `fork_turns: "none"`.
- Run independent discovery alongside the main analysis. Size concurrency to actual free slots and distinct ownership; merge duplicate investigations and add agents only for independent uncovered work. Treat upstream per-file agent counts as scale signals, rather than mechanical quotas.
- Map `Read`, `Edit` and `Write` to native file reading, patching and creation. Check existence first: patch existing files and create only missing files.
- Map `TodoWrite` to the native plan/checklist tool when exposed (`TodoWrite`, `update_steps`, etc.), tracking all four stages live. Otherwise record the four stages and their pending/in-progress/completed status in local evidence, and disclose the local substitute.
- Use available code-intelligence tools (LSP, installed `ast-grep`, and an existing CodeGraph index when present) alongside source inspection; verify `sg` is `ast-grep` rather than Linux shadow's group-switch binary. When LSP is absent, mark reference centrality **unmeasured**. Report any missing capability and resulting limits without inventing measurements or installing tools.
- If `omo-agent-toolkit` is available, use its active `currentAttemptDir` for evidence; otherwise use a local `.omo/evidence/` directory. Toolkit availability is not a reason to install it or change global configuration.

## Acceptance

Capture the before/after document inventory and exact created/updated/retained file sets, verify all local links and hard-rule preservation, and check that every changed file is within scope. Fail validation for missing files, missing checks or unexplained rule loss. Report the four-stage outcome, delegation mode, artifact paths and any tool or measurement gaps separately; generated documents alone do not prove those capabilities ran.
