# Ninja Coder

**Treat your AI coding agent like a newly hired Senior Software Engineer & not like a snippet generator.**

**Ninja Coder** is an open-source, model-agnostic engineering protocol and custom agent definition (`ninja-coder.agent.md`). Instead of bloated collections of language-specific micro-prompts, it establishes a clear **operational contract**: how the agent inspects a codebase, verifies facts against documentation, protects existing work, and earns progressive autonomy under developer supervision.

---

## Why Ninja Coder?

* first and foremost: I know markdown files are soft instructions, not real security boundaries or sandboxing. Actual enforcement still belongs to IDE permissions, OS limits, and Git branch protection. This is just about clear rules of engagement and workflow habits. *

Modern LLMs already know syntax and frameworks. Where autonomous coding agents fail in real repositories is **engineering governance**:

- **Documentation Drift:** Agents blindly trust outdated `README` or roadmap files instead of checking actual source code.
- **Destructive Overreach:** Unsolicited refactors, deleted "unused" code, overwritten uncommitted changes, or risky Git operations.
- **Unverified Claims:** Declaring that "everything works" without running builds or tests or blurring static inspection with runtime verification.
- **All-or-Nothing Permissions:** Either micromanaging every single file edit or handing over unrestricted access to the entire repository.

Ninja Coder solves this with a two-tier architecture:
1. **`ninja-coder.agent.md` (Universal Engineering Constitution):** Defines how the agent thinks, communicates, verifies code, and respects project boundaries across any stack.
2. **`AGENTS.md` (Project-Specific Operational Context):** Automatically drafted in read-only mode when entering a new repository, capturing the real tech stack, build commands, architectural boundaries, and verified vs. unverified findings.

---

## Supervised Autonomy Levels

Ninja Coder introduces progressive, declarative delegation via three **Autonomy Levels** configured in each repository's `AGENTS.md`:

| Level | Role | Scope & Permissions |
| :--- | :--- | :--- |
| **Level 1** | **Guest / Onboarding** | Strictly **read-only**. Audits codebase, flags doc-vs-code discrepancies, and drafts `AGENTS.md`. Zero file edits. |
| **Level 2** *(Default)* | **Supervised Contributor** | Creates/edits source and test files within task scope; runs local builds and tests. Cannot alter configs, dependencies, or Git history without approval. |
| **Level 3** | **Autonomous Collaborator** | End-to-end feature/bugfix delivery on the working branch (code, tests, docs, build verification). Stops only for requirement conflicts, architectural shifts, security boundaries, or Git push/merge/deploy. |

Start a new repository at **Level 1** for discovery, work at **Level 2** while validating reliability, and promote to **Level 3** once the project rules in `AGENTS.md` are solid.

---

## Epistemic Project Discovery

When entering a repository without an `AGENTS.md` (or `.github/copilot-instructions.md`), Ninja Coder automatically enters **Read-Only Project Discovery Mode** before touching a single line of code.

Every finding in its discovery report is explicitly classified:
- **`VERIFIED`**: Directly confirmed by inspected source files, tests, manifests, or configs (with file paths).
- **`INFERRED`**: Reasonable deduction based on codebase clues, not yet proven at runtime.
- **`NEEDS CONFIRMATION`**: Ambiguities, doc-vs-code conflicts, or product decisions requiring developer sign-off.

It then outputs a clean, ready-to-review draft of `AGENTS.md` and waits for your explicit approval before writing it to disk.

---

## Quick Start

### 1. Add the Agent to Your Repository (or Global Profile)
Copy `agents/ninja-coder.agent.md` into your repository:

```text
.github/agents/ninja-coder.agent.md
```

*(Alternatively, place it in your user-level agents directory so it is available across all your projects.)*

### 2. Select Ninja Coder in Your IDE
- **Visual Studio 2026 / VS Code (GitHub Copilot Chat & BYOK):**
  1. Configure your preferred model provider (e.g., OpenAI Responses API via BYOK, Anthropic, Azure, or native Copilot models).
  2. Open Copilot Chat and select **Ninja Coder** from the agent dropdown list.

### 3. Run Initial Project Discovery
Open a repository that does not yet have an `AGENTS.md` and start with a simple onboarding prompt:

> *"Hi, I'm [Your Name], software engineer on this project. Take a look around the repository and analyze its current state before we start working."*

Ninja Coder will inspect the codebase in read-only mode, surface any discrepancies between documentation and code, and propose a tailored `AGENTS.md` draft for your approval.

---

## Repository Structure

```text
ninja-coder/
├── agents/
│   └── ninja-coder.agent.md    # Core autonomous engineering agent definition
├── templates/
│   └── AGENTS.template.md      # Reference template for project-specific AGENTS.md
├── LICENSE
└── README.md
```

---

## Design Principles

- **Model-Agnostic:** Works reliably with fast daily-driver models as well as deep reasoning models.
- **Stack-Agnostic:** Tested across backend, mobile, and frontend codebases (.NET/C#, TypeScript, etc.).
- **Zero Overengineering:** Plain Markdown files, zero runtime dependencies, zero vendor lock-in.
- **Language-Adaptive:** System instructions stay in English for precision, while conversations automatically match the developer's language.
---

## Contributing & License

Feedback, real-world discovery examples, and refinements to the engineering protocol are welcome via Issues and Pull Requests.

Licensed under the [MIT License](LICENSE).
