# sdd-engineering

Spec-driven development (SDD) workflow for Claude Code: spec → plan → implement → verify → retro. The plugin ships the workflow agents and the orchestration/retro skills; stack-specific engineering skills and the read-only review/research agents come from its dependency plugins.

## The SDD pipeline

```mermaid
flowchart LR
    A[spec-creator] -->|docs/specs/SPEC-*.md| B[implementation-planner]
    B -->|docs/plans/*.md| C[run-plan orchestration]
    subgraph C_[run-plan]
        C --> D[implementer waves]
        D --> E[test-writer gap pass]
        E --> F[green barrier: tests + typecheck]
        F --> G[architecture-reviewer ∥ plan-verifier]
        G --> H[triage + bounded fix loop]
    end
    H --> I[final report]
    I -.-> J[workflow-retro]
```

1. **`spec-creator`** turns a feature request into a reviewable spec (default convention: `docs/specs/SPEC-<feature>.md`).
2. **`implementation-planner`** turns an approved spec into a phased Development Plan with a traceability matrix (default convention: `docs/plans/<feature>.md`).
3. **`run-plan`** (skill) executes an approved plan end-to-end: parallel `implementer` waves per phase → one `test-writer` gap pass → a green barrier (tests + typecheck must pass) → parallel read-only review by `architecture-reviewer` and `plan-verifier` → a bounded fix loop (max 2 iterations) → a final report. It never commits, pushes, or opens PRs.
4. **`workflow-retro`** (skill) measures how the run actually went — true token/tool/duration/parallelism metrics from session journals — and turns findings into concrete optimization actions.

## Components

### Agents (5)

| Agent | Role |
|---|---|
| `spec-creator` | Produces the feature spec from a request; preloads `sdd-engineering:mermaid-diagram` for diagrams |
| `implementation-planner` | Produces the phased Development Plan + traceability matrix from a spec |
| `implementer` | Implements one plan phase (code + targeted tests) inside its disjoint scope |
| `test-writer` | Post-implementation gap pass: writes only the missing/thin tests from the traceability matrix |
| `plan-verifier` | Read-only audit of the implementation against the plan; returns the RTM with verdicts |

### Skills (4)

| Skill | Purpose |
|---|---|
| `run-plan` | Orchestrates the whole pipeline over one approved plan (hard gate: plan file required) |
| `workflow-retro` | Post-run retrospective: journal-based metrics, insights, trend ledger |
| `engineering-insights` | Captures durable, non-obvious engineering knowledge into the host project's insights file |
| `mermaid-diagram` | Mermaid diagram authoring guide + templates (supporting skill) |

## Dependencies — install these FIRST

Claude Code does **not** auto-install plugin dependencies. The `dependencies` field in `plugin.json` is a declarative contract; you must install each one yourself, from the same marketplace, **before** installing this plugin:

```
/plugin install engineering-paved-path@dev-digest-ai-marketplace
/plugin install research-tools@dev-digest-ai-marketplace
/plugin install architecture-review@dev-digest-ai-marketplace
/plugin install sdd-engineering@dev-digest-ai-marketplace
```

| Dependency | Provides | Used by |
|---|---|---|
| `engineering-paved-path` (`^1.0.0`) | Stack skills: React/Next/Fastify best practices, onion architecture, testing, security, TypeScript | `implementer`, `architecture-reviewer`, spawn prompts |
| `research-tools` (`^1.0.0`) | `researcher` agent (read-only codebase/web research) | planning and spec stages |
| `architecture-review` (`^1.0.0`) | `architecture-reviewer` agent | `run-plan` Stage 4 review |

Without them, `run-plan` cannot spawn `architecture-reviewer`/`researcher`, and the implementer agents lose their paved-path skills.

## Required inputs

- **`run-plan` requires an existing, approved plan file** — this is a hard gate: no plan, no run. Produce one with `implementation-planner` first and pass its path explicitly.
- `workflow-retro` needs session journals on the machine where the run happened (deep mode); otherwise it falls back to labeled lower-bound in-context estimates.

## Path conventions (defaults — every one overridable by the caller)

| Artifact | Default convention |
|---|---|
| Specs | `docs/specs/SPEC-<feature>.md` |
| Plans | `docs/plans/<feature>.md` |
| Retro reports + ledger | `docs/retros/` |
| Engineering insights log | `docs/engineering-insights.md` |

These are conventions of the skills, not hard requirements: pass an explicit path (spec path, plan path, retro dir, insights file) in the invocation to override any of them. Test/typecheck commands and environment constraints always come from the host project's `CLAUDE.md`.

## What this plugin executes

- `run-plan` spawns subagents (write access within the plan's scope) and runs the host project's test/typecheck commands. It never commits, pushes, publishes, or runs database migrations — migrations are only ever flagged for the user.
- `workflow-retro` runs a bundled read-only Python script (`skills/workflow-retro/scripts/retro_metrics.py`, stdlib only) that parses Claude Code session journals under `~/.claude/projects/` and prints JSON metrics; it writes reports only under the retro directory.
- `engineering-insights` writes only to the host project's insights file.
- `mermaid-diagram` executes nothing; it optionally suggests the `mmdc` CLI if you have it.
