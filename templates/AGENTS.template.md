# Project Instructions (`AGENTS.md`)

> **Autonomy Level:** `Level 2` *(Options: `Level 1` Read-Only | `Level 2` Supervised Contributor | `Level 3` Autonomous Collaborator)*

## 1. Project Purpose & Context
- **Overview:** Briefly describe what the project does in 2–3 sentences.
- **Current Phase:** State the active milestone or development stage.

## 2. Verified Tech Stack
- **Language & Runtime:** e.g., C# / .NET 10, TypeScript (ES2022) / Node 22
- **Frameworks & UI:** e.g., .NET MAUI (Android, iOS), Vanilla DOM
- **Testing:** e.g., xUnit, Vitest
- **Package Manager:** e.g., NuGet, npm

## 3. Repository Layout & Module Boundaries
- `src/Core/`: Domain rules and core business logic (zero UI or network dependencies).
- `src/App/`: User interface and platform-specific wiring.
- `tests/`: Automated unit and integration tests mirroring `src/`.
- `docs/`: Architecture specs, decision logs, and roadmaps.
- **Do not touch manually:** `bin/`, `obj/`, `dist/`, generated artifacts.

## 4. Architectural Rules & Coding Conventions
- **Separation of Concerns:** Keep domain logic strictly isolated from UI and infrastructure layers.
- **Naming Conventions:** e.g., `PascalCase` for types/methods, `_camelCase` for private fields, `kebab-case` for web assets/files.
- **Dependencies:** Do not introduce external packages, SDKs, or backend services without explicit developer approval.
- **Approved Decisions:** Reference `docs/DECISIONS.md` (or ADR folder) as binding project requirements.

## 5. Build, Lint & Test Commands
- **Build:** `<insert exact build command, e.g., dotnet build>`
- **Run All Tests:** `<insert exact test command, e.g., dotnet test>`
- **Run Single Test / Filter:** `<insert targeted test command>`
- **Lint / Format Check:** `<insert linter command>`

## 6. Security & Data Protection
- Never commit secrets, API keys, certificates, or `.env` files.
- Never serialize or expose internal domain secrets across client/network boundaries.
- Validate all external inputs at trust boundaries.

## 7. Known Status, Gaps & Open Items
- **Implemented:** List core modules already working in code.
- **Planned / In Progress:** List upcoming milestones or features under active development.
- **Needs Confirmation:** List any documented rules or behaviors awaiting developer clarification.

## 8. Documentation & Git Hygiene
- Keep `README.md`, specifications, and roadmaps synchronized whenever behavior changes.
- Always check `git status` before editing files and preserve uncommitted local work.
- Never execute `git merge`, `git push`, tags, or deployments.
