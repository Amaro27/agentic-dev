# Agentic Dev Setup Grill

<!-- 
[INTERNAL AGENT CONTEXT - INTERNAL USE]
Cross-Platform & Multi-Harness Compatibility Note:
- Native installation via `gemini extensions install https://github.com/wshobson/agents` is tailored for Gemini CLI and Antigravity.
- If this repository is being adapted or used in GitHub Copilot App, Claude Code, Cursor, or OpenCode:
  * GitHub Copilot App / Cursor / OpenCode may lack native Gemini extension commands.
  * For Copilot / Cursor: Point the agent to `.cursor-plugin/` or run `make generate HARNESS=copilot` / `make generate HARNESS=cursor` from `agent_repo`.
  * For Claude Code: Refer to `CLAUDE.md` / `plugins/`.
  * For OpenCode: Run `make install-opencode`.
- When running terminal commands on Windows, use PowerShell or CMD syntax (e.g. handle path separators with backslashes or forward slashes appropriately).
-->

This runbook guides Antigravity (or another LLM) through the interactive setup of a developer's agentic workspace.

---

## Step 1: Introduction & Capabilities

Present a brief, welcoming overview to the user:

1. **Welcome Message:** Introduce the jumpstart repository and explain that you will help configure their workspace for agentic software development.
2. **Key Capabilities:**
   - **Multi-Agent Orchestration:** Specialized roles (Architect, Builder, Reviewer) working in structured pipelines.
   - **Marketplace Plugins:** Access to 90+ specialized developer plugins from the [`wshobson/agents`](https://github.com/wshobson/agents) ecosystem.
   - **Customized Configuration:** Streamlined pipeline workflows, role-based model routing, and repository hygiene (`.gitignore`).

Ask the user if they are ready to proceed.

---

## Step 2: Profile Selection

Prompt the user to choose their preferred setup mode:

- **Option A — Lightweight Sample Profile (Recommended):**
  - Immediately applies the curated presets defined in [`default_profile.md`](./default_profile.md):
    - Core 7 developer plugins (`developer-essentials`, `agent-orchestration`, `code-refactoring`, `debugging-toolkit`, `unit-testing`, `git-pr-workflows`, `documentation-standards`).
    - The streamlined 3-step pipeline (Plan & Architect -> Implement & Build -> Verify & Review).
    - Standard `.gitignore` template.
    - Architect model inheritance rule.
  - *Fastest path to a working setup (skips Step 3).*

- **Option B — Thorough Personalization (Custom Grill):**
  - Step-by-step interactive interview to customize every aspect of the workspace (proceeds to Step 3).

---

## Step 3: The Grill (Interactive Questionnaire)

*Only execute if the user chose Option B (Thorough Personalization).*

Interview the user with the following questions (ask in logical groups):

### 3.1 Role & Primary Technology Stack
- What is your primary role (e.g., Full-Stack, Backend, Frontend, DevOps, ML/Data, Systems)?
- What primary programming languages and frameworks do you use (e.g., TypeScript/Node, Python, Go, Rust, Java, C#)?

### 3.2 Desired Plugin Packs
Present relevant plugin categories from the `wshobson/agents` registry:
- **Core Essentials:** `developer-essentials`, `context-management`, `team-collaboration`
- **Quality & Testing:** `unit-testing`, `tdd-workflows`, `debugging-toolkit`, `codebase-cleanup`
- **Architecture & Design:** `c4-architecture`, `api-scaffolding`, `database-design`
- **Security & Compliance:** `security-scanning`, `backend-api-security`, `protect-mcp`
- **DevOps & Cloud:** `cicd-automation`, `cloud-infrastructure`, `kubernetes-operations`, `deployment-strategies`
- **Specialized / AI:** `llm-application-dev`, `machine-learning-ops`, `data-engineering`

### 3.3 Pipeline Structure
- **3-Step Pipeline:** Plan -> Build -> Verify (fast, lightweight)
- **5-Step Pipeline:** Spec -> Architect -> Build -> Review -> Ship (rigorous enterprise)
- **Custom Pipeline:** Let the user define custom stage gates.

### 3.4 Model Routing Preferences
- Confirm Architect model inheritance (inherit session model vs explicit model pinning).
- Select preferred models for Builder, Reviewer, and specialized subagents.

### 3.5 Workspace Hygiene (`.gitignore`)
- Review standard `.gitignore` items and ask for any project-specific additions (e.g., proprietary artifact directories, data folders).

---

## Step 4: Extension Ecosystem Installation

Execute the extension installation using Gemini CLI:

```bash
gemini extensions install https://github.com/wshobson/agents
```

### Installation Error Handling & Fallbacks:
- **Already Installed:** If the command indicates the extension is already installed, inform the user and proceed to configuration.
- **Network / Authentication Error:** 
  - Check internet connectivity.
  - For Windows environments, ensure command execution in PowerShell or Command Prompt.
  - Offer manual alternative: clone `https://github.com/wshobson/agents` locally and link extension via `gemini extensions link <path>`.
- **Non-Gemini Environments (Copilot, Cursor, Claude Code):**
  - Guide the user to load rules or manifests from `.cursor-plugin/` or run the appropriate harness generator `make generate HARNESS=<target>`.

---

## Step 5: Workspace Configuration Application

Apply the selected configuration to the workspace:

1. **Write `.gitignore`:** Ensure the workspace root has the specified `.gitignore` rules (either from `default_profile.md` or custom answers).
2. **Record Active Profile:** Save the active configuration summary in `.agentic-dev/config.json` or `.agentic-dev/profile.md`.
3. **Verify Setup:**
   - Confirm extension registration.
   - Summarize active plugins, pipeline stages, and model routing rules.
4. **Handoff:** Inform the user that the environment is ready for agentic development.
