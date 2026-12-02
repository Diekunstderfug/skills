---
name: repo-atlas
description: Initialize or comprehensively refresh a repository's hierarchical AGENTS.md knowledge base using the OMO init-deep workflow. Use for repository-wide agent guidance, rather than routine local documentation edits.
metadata:
  targets: [codex]
---

# Repo Atlas

Use the four-stage workflow in [the pinned OMO init-deep reference](references/omo-init-deep.md): discovery and analysis, scoring and location decisions, generation, review. Read that reference and all applicable project instructions before starting. This entrypoint assembles the workflow for Codex; it does not replace its four stages.

Source: `lazycodex-ai` **5.1.69**, [upstream](https://github.com/code-yeongyu/oh-my-openagent). The reference is an unchanged copy of the validated Codex init-deep skill. The complete upstream root license is [LICENSE.omo.md](references/LICENSE.omo.md) (Sustainable Use License). Packaging modification notice: repo-atlas adds this Codex wrapper and includes locally adapted role snapshots. The explorer sets its model and reasoning effort in its role file, and the writer inherits the Codex subagent defaults. The workflow reference and license are upstream copies.

## Scope and existing guidance

- User scope and applicable root/owner rules take precedence over upstream templates and size targets. Default to **update**. Inventory and read existing AGENTS.md at every depth, including beyond the proposed creation depth; account for each existing file in the outcome.
- Preserve hard rules, ownership, safety and data boundaries. When evidence is insufficient, retain existing guidance or mark the fact unknown. Trace moved or shortened rules to their destination; line limits never justify losing a rule. Use create-new only when explicitly requested, after reading existing guidance and preserving its constraints.
- Distinguish active source and owner documentation from historical, generated and tool-state trees. Record those trees separately; they do not automatically become generation targets. Follow the repository's CodeGraph rules when an index exists; creating an index requires authorization.
- Route ordinary local documentation maintenance through the project's existing owner workflow (such as repo-docs), without starting this repository-wide process.
- Permission to edit AGENTS.md covers the requested documentation scope only. Application changes, global configuration, role installation, commits and publication require their own authorization.

## Codex assembly

- Use the exact installed roles **explorer** for discovery and **lazycodex-worker-medium** for writing. The bundled [explorer snapshot](roles/explorer.toml) and [worker snapshot](roles/lazycodex-worker-medium.toml) document their expected configuration; they are not automatically installed. If either role is unavailable, report the integration gap before delegation; do not substitute a generic role or alter role configuration.
- Synchronize native role TOMLs as regular files (Skillshare extras `copy` mode). Codex can discover a symlinked role yet reject it at spawn time; role metadata alone is not a successful routing check.
- Start children with fresh context (`fork_turns: "none"` or the active harness equivalent). Give each child its task, owner paths, applicable rules, relevant source context and acceptance criteria explicitly. Inherit the role's model and reasoning settings without per-call overrides. Preserve the main session's current model and reasoning settings; this workflow does not change global settings.
- Match the actual spawn schema. For a flat Codex spawn tool, supply `task_name`, the exact `agent_type`, `message` and fresh-context setting. Translate upstream OpenCode/V1 examples to available native tools instead of calling absent APIs.
- Run independent discovery alongside the main analysis. Size concurrency to actual free slots and distinct ownership; merge duplicate investigations and add agents only for independent uncovered work. Treat upstream per-file agent counts as scale signals, rather than mechanical quotas.
- Map `Read`, `Edit` and `Write` to native file reading, patching and creation. Check existence first: patch existing files and create only missing files.
- Map `TodoWrite` to the native plan tool when exposed, tracking all four stages live. Otherwise record the four stages and their pending/in-progress/completed status in local evidence, and disclose that this was a local substitute rather than a native TodoWrite call.
- Use available LSP and installed ast-grep with source inspection. When LSP is absent, use installed ast-grep and source evidence and mark reference centrality **unmeasured**. If another required capability is missing, report the gap and resulting limits; do not invent measurements or install tools.
- If `omo-agent-toolkit` is available, use its active `currentAttemptDir` for evidence; otherwise use a local `.omo/evidence/` directory. Toolkit availability is not a reason to install it or change global configuration.

## Acceptance

Capture the before/after document inventory and exact created/updated/retained file sets, verify all local links and hard-rule preservation, and check that every changed file is within scope. Fail validation for missing files, missing checks or unexplained rule loss. Report the four-stage outcome, artifact paths and any tool or measurement gaps separately; generated documents alone do not prove those capabilities ran.
