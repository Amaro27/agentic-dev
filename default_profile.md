# Default Profile Configuration

This document defines the lightweight default profile template for team workspaces. When selected during the setup grill, these configurations are applied directly to your project.

---

## 1. Global `.gitignore` Template

Standard `.gitignore` rules for agentic projects to maintain repository hygiene and avoid committing temporary agent artifacts, environment caches, and dependencies:

```gitignore
# Operating System files
.DS_Store
Desktop.ini
Thumbs.db
._*
.Spotlight-V100
.Trashes

# Language & Dependency artifacts
node_modules/
dist/
build/
.sass-cache/
__pycache__/
*.pyc
venv/
.venv/
*.out

# Agent caches & session-local artifacts
.agent/
.agents/*
!.agents/plugins/
.antigravity/
.agentic-dev/cache/
docs/superpowers/
.claude/
.worktrees/
.opencode/
opencode.json
.omo/
.copilot/

# Generated harness artifacts (source lives in plugins/)
commands/**/*.toml
/commands/
/agents/
/skills/
```

---

## 2. Default Installed Plugins

The lightweight profile installs a curated suite of core plugins from the [`wshobson/agents`](https://github.com/wshobson/agents) ecosystem:

| Plugin Name | Category | Description |
|---|---|---|
| `developer-essentials` | Core Development | Essential day-to-day developer skills, terminal commands, and common utilities. |
| `agent-orchestration` | Multi-Agent Coordination | Coordinates multi-agent flows, task handoffs, and subagent management. |
| `code-refactoring` | Code Quality | Automated refactoring patterns, clean code principles, and structural improvements. |
| `debugging-toolkit` | Diagnostics & Troubleshooting | Systematic debugging, log analysis, and root-cause diagnostic workflows. |
| `unit-testing` | Test Automation | Test generation, test-driven development support, and assertion verification. |
| `git-pr-workflows` | Version Control | Automated PR preparation, commit formatting, and Git workflow assistance. |
| `documentation-standards` | Documentation | Clean documentation generation, architectural diagrams, and markdown standards. |

---

## 3. 3-Step Agentic Pipeline

The default profile uses a streamlined **3-Step Pipeline** (optimized for speed and clarity over the heavy 5-step lifecycle):

```mermaid
flowchart LR
    A["1. Plan & Architect"] --> B["2. Implement & Build"]
    B --> C["3. Verify & Review"]
```

### Stage 1: Plan & Architect
- **Agent Role:** Architect
- **Responsibilities:** 
  - Analyze problem requirements and inspect existing codebase context.
  - Formulate a precise, stepwise execution plan in `.agentic-dev/plan.md`.
  - Identify edge cases, file changes, and architectural constraints before writing code.

### Stage 2: Implement & Build
- **Agent Role:** Builder
- **Responsibilities:**
  - Execute the plan sequentially without scope creep or unrequested additions.
  - Adhere strictly to project conventions and coding standards.
  - Implement clean code with zero debug prints, no TODOs, and no commented-out blocks.

### Stage 3: Verify & Review
- **Agent Role:** Reviewer / Verifier
- **Responsibilities:**
  - Audit changes against the architectural plan and quality guidelines.
  - Execute relevant tests, linters, or manual verification steps.
  - Confirm completion and produce clean handoff notes.

---

## 4. Model Inheritance & Selection Rules

Role-based model routing optimizes performance, cost, and reasoning capacity across tasks:

- **Architect Role:**
  - **Inheritance Rule:** Inherits the session's active base model (default flagship reasoning model).
  - **Rationale:** Ensures strategic planning uses the highest-context intelligence available in the session without manual reconfiguration.

- **Builder & Worker Roles:**
  - **Selection Rule:** Configurable and selectable per workspace or task requirements.
  - **Defaults:**
    - *Builder:* High-speed code generation model or inherited primary model.
    - *Reviewer:* Analytical model for bug-finding and security audit.
    - *Tester / Diagnostics:* Fast, cost-efficient model for executing and summarizing test runs.
