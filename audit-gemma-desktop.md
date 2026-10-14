You are conducting a deep, comprehensive technical bug audit of the Open Gemma Project repository.

## Objective

Go deeply through the codebase and audit all major component areas to find real, concrete software bugs. Do not rely on surface-level skimming—trace execution flows, state transitions, error paths, concurrency/lifecycle edges, and cross-package contracts on your own.

Do **not** modify any product source code, tests, or configuration files during this audit. Do **not** launch live local-model inference runs. Do **not** read or inspect any existing files inside the `bugs-triage/` folder so your audit remains strictly independent.

## Component Areas to Audit

Discover the repository structure on your own and thoroughly audit each of the following component areas:

1. **Shared SDK Core & Session Engine**
   - Session lifecycle, turn execution and cancellation, streaming event emission, conversation history and compaction, system prompt composition, approval policies, and build-mode verification/finalization contracts.
2. **Gemma-Optimized Agent Loop & Model Profiles**
   - Agent loop orchestration, tool-call parsing and normalization (including native tool call formats, fallback parsing, and malformed/drift output handling), model capability and profile resolution, thinking/reasoning configuration, and multimodal content/attachment preparation.
3. **Model Runtime & Discovery Adapters**
   - Separation and interaction between inference adapters and model discovery providers across supported local and remote backends (Ollama, LM Studio, llama.cpp, LiteRT-LM, oMLX, and Gemini), streaming transport handling, context window sizing, warm-loading/residency lifecycle, and runtime error recovery.
4. **Shared Tools, Web Access & Research Pipeline**
   - Workspace file reading, editing, and shell execution tools, batch tool execution, direct URL fetching, grounded web search, multi-step research orchestration, and document/PDF extraction.
5. **Headless CLI & Interactive Terminal UI**
   - Command-line argument handling, headless execution and metrics, interactive TUI state management and rendering, session persistence and resumption, diagnostic trace recording, and Agent Client Protocol (ACP) integration.
6. **Desktop Main Process & IPC Orchestration**
   - Electron main-process lifecycle, IPC channel registration and domain service boundaries, project-scoped vs. global session persistence, interrupted-turn recovery, atomic file persistence, workspace file watching, and environment/doctor diagnostics.
7. **Desktop Browser Surfaces, CoBrowse & Chrome DevTools Integration**
   - Managed scripted browser tool, visible in-app Project Browser, human-assisted CoBrowse mode (mode-enforced tool routing, control handoffs, and hidden resume turns), and live Chrome DevTools MCP integration.
8. **Voice Mode, Local Speech, Read-Aloud & Multimodal Attachments**
   - Real-time voice mode session management and tool integration, local speech-to-text runtime and server lifecycle, local text-to-speech read-aloud pipeline, screen capture, and attachment processing.
9. **Skills, User Memory, Automations & Desktop UI State**
   - User-curated memory and skills loading/isolation, scheduled automations, global Assistant Chat and menu-bar popup surfaces, integrated terminal/PTY session management, and renderer state synchronization across sessions and windows.

## What Counts as a Bug

Focus on substantive defects with real behavioral impact, such as:
- Logic bugs, broken invariants, or incorrect edge-case handling
- Race conditions, stale closures, out-of-order async updates, or cancellation/cleanup leaks
- Unhandled exceptions, silent failures, or corrupted persisted state
- Cross-layer contract mismatches (e.g., between SDK, CLI, main process, preload, and renderer)
- Security, permission, approval, or mode-isolation bypasses
- Resource leaks (subprocesses, timers, file handles, event listeners, browser views, audio/speech streams)

Avoid reporting purely stylistic preferences, minor documentation typos, or hypothetical feature requests.

## Output Instructions

1. Determine your assigned model name and audit date by running `printenv AUDIT_MODEL_SLUG AUDIT_DATE` in the shell.
2. Write your complete bug triage report to:
   `bugs-triage/<AUDIT_MODEL_SLUG>-<AUDIT_DATE>.md`
   (If those environment variables are not set, use your model name in lowercase kebab-case and today's `YYYY-MM-DD` date.)
3. Structure your report clearly with:
   - **Audit Summary**: Overview of components audited, total bug count, and breakdown by severity (`Critical`, `High`, `Medium`, `Low`).
   - **Detailed Bug Findings**: For each bug, assign a sequential ID (`BUG-01`, `BUG-02`, ...) and document:
     - **Title**
     - **Severity** (`Critical` | `High` | `Medium` | `Low`)
     - **Component Area**
     - **Location** (file path and function/class/line range you identified)
     - **Description & Root Cause** (exact mechanism of the defect)
     - **Trigger / Reproduction Scenario** (how this manifests in practice)
     - **Impact**
     - **Suggested Fix**
