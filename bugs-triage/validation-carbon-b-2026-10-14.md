# Secondary Security & Technical Audit Validation Report ("Audit of the Audit")

- **Validation Date**: `2026-10-14`
- **Repository**: `Open Gemma Project` (`gemma-sdk`, `gemma-cli`, `gemma-desktop`)
- **Evaluated Reports (Complete Runs Only — Apples-to-Apples)**:
  1. `bugs-triage/gemini-4-argon-high-2026-10-14.md` (`BUG-01` – `BUG-28`)
  2. `bugs-triage/carbon-b-2026-10-14.md` (`BUG-01` – `BUG-48`)
- **Methodology**: Every reported `BUG-XX` entry (76 entries containing 200 claimed sub-bugs total) was independently verified in a fresh context against the exact cited source files, line ranges, caller/callee paths, and runtime/IPC guards without modifying source/test files or running live model inference.

---

## 1. Executive Summary & Apples-to-Apples Scorecard

### Apples-to-Apples Scorecard

| Metric | `gemini-4-argon-high` | `carbon-b` | Notes / Comparison |
| :--- | :---: | :---: | :--- |
| **Reported `BUG-XX` Entries** | **28** | **48** | `carbon-b` reported **1.71×** more bug entries (`+20`). |
| **`VALID` Entries** *(all core claims hold)* | **21** (75.0%) | **39** (81.3%) | `carbon-b` achieved higher strict entry validity (+6.3 pp). |
| **`PARTIALLY_VALID` Entries** *(≥1 real bug, ≥1 false/guarded claim or overstated severity)* | **6** (21.4%) | **9** (18.8%) | Both models occasionally bundled valid bugs with 1 false/guarded sub-claim. |
| **`INVALID` Entries** *(false positive / unreachable)* | **1** (3.6%) | **0** (0.0%) | `gemini-4-argon-high` had 1 false-positive entry (`BUG-15`); `carbon-b` had 0. |
| **Substantive Entry Validity (`VALID` + `PARTIALLY_VALID`)** | **27 / 28** (**96.4%**) | **48 / 48** (**100.0%**) | Every `carbon-b` entry contained at least one real code defect. |
| **Total Distinct Sub-Bugs Claimed** | **74** | **126** | Both models packed ~2.6 distinct sub-bugs per `BUG-XX` ID on average. |
| **Validated Distinct Sub-Bugs** | **66 / 74** (**89.2%**) | **120 / 126** (**95.2%**) | `carbon-b` found **1.82×** more valid distinct defects (`120` vs. `66`) at higher precision. |
| **False / Unreachable Sub-Claims** | **8** (10.8%) | **6** (4.8%) | `carbon-b` had less than half the sub-claim false-positive rate of `gemini-4-argon-high`. |
| **Shared Valid Sub-Bugs (Found by Both)** | **37** *(across 26 clusters)* | **37** *(across 26 clusters)* | Core security, streaming, attachment, and lifecycle defects found independently by both. |
| **Unique Valid Sub-Bugs (Found Only by Model)** | **29** *(across 22 entries)* | **83** *(across 39 entries)* | Combined union across both models = **149** distinct validated bugs (`carbon-b`: 80.5% recall; `argon`: 44.3% recall). |
| **Reported Critical / High Entries** | **18** (`3 Crit`, `15 High`) | **27** (`5 Crit`, `22 High`) | — |
| **Validated Critical / High Entries** | **14** (`2 Crit`, `12 High`) | **23** (`3 Crit`, `20 High`) | **77.8%** (`14/18`) of `argon` vs. **85.2%** (`23/27`) of `carbon-b` Critical/High ratings were justified. |
| **Exact Severity Calibration Match (Valid Entries)** | **23 / 27** (**85.2%**) | **43 / 48** (**89.6%**) | Both models showed well-calibrated Medium/Low tiers; minor inflation on renderer-only IPC bugs. |

### Key Takeaways

1. **Both complete audits are high-signal, genuine code audits**: Across 200 total sub-claims, **186 (93.0%)** were verified directly in source code. Neither model fabricated systemic vulnerabilities; false sub-claims came from overlooking sequential execution loops (`SessionEngine.executeTurn` and `Agent.run`), existing caller guards (`allowRenames: true` omitted in `workspace.ts`, `"outputPath"` already in `PATH_INPUT_FIELD_NAMES`), or hallucinating helper/cache names (`content.ts` asset caches, `AgentBrowserManager`).
2. **`carbon-b` delivered greater breadth and higher precision**: `carbon-b` found **120 validated distinct sub-bugs** (80.5% of the 149-bug union) with **95.2% sub-bug precision** and **zero completely invalid entries**, excelling at CLI/TUI state machines (`BUG-19`, `BUG-20`), runtime/transport edge cases (`typeof null === "object"`, `ModelProtocolMonitor` false positives, `OpenAICompatibleLocalProvider` tool-call drops), and `applyPatch`/`builtin.ts` shell/patch corruption.
3. **`gemini-4-argon-high` found 29 unique valid defects missed by `carbon-b`**: Despite a smaller total count (66 validated sub-bugs), `gemini-4-argon-high` uniquely identified several high-impact architectural flaws that `carbon-b` missed completely, including `start_background_process` bypassing Build command approvals (`BUG-01.2`), macOS iTerm AppleScript shell injection (`BUG-03`), `SessionEngine.executeTurn` skipping verification/finalization/verifier contracts when `attempted === false` or on `finalizationStep` (`BUG-06`), `acquirePrimaryModelLease` race conditions (`BUG-13`), `sendSessionMessageInternal` skipping state restoration on `exit_plan_mode` (`BUG-14`), and cross-session CoBrowse takeover when `controlOwner === 'user'` (`BUG-16`).
4. **Severity Calibration**: Both models overrated `copyInstalledSkillToGemmaDesktopRoot` (`skills.ts:544–562`, reported `High` by `argon` in `BUG-05` and `Critical` by `carbon-b` in `BUG-05`): it is only reachable via renderer IPC `skills:install`, requires `npx skills add` to exit `0`, and checks `if (!(await fileExists(sourceDirectory)))` inside a fresh `mkdtemp` staging tree before calling `removePathIfPresent(targetDirectory)`. Calibrated apples-to-apples, this is `Medium`.

---

## 2. Per-Bug Validation for `gemini-4-argon-high-2026-10-14.md` (`BUG-01` – `BUG-28`)

### Summary Table (`gemini-4-argon-high`)

| Bug ID | Verdict | Reported Severity | Validated Severity | Sub-Bugs (Valid / Claimed) | Short Summary |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **BUG-01** | `VALID` | Critical | **Critical** | 2 / 2 | `workspace_command_agent` and `start_background_process` both bypass Build command policy & user approval. |
| **BUG-02** | `VALID` | Critical | **Critical** | 4 / 4 | All 4 `evaluateBuildExecCommandPolicy` bypasses (`$()`, `&`, unanchored verification regex, `find`, `sed`) verified. |
| **BUG-03** | `VALID` | Critical | **High** | 2 / 2 | iTerm AppleScript `write text` double-quote shell expansion and single-backslash quote unescaping verified. |
| **BUG-04** | `PARTIALLY_VALID` | High | **High** | 3 / 5 | Symlink escapes & `sdk-agent` command path bypasses valid; `outputPath` claim is false (`runtime.ts:272`). |
| **BUG-05** | `PARTIALLY_VALID` | High | **Medium** | 3 / 3 | All 3 IPC validation flaws exist, but renderer-only IPC & `fileExists(sourceDirectory)` blocks `../sessions` trigger. |
| **BUG-06** | `VALID` | High | **High** | 2 / 2 | `SessionEngine.executeTurn` skips verification/finalization/verifier when `attempted === false` and on `finalizationStep`. |
| **BUG-07** | `VALID` | High | **High** | 2 / 2 | Pre-tool throws leave unpaired `assistant` tool calls in `this.history`; disjoint `requiredTools` strips all step-1 tools. |
| **BUG-08** | `PARTIALLY_VALID` | High | **High** | 3 / 4 | Retry-exhaustion false `completed`, `maxTurns` missing `onTurn`, and `role: 'tool'` valid; index-mismatch claim is false. |
| **BUG-09** | `VALID` | High | **High** | 4 / 4 | Gemini `stream()` truncates `historyParts` to last chunk, returns early on first tool call, emits consecutive `user` turns, and mixes `thought` parts. |
| **BUG-10** | `VALID` | High | **High** | 3 / 3 | `ollama-native` `normalizeInlineToolArguments` corrupts string literals, `extractBalancedSection` ignores `<\|"\|>`, and `stream()` suppresses deltas after `<thought>`. |
| **BUG-11** | `VALID` | High | **High** | 2 / 2 | `SessionStore.save()` leaves pre-relocation paths in memory; `setSnapshot()` mutates `sessionProjectPaths` before `save()`. |
| **BUG-12** | `VALID` | High | **Medium** | 1 / 1 | `createAppTools` captures `browserToolManager` & `chromeDevtoolsToolManager` by value, breaking `reconfigureBrowserToolManager`. |
| **BUG-13** | `VALID` | High | **High** | 1 / 1 | `acquirePrimaryModelLease` race + silent return in `ensurePrimaryModelTargetLoadedUnlocked` grants lease without loading model. |
| **BUG-14** | `VALID` | High | **High** | 2 / 2 | `autoCompletedPlanExit` early return skips state restoration; heartbeat `restart` runs after restoration & leaks prompt on error. |
| **BUG-15** | `INVALID` | High | **N/A** | 0 / 2 | False positive: `SessionEngine.executeTurn` awaits tool calls strictly sequentially; concurrent per-session approvals cannot occur. |
| **BUG-16** | `VALID` | High | **High** | 2 / 2 | Cross-session CoBrowse hijack when `controlOwner === 'user'` (`sessionMatches === false`); `navigate()` `.catch()` clobbers state on `ERR_ABORTED (-3)`. |
| **BUG-17** | `VALID` | High | **High** | 3 / 3 | Video `sampledFrames` never sent as `image_url` parts; unsuffixed `dataUrl`/frame names overwrite in `assetDir`; failed source files leak. |
| **BUG-18** | `VALID` | High | **Medium** | 2 / 2 | `useSessionTouchedFiles` checks PascalCase tool names (`Write`/`Edit`/`Read`); queue drain `useEffect` fires racing `sendMessage`. |
| **BUG-19** | `VALID` | Medium | **Medium** | 3 / 3 | `SpeechRuntimeManager.inspect()` spawns `whisper-server` on every check; `transcribe()` kills daemon on any error; `SpeechService` never disposed. |
| **BUG-20** | `PARTIALLY_VALID` | Medium | **Medium** | 2 / 3 | `ReadAloudService.getModel` worker leak & uncancellable asset download valid; `smartContent.ts` `AbortSignal` claim is false. |
| **BUG-21** | `PARTIALLY_VALID` | Medium | **Medium** | 2 / 3 | Unserialized `AutomationStore.save` & non-atomic `userMemory.ts` writes valid; `mode: 'build'` is intentional design across stack. |
| **BUG-22** | `VALID` | Medium | **Medium** | 3 / 3 | Unnormalized `/v1` in 4 runtimes; `sdk-runtime-llamacpp` omits inferred capabilities & `apiKey`; `sdk-agent` drops `topK` & multimodal flags. |
| **BUG-23** | `VALID` | Medium | **Medium** | 3 / 3 | `runShellCommand` ignores pre-abort & skips `SIGKILL`; `workspace.ts` pre-abort & cached `rg`/`fd` failure; `transport.ts` reader lock, `JSON.parse`, unbounded caches. |
| **BUG-24** | `VALID` | Medium | **Medium** | 2 / 2 | `compact()` produces leading/consecutive `assistant` messages & summarizes `retainedTail`; `completedFromFinalizationToolResponse` drops final text. |
| **BUG-25** | `VALID` | Medium | **Medium** | 1 / 1 | `runAcp` in `gemma-cli/packages/cli/src/acp.ts` calls `JSON.parse(line)` without `try/catch` and drops trailing buffer on EOF. |
| **BUG-26** | `VALID` | Medium | **Medium** | 3 / 3 | `guardAgentNavigation` disabled after `open()`; `setWindowOpenHandler` wipes `sessionId` & guard flag; `close()` clears `hostWindow`. |
| **BUG-27** | `VALID` | Medium | **Medium** | 3 / 3 | `settings:update` early return on `__loadDefaultModels`; `runSessionClearInternal` leaks shells/browsers; `workspaceWatcher` leak & `URIError`. |
| **BUG-28** | `PARTIALLY_VALID` | Medium | **Medium** | 3 / 4 | `useVoiceMode` surface-switch race, `useTalkSession` `generation_stopping`, and `notifications.ts` `dedupeKey` valid; `useGlobalChatSession` claim is false. |

### Detailed Verification Notes (`gemini-4-argon-high`)

- **`BUG-01` (`VALID` | Critical | 2/2 sub-bugs)**:
  1. **Valid**: `workspace_command_agent` (`gemma-sdk/packages/sdk-node/src/index.ts:1086–1191`) is enabled by default in `build` mode (`gemma-desktop/src/main/tooling.ts:173`). In `createAppToolPermissionPolicy()` (`gemma-desktop/src/main/ipc.ts:6464–6515`), `evaluateBuildExecCommandPolicy` and `requestToolApproval` only run when `tool.name === 'exec_command'`, returning `{ allowed: true }` for `workspace_command_agent`. Its `execute()` (`sdk-node/src/index.ts:1160–1170`) runs every child-planned shell command directly via `runShellCommand(...)` without policy or approval checks, and stays enabled even when `exec_command` is disabled in Settings.
  2. **Valid**: In `createAppToolPermissionPolicy()` (`ipc.ts:6430–6446`), `start_background_process` (`BACKGROUND_PROCESS_TOOL_NAMES`) returns `{ allowed: true }` at line 6445 without checking `approvalsRequired` or `evaluateBuildExecCommandPolicy`, and `appTools.ts:762–773` spawns `command` directly in a PTY shell (`shellSessionManager.start`).

- **`BUG-02` (`VALID` | Critical | 4/4 sub-bugs)**:
  In `gemma-sdk/packages/sdk-core/src/buildCommandPolicy.ts`:
  1. **Valid**: `CHAIN_OR_REDIRECTION_PATTERN` (`line 97`: `/&&|\|\||[|<>;]|\r?\n/`) omits `$(...)`, backticks `` `...` ``, and single `&` (`usesShellBackgroundOperator` is only checked inside `matchesProcessLaunch` at `lines 289–311`). Commands starting with a safe read root (`echo $(rm -rf src)`, `ls & rm -rf build`) return `{ kind: 'allow' }` at `line 383`.
  2. **Valid**: `matchesVerificationCommand(normalizedCommand)` (`line 343`) runs *before* `FILE_MUTATION_ROOTS.has(rootCommand)` (`line 373`) using unanchored regexes (`/\bvitest\b/i`, `/\bjest\b/i`, `/\bpytest\b/i`, `/\btsc(?:\s|$)/i` at `lines 13–21`), so `rm -rf pytest` returns `{ kind: 'allow' }`.
  3. **Valid**: `'find'` is unconditionally in `SAFE_READ_ROOT_COMMANDS` (`line 37`), allowing `find . -delete` and `find . -exec rm -rf {} +` at `line 383`.
  4. **Valid**: `isSafeSedCommand` (`lines 212–214`) checks `/^-i(?:$|['"]?$)/i` and `'--in-place'`, missing `sed -i.bak`, `sed --in-place=.bak`, and `sed -ni`.

- **`BUG-03` (`VALID` | Validated: High, Reported: Critical | 2/2 sub-bugs)**:
  In `openDirectoryInMacTerminalApp()` (`gemma-desktop/src/main/terminals.ts:101–112`):
  1. **Valid**: AppleScript `write text "cd \"${escapedDirectory}\""` (`line 109`) sends a double-quoted string into an interactive `zsh`/`bash` shell where `$(...)`, `` `...` ``, and `$VAR` expand.
  2. **Valid**: `escapedDirectory` (`line 102`) escapes `"` only once (`\"`). AppleScript consumes that backslash when parsing the AppleScript string literal, delivering an unescaped `"` to the shell.
  *Severity note*: Calibrated to `High` because `openDirectoryInTerminal` (`terminals.ts:117–137`) requires an existing directory (`await fs.access(directoryPath)`) and user action via `workspace:open-in-terminal` (`ipc.ts:14746`), rather than autonomous LLM execution.

- **`BUG-04` (`PARTIALLY_VALID` | High | 3/5 sub-bugs)**:
  - **Valid (3)**: (a) `resolveWorkspacePath` (`sdk-tools/src/workspace.ts:263–278`, `sdk-node/src/index.ts:648–655`), `resolveToolInputPath` (`sdk-tools/src/runtime.ts:254–263`), and `resolveWorkspacePathForTool` (`gemma-desktop/src/main/tooling.ts:426–449`) use purely lexical `path.resolve`/`path.relative` without `fs.realpath`, allowing symlink escapes; (b) `isWithinQuotedSubstitutionExpression` (`sdk-agent/src/tools/workspace.ts:3054–3072`) skips all absolute paths inside any quoted string starting with `s` + a repeated non-word character (e.g. `sh -c "s=1; cat /etc/passwd; a=1"`); (c) `extractAbsolutePathReferences` (`workspace.ts:3009, 3046`) returns `[]` on `win32` and ignores bare `/` (`candidate.length > 1`).
  - **Invalid (2)**: (d) The claim that `collectToolPathInputs` (`sdk-tools/src/runtime.ts:265–306`) omits `input.outputPath` for `materialize_content` and `extract_pdf_text` is **false** — `PATH_INPUT_FIELD_NAMES` explicitly includes `"outputPath"` at `runtime.ts:272`; (e) `shouldTreatRootedPathAsWorkspaceRelative` (`sdk-agent/src/tools/workspace.ts:110–118`) intentionally maps hallucinated non-existent rooted paths *into* `<workspace>` and validates them with `assertContainedPath`, rather than escaping the workspace.

- **`BUG-05` (`PARTIALLY_VALID` | Validated: Medium, Reported: High | 3/3 sub-bugs, overstated reachability/severity)**:
  1. **Valid (with guard constraint)**: `copyInstalledSkillToGemmaDesktopRoot` (`gemma-desktop/src/main/skills.ts:544–562`) lacks path-containment checks before `removePathIfPresent(targetDirectory)`. However, line 553 checks `if (!(await fileExists(sourceDirectory)))` inside the fresh `mkdtemp` staging tree (`<tmp>/gemma-desktop-skills-XXXXXX/.agents/skills`), which blocks the report's `skillName: "../sessions"` example (`<tmp>/.agents/sessions` does not exist) unless `skillName` is `".."` (`<tmp>/.agents`, deleting `<userData>`) or traverses to an existing absolute path and `npx skills add` exits `0`.
  2. **Valid**: `AutomationStore.remove()` (`gemma-desktop/src/main/automations.ts:67–69, 256–263`) calls `fs.unlink(path.join(getAutomationDir(), `${automationId}.json`))` without validating `automationId`, allowing `../settings` `.json` deletion.
  3. **Valid**: `searchSkillsCatalog` and `installSkillFromCatalog` (`skills.ts:671–676, 723–736`) pass `query`, `repo`, and `skillName` to `npx skills` without rejecting leading `-` flags.
  *Why `PARTIALLY_VALID` / `Medium`*: None of these functions are exposed as model tools (all are trusted renderer-only IPC channels), and the `skillName: "../sessions"` trigger fails the `fileExists(sourceDirectory)` check.

- **`BUG-06` (`VALID` | High | 2/2 sub-bugs)**:
  In `SessionEngine.executeTurn()` (`gemma-sdk/packages/sdk-core/src/session.ts`):
  1. **Valid**: Lines `2246–2279` gate both continuation retries and `build_completion_failed` errors on `buildValidationStatus.attempted && !buildValidationStatus.passed`, while lines `2281–2406` gate `requireFinalizationAfterMutation` and `completionVerifier` on `buildValidationStatus?.passed`. When a model mutates files (`buildTurnState.mutations.length > 0`) and replies with plain text without running any verification command, `buildValidationStatus.attempted` is `false` and `passed` is `false`, completely bypassing verification, finalization, and `completionVerifier`.
  2. **Valid**: When step `maxSteps` ends on a tool call, `finalizationStep = maxSteps + 1` (`lines 2994–3088`) runs with `availableTools = []` and returns the plain-text response (`lines 3060–3065`) without checking `requireVerificationAfterMutation`, `requireFinalizationAfterMutation`, `completionVerifier`, or `requiredTools`.

- **`BUG-07` (`VALID` | High | 2/2 sub-bugs)**:
  In `gemma-sdk/packages/sdk-core/src/session.ts`:
  1. **Valid**: `const assistantMessage = this.appendAssistantResponse(response)` (`line 2189`) appends to `this.history` before pre-tool/empty-reply throws at `lines 2454, 2500, 2534, 2541`, and `2611` (`if (!this.tools || this.tools.listTools().length === 0) throw new GemmaDesktopError("capability_unsupported", ...)`), none of which call `this.discardAssistantResponse(assistantMessage)` or enter the `try/catch` at `line 2628` that settles interrupted tool calls.
  2. **Valid**: `requiredTools` (`line 2111`) is filtered against `this.availableTools`, but `shouldStartWithRequiredToolSurface(this.mode)` (`lines 226–229`, called at `line 2115`) checks unfiltered `resolveRequiredTools(mode).length > 0`. When `mode.requiredTools` has no overlap with `this.availableTools`, `nextStepAvailableTools` becomes `[]` and `toolAccessDisabledForStep` becomes `true` (`line 2133`), stripping all tools on step 1.

- **`BUG-08` (`PARTIALLY_VALID` | High | 3/4 sub-bugs)**:
  In `gemma-sdk/packages/sdk-agent/src/agent.ts`:
  - **Valid (3)**: (a) After 2 retries (`< 2` at `lines 193–227`), `Agent.run` (`lines 228–250`) only checks `exhaustedPrematureFinalBlocker` if `looksLikePrematureWorkspaceFinal(action.answer)` is true, accepting unverified/broken final answers as `completionStatus: 'completed'`; (b) `maxTurns` fallback (`lines 310–319`) appends `finalTurn` without calling `options.onTurn`; (c) unknown tool handling (`line 262`) pushes `{ role: 'tool', content }` instead of `{ role: 'user', content: 'Tool result for ...' }`.
  - **Invalid (1)**: (d) The claim that `onToolStart` uses the loop counter while `onTurn` uses `turns.length - 1` and drifts on batched tool calls (`actions.length > 1`) is **false** — `const turnIndex = turns.length` (`line 253`) is passed to both `onToolStart` (`line 254`) and `onTurn` (`lines 260, 275`), and `Agent.run` parses a single `AgentAction` per turn (`line 2203`).

- **`BUG-09` (`VALID` | High | 4/4 sub-bugs)**:
  1. **Valid**: In `gemma-sdk/packages/sdk-runtime-gemini/src/index.ts:665–702`, `finalResponse = parsed` (`line 667`) overwrites `finalResponse` on each SSE chunk, so `parseResponse(finalResponse)` (`line 693`) sets `metadata.geminiApi.historyParts` to only the final SSE chunk's parts, which `messageToGeminiContent` (`lines 423–430`) sends on the next turn in place of the full assistant message.
  2. **Valid**: At `lines 677–688`, `if (chunk.toolCalls.length > 0)` immediately yields `response.complete` with `...chunk` and `return`s, losing earlier `thoughtSignature` parts and subsequent parallel `functionCall` / `usageMetadata` chunks.
  3. **Valid**: `messageToGeminiContent` (`lines 409–421`) and `buildGenerateBody` (`line 467`) map multiple `role: "tool"` messages into consecutive `{ role: "user", parts: [{ functionResponse }] }` entries without merging adjacent `user` turns, causing HTTP 400 from Gemini API.
  4. **Valid**: `GeminiProvider.extractText` (`gemma-sdk/packages/sdk-agent/src/providers/geminiProvider.ts:205–209`) concatenates all `part.text` without filtering `part.thought === true`.

- **`BUG-10` (`VALID` | High | 3/3 sub-bugs)**:
  In `gemma-sdk/packages/sdk-runtime-ollama/src/index.ts`:
  1. **Valid**: `normalizeInlineToolArguments` (`lines 543–549`) runs `.replace(/([{,]\s*)([A-Za-z_][A-Za-z0-9_-]*)(\s*:)/g, "$1\"$2\"$3")` across the entire string *after* `replaceGemmaDelimitedStrings(raw)`, injecting unescaped `"` inside string literal arguments containing `{ key:` or `, key:`.
  2. **Valid**: `extractBalancedSection` (`lines 418–472`) only tracks standard `"` quotes, miscounting unescaped `"` or `}` inside `<|"|>...<|"|>`.
  3. **Valid**: In `createOllamaNativeAdapter().stream()` (`lines 1203–1253`), `shouldWithholdInlineToolText(text)` (`lines 535–541`) stays `true` for the rest of the stream once `<thought>` or `<|channel>thought` appears in `text`, and if the opening tag was split across chunks (leaving a prefix in `emittedText`), `finalText.startsWith(emittedText)` (`line 1245`) is `false`, skipping the final catch-up `text.delta`.

- **`BUG-11` (`VALID` | High | 2/2 sub-bugs)**:
  In `gemma-desktop/src/main/sessionStore.ts`:
  1. **Valid**: `save()` (`lines 478–482`) stores pre-relocation `snapshot` and `appMessages` in `this.snapshots` and `this.appMessages` before `this.queueWrite` (`lines 509–529`) calls `relocatePersistedSessionArtifacts()` and writes `nextData` to disk (`line 522`), never updating the in-memory maps with `nextData`. Subsequent `getSnapshot`/`getAppMessages`/`flush` calls return stale paths and overwrite `session.json` on disk.
  2. **Valid**: `setSnapshot()` (`lines 562–565`) updates `this.sessionProjectPaths` before `save()`, causing `save()` (`line 510`) to see `currentProjectPath === nextProjectPath` and skip relocation; `currentProjectPath` at `line 485` is also read outside `this.queueWrite`.

- **`BUG-12` (`VALID` | Validated: Medium, Reported: High | 1/1 sub-bug)**:
  `createAppTools()` (`gemma-desktop/src/main/ipc.ts:10079–10099`, called once during `initializeGemmaDesktop` at `line 10454`) passes `browserToolManager` and `chromeDevtoolsToolManager` by value into `createAppToolsFromDependencies` (`gemma-desktop/src/main/appTools.ts:165–184`). When `reconfigureBrowserToolManager` (`ipc.ts:5092–5099`) runs on `settings:update` (`line 15522`) or app reset (`line 8776`), registered tools remain bound to the old manager instances while session deletion disconnects the new instances. Calibrated to `Medium` as it only triggers after changing `tools` settings mid-session.

- **`BUG-13` (`VALID` | High | 1/1 sub-bug)**:
  In `acquirePrimaryModelLease()` (`gemma-desktop/src/main/ipc.ts:4000–4056`), `currentPrimaryHoldCount() > 0` is checked at `line 4014` before `await ensurePrimaryModelTargetLoaded(target)` (`line 4024`), while `primaryModelHoldCounts` is incremented at `line 4045` after loading finishes. A concurrent caller for `modelB` (e.g. `distillMemoryNote` at `ipc.ts:7525`) passes `line 4014` while `modelA` is loading, queues on `runModelLifecycleExclusive`, and then hits `ensurePrimaryModelTargetLoadedUnlocked(modelB)` (`lines 2666–2672`), which silently returns `undefined` when `currentPrimaryHoldCount() > 0 && !primaryTargetsMatch(...)`, granting Caller B a lease for `modelB` while `modelA` remains loaded.

- **`BUG-14` (`VALID` | High | 2/2 sub-bugs)**:
  In `sendSessionMessageInternal()` (`gemma-desktop/src/main/ipc.ts`):
  1. **Valid**: When `exit_plan_mode` sets `autoCompletedPlanExit = true`, `lines 11696–11763` save `session.snapshot()` and return early at `line 11762` (with `turnCompleted = true` at `line 11703` skipping `finally` recovery at `line 12323`), bypassing `stripHiddenUserInputFromSessionIfNeeded()` (`line 11767`), `restoreTemporaryModelOverrideIfNeeded()` (`line 11783`), `restoreCoBrowseCompositionIfNeeded()` (`line 11790`), and `applyActiveApprovalModeOverride()` (`line 11797`).
  2. **Valid**: `restoreTemporaryModelOverrideIfNeeded()` and `restoreCoBrowseCompositionIfNeeded()` (`lines 11783–11796`) run *before* the Assistant Chat heartbeat continuation (`lines 11919–11975`), and `stripHiddenAssistantHeartbeatMessages` (`line 11947`) is skipped when `session.run` throws or is cancelled (`catch` at `line 11976`), persisting `restartInstruction` into user-visible history via `finally` (`line 12326`).

- **`BUG-15` (`INVALID` | Validated: N/A, Reported: High | 0/2 sub-bugs)**:
  **False positive**: In `SessionEngine.executeTurn()` (`gemma-sdk/packages/sdk-core/src/session.ts:2629–2680`), multiple tool calls in a turn are executed via `for (const toolCall of response.toolCalls) { ... await this.tools.execute(toolCall, ...) }` **strictly sequentially**, and `ToolRuntime.execute()` (`gemma-sdk/packages/sdk-tools/src/runtime.ts:529–550`) awaits `this.policy.authorize(...)` (`requestToolApproval`) and `activeTool.execute(...)` (`ask_user_question`) before advancing to the next tool call. Concurrent turns on the same `sessionId` are also blocked by `beginConversationExecutionGate(sessionId, 'generation')` (`ipc.ts:10725`), and child subsessions use distinct `sessionId`s (`sdk-node/src/index.ts:1631`). Thus two concurrent approvals or plan questions on the same `sessionId` cannot occur.

- **`BUG-16` (`VALID` | High | 2/2 sub-bugs)**:
  In `gemma-desktop/src/main/projectBrowser.ts`:
  1. **Valid**: In `isUserControlledCoBrowse(input)` (`lines 1229–1245`), `sessionMatches` (`lines 1239–1241`) evaluates `input.sessionId === this.state.sessionId`. When Session A holds user-controlled CoBrowse (`controlOwner === 'user'`, `sessionId === 'session-A'`) and Session B calls a Project Browser tool with `input.sessionId === 'session-B'`, `sessionMatches` is `false`, `isUserControlledCoBrowse` returns `false`, `assertAgentBrowserControl` (`lines 472–481`) does not throw, and Session B hijacks the singleton browser.
  2. **Valid**: Unlike `open()` (`line 576`), `navigate()` (`lines 680–694`) attaches `.catch()` to `view.webContents.loadURL(url)` without ignoring `ERR_ABORTED (-3)`, overwriting `url`, `loading: false`, and `lastError` when a navigation is stopped or superseded.

- **`BUG-17` (`VALID` | High | 3/3 sub-bugs)**:
  In `gemma-desktop/src/main/sessionAttachments.ts`:
  1. **Valid**: Despite `attachmentSupport.ts:64–67` enabling `video: imageSupported` for keyframe extraction, `buildDirectSessionAttachmentParts()` (`lines 1118–1172`) and `isDirectSessionAttachment()` (`lines 1174–1188`) only handle `'image'`, `'audio'`, and `'pdf'`, omitting `'video'`. Zero `sampledFrames` `image_url` parts are sent to the model.
  2. **Valid**: Unlike `stageExistingFileIntoAssetDir()` (`line 240`, which appends `-${Date.now()}`), `dataUrl` branches in `persistIncomingImageAttachment` (`lines 597–604`), `persistIncomingVideoAttachment` (`lines 761–771`, including `${videoStem}-frame-${index + 1}`), and `persistIncomingPdfAttachment` (`lines 880–883`) omit unique suffixes when `name` is present, overwriting earlier turn assets in `assetDir`.
  3. **Valid**: `persistedSourcePath` is written to `assetDir` before `sampledFrames.length === 0` (`line 773`) or PDF rendering/range validation (`lines 885–963`) and is not unlinked on failure.

- **`BUG-18` (`VALID` | Validated: Medium, Reported: High | 2/2 sub-bugs)**:
  1. **Valid**: `gemma-desktop/src/renderer/src/hooks/useSessionTouchedFiles.ts:29–32` checks `Write`, `Edit`, `MultiEdit`, `NotebookEdit`, and `Read` instead of Gemma SDK snake_case names (`write_file`, `edit_file`, `read_file`, `read_files`), leaving `readCount` permanently `0` (completed writes/edits still appear via `visitFileEditBlock` at `lines 149–165`).
  2. **Valid**: The queue-drain `useEffect` in `useAppState.ts:1279–1359` and `App.tsx:993–1072` dispatches `REMOVE_QUEUED_MESSAGE` without setting optimistic `isGenerating: true` or checking `drainingQueuedMessagesRef.current.size > 0`, firing a second `sessions.sendMessage` on the immediate re-render before `generation_started` arrives from main (main's `isSessionExecutionBusy` gate rejects the second call into re-queue churn rather than corrupting SDK turns, hence `Medium`).

- **`BUG-19` (`VALID` | Medium | 3/3 sub-bugs)**:
  1. **Valid**: `SpeechRuntimeManager.inspect()` (`gemma-desktop/src/main/speechRuntime.ts:538–540, 1032–1039`) calls `probeRuntime()` on every status check, spawning `whisper-server`, loading Whisper + Silero VAD into Metal/RAM, polling `/health`, and immediately shutting it down without caching.
  2. **Valid**: `WhisperCppServer.transcribe()` (`gemma-desktop/src/main/speechServer.ts:160–164`) calls `await this.shutdown()` in `catch` on any single chunk timeout/abort/HTTP error.
  3. **Valid**: `SpeechService` (`gemma-desktop/src/main/speechService.ts:83–277`) has no `dispose()`/`shutdown()` method and is never stopped in `before-quit` (`ipc.ts:12897–12904`) or `speech:remove`/`speech:repair` (`ipc.ts:15210–15220`); `speechServer.ts:317–320` also never closes `readline.createInterface` on stdout/stderr.

- **`BUG-20` (`PARTIALLY_VALID` | Medium | 2/3 sub-bugs)**:
  - **Valid (2)**: (1) In `ReadAloudService.getModel()` (`gemma-desktop/src/main/readAloud.ts:1750–1768`), `this.loadedAssetRoot` remains `null` until `.then()`, so a concurrent `getModel()` call during model load sees `this.loadedAssetRoot !== assetRoot` and spawns a second `Worker` (`line 828`) without disposing the first; (2) `synthesize()` (`lines 1247–1281`) awaits `ensureAssetsReady()` before assigning `this.currentAbortController` (and `readAloudService` is not cancelled on `before-quit`).
  - **Invalid (1)**: (3) The claim that `SmartContentCoordinator` (`gemma-desktop/src/main/smartContent.ts`) accepts no `AbortSignal` and runs uncancellable worker prompts is **false** — `ipc.ts:11325` threads `signal: abortController.signal` through `derivePersistedPdfAttachmentForTurn` (`smartContent.ts:2402, 2438`) -> `derivePdfArtifact` (`lines 2180, 2238, 2281, 2312`) -> `runMultimodalFileWorkerSession` (`lines 1884, 1911`) -> `workerSession.run(..., { signal: input.signal })`.

- **`BUG-21` (`PARTIALLY_VALID` | Medium | 2/3 sub-bugs)**:
  - **Invalid (1)**: (1) `normalizeAutomationRecord` (`gemma-desktop/src/main/automations.ts:147`) hardcoding `mode: 'build'` is **intentional design**: automations are build-only across the entire stack (`automations:create` at `ipc.ts:14405`, `automations:update` at `ipc.ts:14446`, `automationToSummary` at `ipc.ts:6804`, and `runAutomation` at `ipc.ts:9838` all hardcode `'build'`).
  - **Valid (2)**: (2) `AutomationStore.save()` (`automations.ts:242–254`) performs unserialized concurrent `writeFileAtomic` calls; (3) `userMemory.ts:25–51` uses non-atomic `fs.writeFile` and unserialized read-modify-write in `appendUserMemoryNote()`.

- **`BUG-22` (`VALID` | Medium | 3/3 sub-bugs)**:
  1. **Valid**: `sdk-runtime-lmstudio` (`index.ts:763, 1024–1025`), `sdk-runtime-llamacpp` (`index.ts:141–142`), `sdk-runtime-litertlm` (`index.ts:26–28, 94–95`), and `sdk-runtime-omlx` (`index.ts:28–30, 339–340`) fail to strip trailing `/v1` (and `lmstudio`/`llamacpp` also fail to strip trailing `/`), producing `/v1/v1` or `//v1`.
  2. **Valid**: `sdk-runtime-llamacpp/src/index.ts` hardcodes `capabilities: []` (`lines 96, 116, 131`) instead of `withInferredModelFamilyCapabilities` and omits `Authorization: Bearer ${options.apiKey}` in `inspect()` (`lines 155–158`) and `lifecycle` (`lines 235–244`).
  3. **Valid**: `sdk-agent` `LlamaCppProvider` and `LiteRtLmProvider` (`llamaCppProvider.ts`, `liteRtLmProvider.ts`) omit `topK` and hardcode `supportsImage: false, supportsAudio: false`.

- **`BUG-23` (`VALID` | Medium | 3/3 sub-bugs)**:
  1. **Valid**: `runShellCommand` (`gemma-sdk/packages/sdk-core/src/runtime.ts:760–848`) omits `if (options.signal?.aborted)` before `spawn()` and sends `SIGTERM` on abort (`lines 827–830`) without scheduling the `SIGKILL` escalation timer used by `timeoutMs`.
  2. **Valid**: `spawnCollectLines` (`gemma-sdk/packages/sdk-tools/src/workspace.ts:485`) and `spawnCollectOutput` (`line 578`) ignore pre-aborted signals, and `resolveRipgrepPath` (`lines 755–784`) / `resolveFdPath` (`lines 786–813`) permanently cache transient download failures.
  3. **Valid**: `parseSse` (`gemma-sdk/packages/sdk-core/src/transport.ts:589–651`) and `parseJsonLines` (`lines 653–693`) lack `try/finally` reader release, `parseJsonLines` calls unguarded `JSON.parse(line)` at `line 676`, and `requestImageCache` / `requestBinaryAssetCache` (`lines 49–50, 286–324`) are unbounded and permanently cache rejected promises.

- **`BUG-24` (`VALID` | Medium | 2/2 sub-bugs)**:
  In `gemma-sdk/packages/sdk-core/src/session.ts`:
  1. **Valid**: `compact()` (`lines 1693–1786`) creates `summaryMessage` with `role: "assistant"` (`line 1751`) and replaces history with `[summaryMessage, ...retainedTail]` (`line 1770`), producing a leading `assistant` message and consecutive `[assistant, assistant]` when `retainedTail[0]` is `assistant`; `buildCompactionTranscriptBlocks(this.history)` (`line 1698`) also summarizes the entire `this.history` without excluding `retainedTail`.
  2. **Valid**: When a response emits both final text and `finalize_build`, `appendAssistantResponse` (`line 1918`) stores `text: ""` because `response.toolCalls.length > 0`, and `completedFromFinalizationToolResponse = true; break;` (`lines 2978–2986`) exits without appending `response.content` to `this.history`.

- **`BUG-25` (`VALID` | Medium | 1/1 sub-bug)**:
  In `runAcp()` (`gemma-cli/packages/cli/src/acp.ts:88–105`), `JSON.parse(line)` at `line 99` is outside `handleRequest`'s `try/catch`, crashing the ACP stdio server with an uncaught `SyntaxError` on malformed input instead of returning JSON-RPC `-32700`, and any non-newline-terminated trailing `buffer` at EOF (`line 104`) is dropped.

- **`BUG-26` (`VALID` | Medium | 3/3 sub-bugs)**:
  In `gemma-desktop/src/main/projectBrowser.ts`:
  1. **Valid**: `guardAgentNavigation` (`lines 1316–1339`) returns early when `!this.agentNavigationInProgress` (`line 1321`), which `open()` resets in `finally` (`line 584`), leaving post-load redirects/clicks unguarded against `file://` or custom schemes.
  2. **Valid**: `setWindowOpenHandler` (`lines 1434–1446`) calls `this.navigate({ url })` without `sessionId`, wiping `sessionId = null` when `coBrowseActive === false` (`line 660`) and setting `agentNavigationInProgress = false` (`line 663`).
  3. **Valid**: `close()` (`line 1209`) sets `this.hostWindow = null`, causing `getHostWindow()` (`lines 1368–1379`) to fall back to `BrowserWindow.getFocusedWindow() ?? BrowserWindow.getAllWindows()[0]`, which can attach the view to the Menu Bar Popup window.

- **`BUG-27` (`VALID` | Medium | 3/3 sub-bugs)**:
  1. **Valid**: `settings:update` (`gemma-desktop/src/main/ipc.ts:15499–15505`) returns early when `patch.__loadDefaultModels === true`, skipping `refreshBootstrapModelSelection` and `reconcileDefaultPrimarySessionsForSettingsChange`.
  2. **Valid**: `runSessionClearInternal` (`ipc.ts:8944–9008`) omits closing shell sessions, scheduled shell flushes, and browser/DevTools sessions and leaves stale `lastMessage`; `clearTalkSessionInternal` (`lines 8656–8677`) omits disconnecting browser/DevTools sessions; `runSessionCompactionInternal` (`line 8880`) and `runSessionResearchInternal` (`line 12701`) omit `applyActiveApprovalModeOverride`.
  3. **Valid**: `closeWatchEntry` (`gemma-desktop/src/main/workspaceWatcher.ts:126–142`) deletes `watchEntries` on watcher error without removing `entry.subscribers` from `subscriptions`, and `gemma-desktop-file://` (`gemma-desktop/src/main/index.ts:698`) calls `decodeURIComponent` outside `try/catch`.

- **`BUG-28` (`PARTIALLY_VALID` | Medium | 3/4 sub-bugs)**:
  - **Valid (3)**: (1) `useVoiceMode.ts:189–223, 333–348` resets `adoptSurfaceChangesRef.current = false` in `.finally()` before React commits the new `options.surfaceKey` (or after `App.tsx:2197` sets `setAssistantHomeVisible(false)` on a failed `createSession`), causing the surface-key `useEffect` to call `stopSession('off')`; (2) `useTalkSession.ts:195–199` clears `isGenerating: false` on `generation_stopping`; (4) `AppNotificationManager.deliver()` (`notifications.ts:241–263`) calls `rememberDedupeKey` at `line 251` before `getDeliverySupport()` at `line 253`.
  - **Invalid (1)**: (3) The claim that `useGlobalChatSession.applyDetail` never clears `streamingContent` or `liveActivity` and uses a stale `sessionIdRef` is **false** — `applyDetail` and `sessionIdRef` do not exist in `useGlobalChatSession.ts`; `stateFromDetail` (`line 65`) sets `streamingContent: detail.streamingContent ?? null`, `loadGlobalChat` (`line 99`) resets `liveActivity: null`, and `onSessionEvent` (`lines 152–291`) guards `current.sessionId !== sessionId`.

---

## 3. Per-Bug Validation for `carbon-b-2026-10-14.md` (`BUG-01` – `BUG-48`)

### Summary Table (`carbon-b`)

| Bug ID | Verdict | Reported Severity | Validated Severity | Sub-Bugs (Valid / Claimed) | Short Summary |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **BUG-01** | `VALID` | Critical | **Critical** | 6 / 6 | All 6 `buildCommandPolicy.ts` bypasses (`\n` stripping, `&`, `$()`, unanchored verification regex, `env -u`, mutating flags) verified. |
| **BUG-02** | `VALID` | Critical | **Critical** | 2 / 2 | `run_tests` shell command injection on whitespace-free `file`/`name` args & failure on `()`/`[]` paths verified. |
| **BUG-03** | `VALID` | Critical | **High** | 2 / 2 | `sdk-runtime-gemini` `stream()` truncates `historyParts` to final SSE chunk & returns early on first `functionCall` chunk. |
| **BUG-04** | `VALID` | Critical | **Critical** | 4 / 4 | `sdk-agent` pre-auth `mkdir` & symlink overwrite, SDK/Desktop lexical path checks, `workspace_command_agent` bypass, and `inside()` bug verified. |
| **BUG-05** | `PARTIALLY_VALID` | Critical | **Medium** | 1 / 1 | `copyInstalledSkillToGemmaDesktopRoot` lacks containment check, but renderer-only IPC + `fileExists(sourceDirectory)` blocks `../../important-dir`. |
| **BUG-06** | `VALID` | High | **High** | 3 / 3 | `buildMode.ts` `commandPassed \|\| browserPassed` masks failures, `peek_background_process` running -> `exitCode: 0`, failed tools counted as mutations/finalizations. |
| **BUG-07** | `VALID` | High | **High** | 2 / 2 | `typeof null === "object"` dereference crashes across `transport.ts` & `sdk-runtime-*`, and trailing `"usage": null` overwrites usage. |
| **BUG-08** | `VALID` | High | **High** | 3 / 3 | `SessionEngine` drops text on tool turns & reasoning on final turns, leaves dangling `userMessage` on step-1 abort, and closes `queue` before `error.raised`. |
| **BUG-09** | `VALID` | High | **High** | 2 / 2 | Synchronous $O(N \times M)$ LCS matrix in `fileEdits.ts` freezes/OOMs main thread on large files; `splitDiffLines` erases trailing-newline diffs. |
| **BUG-10** | `VALID` | High | **High** | 2 / 2 | `ModelProtocolMonitor` falsely aborts valid `write_file`/`apply_patch` streams with 8+ similar lines & rescans buffer in $O(N^2)$ CPU. |
| **BUG-11** | `VALID` | High | **High** | 3 / 3 | `GeminiProvider` mixes `thought: true` into `content`, drops unterminated final SSE events on EOF, and leaks stream reader locks. |
| **BUG-12** | `VALID` | High | **High** | 4 / 4 | `OpenAICompatibleLocalProvider` drops native tool calls in `generateTextOnce` & on `finish_reason: "stop"`, concatenates retry streams, and leaks `undici.Agent`. |
| **BUG-13** | `VALID` | High | **High** | 3 / 3 | `contextTokens` ignored in `OpenAICompatibleLocalProvider`, `num_ctx`/`keep_alive` dropped in `ollama-openai`, and `lifecycle` missing on `ollama-openai`. |
| **BUG-14** | `VALID` | High | **High** | 2 / 2 | `ollama-native` `stream()` freezes `text.delta` after `<thought>` and drops final text when opening `<` splits across chunks. |
| **BUG-15** | `PARTIALLY_VALID` | High | **Medium** | 1 / 2 | `?key=` query param in Gemini URLs is valid, but `request.debug` already strips `?key=` via `debugUrl` and HTTP errors omit URL. |
| **BUG-16** | `VALID` | High | **Medium** | 2 / 2 | Unnormalized `/v1` & trailing `/` across 4 runtimes; `lmStudioProvider.ts` checks `Array.isArray(capabilities)` instead of `type: "vlm"`. |
| **BUG-17** | `PARTIALLY_VALID` | High | **High** | 2 / 3 | `applyPatch` double-escape hunk corruption & CRLF failure valid; case-only rename deletion guarded at `workspace.ts` caller (`allowRenames` omitted). |
| **BUG-18** | `VALID` | High | **High** | 2 / 2 | `normalizeCommandWorkspaceRootedPaths` rewrites `/regex/` & `/route` args into workspace paths and emits broken `\'` POSIX quoting. |
| **BUG-19** | `VALID` | High | **High** | 1 / 1 | `compactRuntimeHistory` returns a new array after 32 messages, detaching `session.runtime.history` from `createRuntime`'s closed-over `history`. |
| **BUG-20** | `VALID` | High | **High** | 3 / 3 | CLI `--resume` drops stored provider/model/URLs, leaves default `model: undefined`, and `--resume latest` runs `"latest"` as a headless prompt. |
| **BUG-21** | `VALID` | High | **High** | 2 / 2 | TUI `submit()` lacks `catch` & slash commands throw uncaught errors; `runAcp` calls `JSON.parse(line)` outside `try/catch`. |
| **BUG-22** | `VALID` | High | **High** | 2 / 2 | `SessionStore.save()` leaves pre-relocation paths in memory (overwriting `session.json` on flush); `setSnapshot()` mutates `sessionProjectPaths`. |
| **BUG-23** | `VALID` | High | **High** | 2 / 2 | `settings:update` early return on `loadDefaultModelsRequested` skips `setBootstrapState` and `reconcileDefaultPrimarySessionsForSettingsChange`. |
| **BUG-24** | `PARTIALLY_VALID` | High | **High** | 3 / 3 | `open()` vs `close()`/`releaseControlToUser()` race & post-`open()` navigation guard bypass valid; `setWindowOpenHandler` nulls `sessionId` when `!coBrowseActive` (preserves `coBrowseActive`). |
| **BUG-25** | `VALID` | High | **High** | 2 / 2 | Video `sampledFrames` never sent as `image_url` parts; `dataUrl`/keyframe attachments overwrite same-named files in `assets/`. |
| **BUG-26** | `VALID` | High | **High** | 4 / 4 | `VoiceLiveSession` leaks mic/`AudioContext` on `onclose` & `getUserMedia()` stop race, concatenates barge-in transcripts, and races concurrent voice tools. |
| **BUG-27** | `VALID` | High | **Medium** | 3 / 3 | `SpeechService` never shut down on quit/remove; `shutdown()` races `startInternal()` during `reserveTcpPort()`; `transcribe()` kills daemon on any error. |
| **BUG-28** | `PARTIALLY_VALID` | Medium | **Medium** | 1 / 2 | Unbounded base64 caches & cached rejected promises valid in `sdk-core/src/transport.ts`, but non-existent in `sdk-agent/src/content.ts`. |
| **BUG-29** | `VALID` | Medium | **Medium** | 2 / 2 | `parseSse` & `parseJsonLines` leak stream reader locks on early `[DONE]` exit; `parseJsonLines:676` has unguarded `JSON.parse(line)`. |
| **BUG-30** | `VALID` | Medium | **Medium** | 2 / 2 | `runShellCommand` ignores pre-aborted `AbortSignal` and never escalates `SIGTERM` to `SIGKILL` on abort. |
| **BUG-31** | `VALID` | Medium | **Medium** | 3 / 3 | `Agent.run` skips `onTurn` on `max_turns`; `repairInvalidJsonEscapes` corrupts `\\d`; `modelProfiles.ts` leaks unclosed thoughts & rejects `<\|"\|>` keys. |
| **BUG-32** | `PARTIALLY_VALID` | Medium | **Medium** | 3 / 3 | Hardcoded image allowlist & leaked `ManagedShellCommand` / un-aborted `wait_command` valid; audio mismatch in `content.ts` affects `12b` only (not `26b`/`31b`). |
| **BUG-33** | `VALID` | Medium | **Medium** | 3 / 3 | `fetchAndExtractUrl` unguarded `JSON.parse` on `[`/`{` text; web/search tools misclassify aborts & ignore pre-abort; `resolveRipgrepPath` caches failures. |
| **BUG-34** | `VALID` | Medium | **Medium** | 3 / 3 | `ResearchRunner` (`news-sweep`) swallows abort signal, races `status.json` writes, and drops session-scoped `geminiApiKey` in subsessions/research. |
| **BUG-35** | `VALID` | Medium | **Medium** | 2 / 2 | `keyForSearchTask` omits `engine`/`recency` and `keyForFetchTask` omits `maxChars` in `sdk-tools/src/batch.ts`. |
| **BUG-36** | `PARTIALLY_VALID` | Medium | **Medium** | 2 / 3 | Stuck `meta: { pending: true }` in Ink TUI and unrestored `setRawMode` in `shell.ts` valid; concurrent `permissionPrompt` overwrite is unreachable. |
| **BUG-37** | `VALID` | Medium | **Medium** | 3 / 3 | `runSessionClearInternal` leaks shells/browsers; `ollamaLoadedConfigMatchesManagedProfile` unused & LM Studio residency always `true`; subdirectory git status fails. |
| **BUG-38** | `VALID` | Medium | **Medium** | 3 / 3 | `filePathToPreviewUrl` leaves `#`/`?` unencoded & double-encodes `file://` URLs; `gemma-desktop-file://` runs `decodeURIComponent` outside `try/catch`. |
| **BUG-39** | `PARTIALLY_VALID` | Medium | **Medium** | 2 / 3 | Passive CoBrowse scroll/touch listeners & `chromeMcp.ts` `pageId: 0` falsy check valid; `AgentBrowserManager` & its state maps do not exist in `agentBrowser.ts`. |
| **BUG-40** | `VALID` | Medium | **Medium** | 3 / 3 | Stale `phaseRef` traps cached Read Aloud in `'paused'`; `cancelCurrent()` ignores `loadingPromise`; `App.tsx` plays submission narration on queued messages. |
| **BUG-41** | `VALID` | Medium | **Medium** | 3 / 3 | Staged PDF/video source files leak on failure; `smartContent.ts` leaks `rendered-pages/` OCR PNGs; `useTalkSession` clears `isGenerating` on `generation_stopping`. |
| **BUG-42** | `VALID` | Medium | **Medium** | 1 / 1 | `maybeStartStartupWelcomeInternal` latches `startupWelcomeCheckedForLaunch = true` before checking `bootstrapState.ready`. |
| **BUG-43** | `PARTIALLY_VALID` | Medium | **Medium** | 2 / 3 | Unserialized `AutomationStore.save` race & `'once'` recovery re-run valid; `mode: 'build'` coercion is intentional build-only design. |
| **BUG-44** | `VALID` | Medium | **Medium** | 2 / 2 | `buildUserMemorySystemSection` allows `</memory></user_memory_context>` tag injection; `userMemory.ts` uses non-atomic unlocked writes. |
| **BUG-45** | `VALID` | Medium | **Medium** | 3 / 3 | `updateSession` hijacks active session; `notifications.ts` burns `dedupeKey` before permission check & tray popup spoofs focus; PTY managers leak disposables & unguarded `spawn()`. |
| **BUG-46** | `VALID` | Low | **Low** | 4 / 4 | `collapseLimitFor` dead code on failed tools, `visibleHistoryEntries` line-vs-entry mismatch, `clipStart(text, 0)` full-string return, and fixed `.tmp` in `writeModelPreference`. |
| **BUG-47** | `VALID` | Low | **Low** | 3 / 3 | `doctor.ts` model mapping drift vs `modelMapping.ts`, unreachable `'disabled'` Chrome MCP check, and leaked `workspaceWatcher` subscriptions on reload/shutdown. |
| **BUG-48** | `VALID` | Low | **Low** | 2 / 2 | `pendingThinkingSummariesRef` permanently blocks retries after error/session switch; `SidebarStateStore.commit()` performs unserialized non-atomic writes. |

### Detailed Verification Notes (`carbon-b`)

- **`BUG-01` (`VALID` | Critical | 6/6 sub-bugs)**:
  In `gemma-sdk/packages/sdk-core/src/buildCommandPolicy.ts`:
  1. **Valid**: `normalizeCommand(command)` (`line 136`, called at `line 264`) collapses `\s+` (including `\r` and `\n`) into spaces *before* `CHAIN_OR_REDIRECTION_PATTERN` (`/&&|\|\||[|<>;]|\r?\n/`, `line 97`) is tested at `line 313`. Thus `\r?\n` in `CHAIN_OR_REDIRECTION_PATTERN` is dead code (`ls\nrm -rf src` returns `kind: 'allow'`), while raw `command` is executed by `/bin/sh -lc`.
  2. **Valid**: Single `&` (`SHELL_BACKGROUND_OPERATOR_PATTERN`, `line 98`) is only checked inside `if (matchesProcessLaunch(normalizedCommand))` (`lines 290–310`), so `pwd & rm -rf src` returns `kind: 'allow'`.
  3. **Valid**: `$(...)` and backticks `` `...` `` are absent from `CHAIN_OR_REDIRECTION_PATTERN` (`echo $(rm -rf src)` returns `kind: 'allow'`).
  4. **Valid**: `matchesVerificationCommand` (`line 343`) runs before `FILE_MUTATION_ROOTS` (`line 373`) with unanchored regexes (`rm vitest.config.ts` returns `kind: 'allow'`).
  5. **Valid**: `resolveCommandContext` (`lines 176–191`) skips `env` flags starting with `-` without consuming separate flag arguments (`-u`, `-S`, `-C`), so `env -u ls rm -rf src` sets `rootCommand = 'ls'` and returns `kind: 'allow'`.
  6. **Valid**: `SAFE_READ_ROOT_COMMANDS` (`lines 26–51`) and `SAFE_GIT_SUBCOMMANDS` (`lines 53–62`) allow `find . -delete`, `find . -exec ... +`, `sort -o`, `awk -i inplace`, `sed -i.bak` / `sed -ni` (`isSafeSedCommand` at `line 213`), and `git branch -D`.

- **`BUG-02` (`VALID` | Critical | 2/2 sub-bugs)**:
  In `gemma-sdk/packages/sdk-agent/src/tools/workspace.ts:1560–1572`, `run_tests` builds `fullCommand` at `line 1567` via `cmd.args.map((a) => /\s/.test(a) ? `'${a.replace(/'/g, "'\\''")}'` : a).join(' ')` and passes it to `runShellCommand` (`spawn(shell, ['-lc', commandToRun])`). Any `file` or `name` argument without spaces (`test.ts;$(id)`, `foo;touch_pwned`) is interpolated unquoted into the shell string (bypassing `assertShellCommandWorkspacePermission` when no external path is present), and valid paths with route-group parentheses (`src/app/(dashboard)/page.test.ts`) or brackets fail with shell syntax errors.

- **`BUG-03` (`VALID` | Validated: High, Reported: Critical | 2/2 sub-bugs)**:
  In `gemma-sdk/packages/sdk-runtime-gemini/src/index.ts`:
  1. **Valid**: `stream()` (`lines 665–702`) overwrites `finalResponse = parsed` on every SSE chunk and populates `metadata.geminiApi.historyParts` (`line 693`) from only that final chunk's parts; on Turn 2, `messageToGeminiContent` (`lines 423–431`) uses `historyParts` instead of `message.content`, truncating Turn 1's assistant message to its final SSE chunk.
  2. **Valid**: At `lines 677–688`, `stream()` yields `response.complete` and `return`s on the first `chunk.toolCalls.length > 0`, dropping earlier `thoughtSignature` chunks, parallel `functionCall` chunks, and `usageMetadata`, and leaving `parseSse`'s reader lock unreleased. (Calibrated to `High` apples-to-apples with `argon` `BUG-09`.)

- **`BUG-04` (`VALID` | Critical | 4/4 sub-bugs)**:
  1. **Valid**: `resolveWritableInside` (`gemma-sdk/packages/sdk-agent/src/tools/workspace.ts:226–247`) executes `await mkdir(parent, { recursive: true })` (`line 236`) *before* `realpath(parent)` containment checks (`lines 237–245`), and returns `resolve(parentReal, basename(resolved))` (`line 246`) without checking `lstat(resolved)` / `realpath(resolved)` on existing leaf symlinks.
  2. **Valid**: `sdk-tools/src/runtime.ts:254–361`, `sdk-tools/src/workspace.ts:218–278`, `sdk-node/src/index.ts:648–706`, and `gemma-desktop/src/main/tooling.ts:368–449` perform purely lexical path checks without `fs.realpath`.
  3. **Valid**: `workspace_command_agent` (`sdk-node/src/index.ts:1151–1170`) executes child-planned commands directly via `runShellCommand` without consulting `ToolRuntime` or `ToolPermissionPolicy` (`Critical`).
  4. **Valid**: `collectToolPathInputs` (`sdk-tools/src/runtime.ts:265–306`) never inspects `exec_command`'s `command` string for external paths, and `inside()` (`sdk-agent/src/tools/workspace.ts:57–60`) omits `!isAbsolute(rel)`, returning `true` on Windows cross-drive paths (`D:\secret`).

- **`BUG-05` (`PARTIALLY_VALID` | Validated: Medium, Reported: Critical | 1/1 sub-bug, overstated reachability/severity)**:
  `copyInstalledSkillToGemmaDesktopRoot` (`gemma-desktop/src/main/skills.ts:544–562`) lacks path-containment checks before `removePathIfPresent(targetDirectory)`. However, `skills:install` (`ipc.ts:14078`) is a trusted renderer-only IPC handler (not a model tool), requires `runSkillsCli(['add', ...])` to exit `0`, and checks `if (!(await fileExists(sourceDirectory)))` at `skills.ts:553` inside the fresh `mkdtemp` staging tree (`<tmp>/gemma-desktop-skills-XXXXXX/.agents/skills`), which blocks the reported `../../important-dir` payload because `<tmp>/gemma-desktop-skills-XXXXXX/important-dir` does not exist.

- **`BUG-06` (`VALID` | High | 3/3 sub-bugs)**:
  In `gemma-sdk/packages/sdk-core/src/buildMode.ts`:
  1. **Valid**: `summarizeBuildValidation` (`line 1117`) computes `const passed = commandPassed || browserPassed;`, reporting `passed: true` when `browserPassed` is true even if a subsequent `npm test` command failed (`commandPassed === false`).
  2. **Valid**: `extractCommandExecutions` (`lines 561–576`) maps `peek_background_process` with `status === "running"` to `exitCode: 0`, allowing still-running background tests to satisfy `commandPassed = true`.
  3. **Valid**: `extractMutationPaths` (`lines 431–493`) and `extractBuildFinalizationRecord` (`lines 343–370`) do not ignore failed tool results (`toolError: true` / `ok: false`), so failed commands/writes invalidate prior passing tests and failed `finalize_build` calls record finalization.

- **`BUG-07` (`VALID` | High | 2/2 sub-bugs)**:
  1. **Valid**: `typeof x === "object"` without `x !== null` in `gemma-sdk/packages/sdk-core/src/transport.ts` (`lines 1014, 1191, 1224`), `sdk-runtime-ollama/src/index.ts` (`lines 409, 737`), `sdk-runtime-lmstudio/src/index.ts` (`lines 523, 526, 616, 972`), and `sdk-runtime-llamacpp/src/index.ts` (`line 130`) causes `TypeError` crashes when OpenAI-compatible servers send JSON `null` (such as `"delta": null` on a finish chunk).
  2. **Valid**: `transport.ts:1177–1179` (`if (typeof chunk.usage === "object") usage = parseOpenAICompatibleUsage(...)`) matches `"usage": null` on trailing SSE chunks and overwrites valid token usage with `undefined`.

- **`BUG-08` (`VALID` | High | 3/3 sub-bugs)**:
  In `gemma-sdk/packages/sdk-core/src/session.ts`:
  1. **Valid**: `appendAssistantResponse` (`lines 1910–1930`) forces `content: [{ type: "text", text: "" }]` when `response.toolCalls.length > 0` (discarding assistant text emitted alongside tool calls) and sets `toolLoopReasoning = undefined` when `response.toolCalls.length === 0` (discarding `reasoning` on every final assistant message).
  2. **Valid**: `executeTurn` (`line 2083`) pushes `userMessage` to `this.history` before streaming and never rolls it back if Step 1 aborts or throws before `appendAssistantResponse` (`line 2189`).
  3. **Valid**: `runStreamed` (`lines 1801–1818`) registers `closeQueueOnAbort` to call `queue.close()` synchronously on `signal` abort, dropping subsequent `error.raised` events (`line 2721`), while `completed` has no internal `.catch()` handler while callers iterate `streamed.events`.

- **`BUG-09` (`VALID` | High | 2/2 sub-bugs)**:
  In `gemma-sdk/packages/sdk-core/src/fileEdits.ts`:
  1. **Valid**: `buildFileEditArtifact` (`line 251`) calls `buildLineDiff(beforeLines, afterLines)` (`lines 53–57`), synchronously allocating a full `(beforeLines.length + 1) × (afterLines.length + 1)` LCS matrix on the main thread before `truncateDiff` (`line 266`).
  2. **Valid**: `splitDiffLines` (`lines 41–51`) pops a single trailing `""` when `text.endsWith("\n")`, so adding or removing a trailing newline produces an artifact with `addedLines: 0, removedLines: 0` and zero hunks.

- **`BUG-10` (`VALID` | High | 2/2 sub-bugs)**:
  In `gemma-sdk/packages/sdk-agent/src/agent.ts`:
  1. **Valid**: During streaming, `ModelProtocolMonitor.observe` (`lines 2238–2260`) calls `visibleRepetitionDriftReason(this.content)` (`lines 3096–3132`) while a JSON tool call (`write_file`, `apply_patch`) is still open (`firstJsonObjectSpan` returns `undefined`). `visibleRepetitionDriftReason` strips punctuation and throws `ProtocolRetryError` whenever any 2-to-8-word sequence repeats 8 times consecutively, falsely aborting valid HTML/CSS/SVG/test file writes.
  2. **Valid**: `visibleRepetitionDriftReason` re-normalizes and re-scans `this.content` from index 0 with 35 nested passes on every streamed chunk ($O(N^2)$ CPU).

- **`BUG-11` (`VALID` | High | 3/3 sub-bugs)**:
  In `gemma-sdk/packages/sdk-agent/src/providers/geminiProvider.ts`:
  1. **Valid**: `extractText` (`lines 205–209`) concatenates all `part.text` without checking `part.thought === true`, emitting thinking tokens as `chunk.content`.
  2. **Valid**: `parseSse` (`lines 281–284`) executes `buffer += decoder.decode(); break;` on `done === true` without flushing remaining `data:` lines in `buffer`.
  3. **Valid**: `parseSse` (`lines 274–307`) has no `try ... finally` block to cancel or release `body.getReader()`.

- **`BUG-12` (`VALID` | High | 4/4 sub-bugs)**:
  In `gemma-sdk/packages/sdk-agent/src/providers/openAiCompatibleProvider.ts`:
  1. **Valid**: `generateTextOnce` (`lines 178–210`) ignores `result.toolCalls`.
  2. **Valid**: `generateStreamOnce` (`lines 270–281`) only emits `nativeToolCalls.toProtocolText()` when `isOpenAICompatibleToolCallFinish(part)` (`lines 708–714`) matches `/tool[-_]?calls?/i`, dropping native tool calls when local servers finish with `finish_reason: "stop"`.
  3. **Valid**: `generateStream` (`lines 158–176`) catches reasoning-unsupported errors after partial chunks were already yielded and yields a second `generateStreamOnce(..., true)` stream, concatenating partial outputs.
  4. **Valid**: `createLocalOpenAICompatibleFetch` (`lines 398–408`) creates a new unclosed `undici.Agent` pool on every provider instantiation.

- **`BUG-13` (`VALID` | High | 3/3 sub-bugs)**:
  1. **Valid**: `OpenAICompatibleLocalProvider` (`openAiCompatibleProvider.ts:13, 53–106`) accepts `contextTokens?: number` from `OllamaProvider`/`LmStudioProvider`/`LlamaCppProvider`/`LiteRtLmProvider` (`262_144`) but never reads or sends it.
  2. **Valid**: `withOllamaOpenAICompatibleSettings` (`gemma-sdk/packages/sdk-runtime-ollama/src/index.ts:282–325`) drops `ollamaOptions.num_ctx` and `request.settings.ollamaKeepAlive`.
  3. **Valid**: `createOllamaOpenAICompatibleAdapter` (`lines 1334–1385`) omits the `lifecycle` property (`loadModel`, `unloadModel`, `downloadModel`) despite `inspect()` advertising `runtime.download: "supported"` and `runtime.load-unload: "conditional"`.

- **`BUG-14` (`VALID` | High | 2/2 sub-bugs)**:
  In `gemma-sdk/packages/sdk-runtime-ollama/src/index.ts`:
  1. **Valid**: `shouldWithholdInlineToolText(text)` (`lines 535–541`, called at `line 1212`) tests raw accumulated `text`, remaining `true` for the entire stream once `<thought>` or `<|channel>thought` appears.
  2. **Valid**: When `<` arrives in Chunk 1 and `thought>...` in Chunk 2, `emittedText` becomes `"<"` (`line 1213`), so `finalText.startsWith(emittedText)` (`line 1245`) is `false` at stream end and the final answer's `text.delta` is never emitted.

- **`BUG-15` (`PARTIALLY_VALID` | Validated: Medium, Reported: High | 1/2 sub-bugs)**:
  - **Valid (1)**: Both `sdk-runtime-gemini/src/index.ts:96–105` (`withApiKey`) and `sdk-agent/src/providers/geminiProvider.ts:263–272` (`withApiKey`) pass `GEMINI_API_KEY` in the `?key=` URL query parameter instead of the `x-goog-api-key` HTTP header.
  - **Invalid / Guarded (1)**: The claim that session debug traces and `RuntimeInspectionResult.warnings` expose the `?key=` URL is **false** — `generate()` (`sdk-runtime-gemini/src/index.ts:610, 629`) and `stream()` (`line 644`: `const debugUrl = ...`) explicitly strip `withApiKey` from `request.debug` traces, `requestJson()` (`line 226`) omits the URL from HTTP status error messages, and Node `fetch` errors (`TypeError: fetch failed`) do not embed the URL in `error.message`.

- **`BUG-16` (`VALID` | Validated: Medium, Reported: High | 2/2 sub-bugs)**:
  1. **Valid**: `sdk-runtime-lmstudio` (`lines 763, 1024–1025`), `sdk-runtime-llamacpp` (`lines 141–142`), `sdk-runtime-omlx` (`lines 339–340`), and `sdk-runtime-litertlm` (`lines 94–95`) do not strip trailing `/v1` (and `lmstudio`/`llamacpp` do not strip trailing `/`), producing `/v1/v1` or `//v1` on user-supplied `/v1` URLs.
  2. **Valid**: `listLmStudioNativeModelInfos` (`gemma-sdk/packages/sdk-agent/src/providers/lmStudioProvider.ts:116–130`) fetches `/api/v0/models` and checks `Array.isArray(model.capabilities)` (`line 126`), which is always `false` because `/api/v0/models` uses `type: "vlm"` (and `/api/v1/models` uses an object `capabilities: { vision: boolean }`). (Calibrated to `Medium` apples-to-apples with `argon` `BUG-22`.)

- **`BUG-17` (`PARTIALLY_VALID` | High | 2/3 sub-bugs)**:
  In `gemma-sdk/packages/sdk-agent/src/tools/applyPatch.ts`:
  - **Guarded at caller / Unreachable via `apply_patch` (1)**: (1) While `applyPatch` (`lines 190–211`) writes `newPath` and unlinks `oldPath` when `file.isRename` is true, its sole caller `createApplyPatchTool` (`gemma-sdk/packages/sdk-agent/src/tools/workspace.ts:1286–1291`) calls `applyPatch(workingDirectory, patchText, { maxBytes })` **without** `allowRenames: true`, so `validateRename` (`applyPatch.ts:216–223`) throws `Invalid patch: refusing implicit rename...` before lines `190–211` can execute.
  - **Valid (2)**: (2) `normalizePatchText` (`lines 153–163`) splits code lines containing literal `\n` into bare lines and unescapes `\"`, while `parsePatch` (`lines 94–96`) breaks on bare lines without checking hunk header counts, silently truncating hunks; (3) `parsePatch` (`line 24`) strips `\r\n` while `applyHunks` (`line 246`) splits disk files on `\n`, failing on every line of a CRLF file.

- **`BUG-18` (`VALID` | High | 2/2 sub-bugs)**:
  In `normalizeCommandWorkspaceRootedPaths` (`gemma-sdk/packages/sdk-tools/src/builtin.ts:125–156`):
  1. **Valid**: Any `/...` argument whose first segment does not exist at OS root `/` (`shouldTreatRootedPathAsWorkspaceRelative` at `lines 104–113`) — including `sed '/pattern/d'`, `awk '/foo/'`, and URL routes `"/api/health"` — is rewritten into `<workingDirectory>/...`.
  2. **Valid**: Line `145` escapes single quotes as `\'` inside `'...'` (invalid in POSIX shells), and line `149` runs a second unquoted regex pass over already-quoted strings, injecting `shellQuote(...)` single quotes inside double quotes.

- **`BUG-19` (`VALID` | High | 1/1 sub-bug)**:
  In `gemma-cli/packages/cli/src/runtime.ts:221`, `createRuntime` captures `const history = options.history ?? [];` inside the `runPrompt` closure (`lines 275, 308`). In `gemma-cli/packages/cli/src/tui.ts:1513, 1533`, `session.runtime.history = compactRuntimeHistory(session.runtime.history)` returns a **new array** once `history.length > 32` (`lines 1567–1577`), permanently detaching `session.runtime.history` from the `history` array read by `runtime.run()`.

- **`BUG-20` (`VALID` | High | 3/3 sub-bugs)**:
  1. **Valid**: Headless `runCli` (`gemma-cli/packages/cli/src/index.ts:46–65`) only restores `options.history` from `diagnostics.session`, ignoring stored `provider`, `model`, and custom `*Url` endpoints.
  2. **Valid**: `newSession` (`gemma-cli/packages/cli/src/diagnostics.ts:590–591`) stores `model: options.model` (`undefined` if `--model` was omitted), causing TUI `--resume` (`tui.ts:204, 219–223`) to reject the session (`typeof model === 'string'`) and fall back to `ollama/gemma4:26b`, while `runTui` (`tui.ts:120–125`) ignores `diagnostics.session.*Url`.
  3. **Valid**: `args.ts:165–170` (`case '--resume':`) only increments `i` when `options.resume !== 'latest'`, leaving `"latest"` in `argv` to set `options.prompt = 'latest'` and execute `"latest"` as a headless prompt.

- **`BUG-21` (`VALID` | High | 2/2 sub-bugs)**:
  1. **Valid**: `submit()` in `gemma-cli/packages/cli/src/tui/ink/App.tsx:352–365` (`void submit()` at `line 417`) and `runTui` (`tui.ts:153–158`) call `handleTuiLine` without a `catch` block, while `/model ollama` (`tui.ts:414, 718`), `/model <p> <m>` (`line 646`), `/settings maxTurns` (`lines 1683, 1696`), `/think` (`line 1720`), and `/resume` (`line 972`) throw or await `createRuntime` without `try/catch`.
  2. **Valid**: `runAcp` (`gemma-cli/packages/cli/src/acp.ts:88–105`) calls `JSON.parse(line)` (`line 99`) outside `handleRequest`'s `try/catch` and drops trailing non-newline `buffer` at EOF.

- **`BUG-22` (`VALID` | High | 2/2 sub-bugs)**:
  In `gemma-desktop/src/main/sessionStore.ts:478–529, 562–565`: `save()` stores pre-relocation `snapshot` and `appMessages` in memory before `relocatePersistedSessionArtifacts` rewrites `nextData` on disk, breaking preview URLs and overwriting `session.json` on the next `flush()`; `setSnapshot()` updates `this.sessionProjectPaths` without relocating artifacts.

- **`BUG-23` (`VALID` | High | 2/2 sub-bugs)**:
  In `gemma-desktop/src/main/ipc.ts:15498–15514`, `if (loadDefaultModelsRequested)` returns early at `line 15504`, skipping `refreshBootstrapModelSelection` (`setBootstrapState`) and `reconcileDefaultPrimarySessionsForSettingsChange`, stranding existing sessions on the old model and causing `resolveReloadModelSelection` (`lines 2483–2503`) to treat them as per-session model overrides.

- **`BUG-24` (`PARTIALLY_VALID` | High | 3/3 sub-bugs, minor partial inaccuracy on #3)**:
  In `gemma-desktop/src/main/projectBrowser.ts`:
  - **Valid (2)**: (1) `open()` (`lines 575–606`) awaits `loadURL` and `collectPageSnapshot` without re-checking `this.view` / `isDestroyed()` / `controlOwner`, crashing on destroyed `WebContents` if `close()` ran or overwriting `controlOwner: 'user'` back to `'agent'` if `releaseControlToUser()` ran; (2) `guardAgentNavigation` (`lines 1316–1339`) returns early when `!this.agentNavigationInProgress`, bypassing non-HTTP(S) checks after `open()`'s `finally` block.
  - **Partially Valid (1)**: (3) `setWindowOpenHandler` (`lines 1434–1438`) calls `this.navigate({ url })` without `sessionId` or `coBrowseActive`. In `navigate()` (`lines 657–664`), `sessionId` is wiped to `null` when `coBrowseActive === false` and `consoleEntries` is cleared, **but** `coBrowseActive` itself is preserved via `input.coBrowseActive ?? this.state.coBrowseActive` (`line 657`).

- **`BUG-25` (`VALID` | High | 2/2 sub-bugs)**:
  In `gemma-desktop/src/main/sessionAttachments.ts`: `isDirectSessionAttachment` (`lines 1174–1188`) and `buildDirectSessionAttachmentParts` (`lines 1118–1172`) omit `'video'`, sending zero `sampledFrames` `image_url` parts to vision models; and `dataUrl` branches (`lines 597–604, 761–776, 880–883`) omit unique suffixes in `assets/`.

- **`BUG-26` (`VALID` | High | 4/4 sub-bugs)**:
  1. **Valid**: `VoiceLiveSession` `socket.onclose` (`gemma-desktop/src/renderer/src/lib/voiceLiveSession.ts:138–141`) calls `this.emitClose()` without calling `this.microphone?.stop()` or `this.playback?.close()`.
  2. **Valid**: If `VoiceLiveSession.stop()` runs while `createVoiceLiveMicrophone.start()` (`voiceLiveAudio.ts:100–125`) is awaiting `getUserMedia()` or `audioWorklet.addModule()`, `stop()` sees `stream === null` and returns; when `getUserMedia()` resolves, `MediaStream` and `AudioContext` are created and leaked.
  3. **Valid**: `serverContent?.interrupted` (`voiceLiveSession.ts:233–235`) does not reset `this.partialOutput = ''`, concatenating interrupted partial output onto the next turn.
  4. **Valid**: `handleCreationToolCall` and `handleToolCall` (`useVoiceMode.ts:174, 255`) do not cross-check `chatPendingRef` vs `creationPendingRef`, allowing batched `start_new_chat` + `send_chat_message` tool calls to race.

- **`BUG-27` (`VALID` | Validated: Medium, Reported: High | 3/3 sub-bugs)**:
  1. **Valid**: `SpeechService` (`gemma-desktop/src/main/speechService.ts:83–277`) has no `shutdown()` and is never stopped on `before-quit` (`ipc.ts:12897`) or `speech:remove`/`speech:repair` (`ipc.ts:15210–15220`).
  2. **Valid**: `WhisperCppServer.shutdown()` (`gemma-desktop/src/main/speechServer.ts:178–198`) sets `this.child = null` without awaiting `this.startingPromise`, racing `startInternal()` during `await reserveTcpPort()` (`line 300`) and spawning an untracked daemon.
  3. **Valid**: `transcribe()` (`lines 160–162`) kills the shared `whisper-server` on any single chunk error, and `createInterface` (`line 317`) is never closed. (Calibrated to `Medium` apples-to-apples with `argon` `BUG-19`.)

- **`BUG-28` (`PARTIALLY_VALID` | Medium | 1/2 sub-bugs)**:
  - **Valid in `transport.ts` (1)**: `requestImageCache` and `requestBinaryAssetCache` (`gemma-sdk/packages/sdk-core/src/transport.ts:49–50, 286–294, 316–324`) are unbounded module-level `Map`s storing both `base64Data` and `dataUrl` and permanently caching rejected promises.
  - **Invalid in `content.ts` (1)**: The claim that `gemma-sdk/packages/sdk-agent/src/content.ts` (`lines 47–48, 253–259, 281–287`) contains `imageAssetCache` and `binaryAssetCache` is **false** — those caches do not exist in `content.ts` (`resolveImageAssetForRequest` and `resolveBinaryAssetForRequest` at `lines 149–206` read directly from disk without caching).

- **`BUG-29` (`VALID` | Medium | 2/2 sub-bugs)**:
  In `gemma-sdk/packages/sdk-core/src/transport.ts`: neither `parseSse` (`lines 589–651`) nor `parseJsonLines` (`lines 653–693`) wraps its loop in `try/finally` to cancel/release `reader` on early exit (such as `[DONE]` at `line 1133`), and `parseJsonLines` (`line 676`) calls `JSON.parse(line)` outside `try/catch`.

- **`BUG-30` (`VALID` | Medium | 2/2 sub-bugs)**:
  In `runShellCommand` (`gemma-sdk/packages/sdk-core/src/runtime.ts:760–848`): `options.signal?.aborted` is not checked before `spawn()` (`line 780`), and `abort` (`lines 827–830`) sends `SIGTERM` without scheduling the `SIGKILL` escalation timer used by `timeoutMs` (`lines 822–824`), leaking `SIGTERM`-trapping subprocesses.

- **`BUG-31` (`VALID` | Medium | 3/3 sub-bugs)**:
  1. **Valid**: `Agent.run` (`gemma-sdk/packages/sdk-agent/src/agent.ts:310–320`) skips `options.onTurn` when returning on `max_turns`.
  2. **Valid**: `repairInvalidJsonEscapes` (`agent.ts:2882`: `text.replace(/\\([^"\\/bfnrtu])/g, '$1')`) strips the second `\` of valid `\\d` backslash pairs when repairing malformed JSON.
  3. **Valid**: In `gemma-sdk/packages/sdk-agent/src/modelProfiles.ts`, `stripGemmaThoughtChannels` (`line 17`) only strips closed `<channel|>` blocks, `parseGemmaNativeToolCall` (`line 124`) is anchored with `^`, and `GemmaStructuredParser.parseKey` (`lines 263–274`) rejects `<|"|>key<|"|>` delimited keys.

- **`BUG-32` (`PARTIALLY_VALID` | Medium | 3/3 sub-bugs, partial inaccuracy on #1)**:
  - **Partially Valid (1)**: `isGemma4AudioModel` (`gemma-sdk/packages/sdk-agent/src/content.ts:88`) sets `audio: true` for `gemma4:12b` (disagreeing with `sdk-core/src/runtime.ts:487` which restricts audio to `e2b`/`e4b`), **but does not** set `audio: true` for all `gemma4` models (`26b`/`31b` return `false`, contrary to the report's claim).
  - **Valid (2)**: (2) `providerSupportsImages` (`content.ts:60`) hardcodes `'ollama' | 'lmstudio' | 'gemini'`, forcing `image: false` for `'llamacpp'`, `'litertlm'`, and `'omlx'` even when `explicitImage: true`; (3) `runningCommands` (`sdk-agent/src/tools/workspace.ts:850`) has no session-end cleanup hook, and `wait_command` (`line 2723`) ignores `args.signal`.

- **`BUG-33` (`VALID` | Medium | 3/3 sub-bugs)**:
  1. **Valid**: `fetchAndExtractUrl` (`gemma-sdk/packages/sdk-tools/src/web.ts:977–980, 1735–1743`) calls unguarded `JSON.parse(response.body)` whenever `looksLikeJson(body)` sees leading `{` or `[` (crashing on TOML, INI, Markdown, or log files).
  2. **Valid**: `web.ts:sleep()` (`line 581`), `requestText()` (`line 851`), `geminiApiSearch.ts:withTimeout()`/`buildApiSearchError()` (`lines 253–261, 406–418`), and `builtin.ts:fetch_url_safe` (`lines 1344–1363`) misclassify `AbortSignal` cancellations as `tool_execution_failed`/`{ ok: false }` and omit upfront `if (signal?.aborted)` checks.
  3. **Valid**: `resolveRipgrepPath()` (`gemma-sdk/packages/sdk-tools/src/workspace.ts:755–784`) permanently caches rejected download promises.

- **`BUG-34` (`VALID` | Medium | 3/3 sub-bugs)**:
  1. **Valid**: In `ResearchRunner.run` (`gemma-sdk/packages/sdk-node/src/research.ts:6824–6845`), the `news-sweep` source-bundle loop `catch` block omits `if (normalizedOptions.signal?.aborted === true) throw wrapped;` (unlike `lines 7080–7082`), continuing across remaining chunks after abort.
  2. **Valid**: `writeState()` (`research.ts:5348–5351`) writes `status.json` via non-atomic unserialized `fs.writeFile` concurrently across parallel model workers (`lines 6664–6690`).
  3. **Valid**: `GemmaDesktop.createSession` (`gemma-sdk/packages/sdk-node/src/index.ts:1495–1506, 1691–1702`) does not forward session-scoped `options.geminiApiKey`/`geminiApiModel` into `runSubsession` or `runResearchFromSnapshot`.

- **`BUG-35` (`VALID` | Medium | 2/2 sub-bugs)**:
  In `gemma-sdk/packages/sdk-tools/src/batch.ts:179–194`: `keyForSearchTask` omits `task.engine` and `task.recency`, and `keyForFetchTask` omits `task.maxChars`.

- **`BUG-36` (`PARTIALLY_VALID` | Medium | 2/3 sub-bugs)**:
  - **Valid (2)**: (1) Cancelled/failed tool turns leave `meta: { pending: true }` on history entries (`gemma-cli/packages/cli/src/tui.ts:1110`, `streamPrompt.ts:158–186`), stopping `stableHistoryCount` in `StaticHistory.tsx:98–101` from promoting subsequent entries into `<Static>`; (3) `runInteractiveShell` (`gemma-cli/packages/cli/src/shell.ts:50–71`) disables raw mode before `spawn()` and fails to restore `previousRawMode` inside `child.on('error')` (`lines 63–66`).
  - **Invalid / Unreachable (1)**: (2) The claim that concurrent out-of-workspace tool calls overwrite `permissionPrompt` in `gemma-cli/packages/cli/src/tui/ink/App.tsx:87–97` and deadlock the turn is **unreachable** (apples-to-apples with `argon` `BUG-15`: `Agent.run` in `sdk-agent/src/agent.ts:253–275` executes at most one `AgentAction` per turn and awaits tool execution and file permission checks strictly sequentially).

- **`BUG-37` (`VALID` | Medium | 3/3 sub-bugs)**:
  1. **Valid**: `runSessionClearInternal` (`gemma-desktop/src/main/ipc.ts:8944–9008`) never closes shell sessions, scheduled shell flushes, or browser/DevTools sessions, allowing running PTYs (`handleShellSessionUpdated` at `lines 1656–1691`) to re-inject shell output into cleared conversations.
  2. **Valid**: `ollamaLoadedConfigMatchesManagedProfile` (`gemma-desktop/src/shared/ollamaRuntimeConfig.ts:252–265`) is never imported or called in `ipc.ts` (`lines 2628, 3465`), and `isTrackedModelTargetResident` (`lines 2619–2659`) has no branch for LM Studio (`return true` at `line 2658`).
  3. **Valid**: `inspectGit` (`gemma-desktop/src/main/workspace.ts:93–114, 285–295`) outputs paths relative to `repoRoot` while `inspectFiles` (`lines 182–184, 214`) looks up paths relative to `rootPath`, breaking git status badges when `rootPath` is a subdirectory of a git repo.

- **`BUG-38` (`VALID` | Medium | 3/3 sub-bugs)**:
  1. **Valid**: `filePathToPreviewUrl` (`gemma-desktop/src/renderer/src/lib/inputAttachments.ts:110–126`) uses `encodeURI(normalizedPath)`, leaving `#` and `?` unencoded so Chromium truncates the URL path.
  2. **Valid**: `file://` URLs containing `%23` or `%3F` are double-encoded by `decodeURI` + `encodeURI` into `%2523`/`%253F`.
  3. **Valid**: `gemma-desktop-file://` (`gemma-desktop/src/main/index.ts:698`) runs `decodeURIComponent(...)` outside the `try/catch` block (`lines 708–715`), throwing an uncaught `URIError` on malformed `%` sequences.

- **`BUG-39` (`PARTIALLY_VALID` | Medium | 2/3 sub-bugs)**:
  - **Valid (2)**: (1) `applyCoBrowseInputGuard` (`gemma-desktop/src/main/projectBrowser.ts:1247–1314`) registers `wheel`/`touchstart`/`touchmove` on `window` without `{ passive: false }` (`line 1294`) and only in the top frame; (2) `chromeMcp.ts` (`lines 850, 867, 963, 1274`) checks truthiness (`!pageId`, `if (explicitPageId)`), rejecting valid `pageId: 0`.
  - **Invalid (1)**: (3) The claim that `AgentBrowserManager.disconnectSession` in `gemma-desktop/src/main/agentBrowser.ts:530–547` leaks `sessionRefs`, `activeSessionIds`, and `sessionStates` maps on `close` failure is **false** — `AgentBrowserManager` and those maps do not exist in `agentBrowser.ts` (`BrowserSessionManager` at `lines 1588–1632` is stateless and delegates `disconnectSession` to `this.cli.execText(sessionId, ['close']).catch(() => undefined)`).

- **`BUG-40` (`VALID` | Medium | 3/3 sub-bugs)**:
  1. **Valid**: `phaseRef.current` in `gemma-desktop/src/renderer/src/hooks/useReadAloudPlayer.ts:142–144` only updates in `useEffect`, so cached WAV hits (`readAloud.ts:1486–1522`) that immediately emit `'final-ready'` see stale `phaseRef.current === 'idle'` in `swapToFinalAudio` (`lines 507–553`) and set `phase: 'paused'`.
  2. **Valid**: `ReadAloudService.cancelCurrent()` (`gemma-desktop/src/main/readAloud.ts:1423–1439`) does not invalidate `this.loadingPromise` in `getModel()` (`lines 1750–1768`), and `synthesize()` (`line 1247`) awaits `ensureAssetsReady()` before registering `this.currentAbortController`.
  3. **Valid**: `App.tsx:2270–2314, 2392–2435` triggers `playAssistantNarration({ phase: 'submission', ... })` unconditionally even when `sendMessage` only queues the message on a busy session, and skips submission narration when the queue auto-drains.

- **`BUG-41` (`VALID` | Medium | 3/3 sub-bugs)**:
  1. **Valid**: `persistIncomingPdfAttachment` and `persistIncomingVideoAttachment` (`gemma-desktop/src/main/sessionAttachments.ts:750–777, 866–973`) leave `persistedSourcePath` on disk when validation or rendering fails.
  2. **Valid**: `extractPdfToCachedText` (`gemma-desktop/src/main/smartContent.ts:1598–1654`) renders all PDF pages to PNGs in `rendered-pages/` for OCR and never cleans up `renderedDir`.
  3. **Valid**: `useTalkSession` (`gemma-desktop/src/renderer/src/hooks/useTalkSession.ts:195–220`) sets `isGenerating: false` on `generation_stopping` and ignores `tool_approval` / `tool_approval_cleared` events.

- **`BUG-42` (`VALID` | Medium | 1/1 sub-bug)**:
  `maybeStartStartupWelcomeInternal()` (`gemma-desktop/src/main/ipc.ts:6950–6967`) sets `startupWelcomeCheckedForLaunch = true` (`line 6958`) and `useGlobalChatSession.ts:302` sets `startupWelcomeRequestedRef.current = true` *before* checking `if (!bootstrapState.ready)` (`ipc.ts:6965`), permanently locking out cold-launch startup welcomes whenever model bootstrap finishes after renderer mount.

- **`BUG-43` (`PARTIALLY_VALID` | Medium | 2/3 sub-bugs)**:
  - **Valid (2)**: (1) `AutomationStore.save()` (`gemma-desktop/src/main/automations.ts:242–254`) has no write queue, so unawaited `void automationStore.appendRunLog(...)` (`ipc.ts:9916`) races `completeRun` (`line 9975`) and `automations:delete` (`line 14478`); (2) `recoverInterruptedRuns()` (`automations.ts:98–133`) marks interrupted `'once'` runs as `'cancelled'` without clearing `nextRunAt`, causing `checkDueAutomations()` to re-run one-time automations on launch.
  - **Invalid (1)**: (3) Hardcoding `mode: 'build'` in `normalizeAutomationRecord` (`automations.ts:147`) and `ipc.ts:14405, 14446` is **intentional design** (apples-to-apples with `argon` `BUG-21.1`: automations are build-only across `automations:create`, `automations:update`, `automationToSummary`, and `runAutomation`).

- **`BUG-44` (`VALID` | Medium | 2/2 sub-bugs)**:
  In `gemma-desktop/src/main/userMemory.ts`: `buildUserMemorySystemSection` (`lines 69–82`) interpolates `trimmed` raw inside `<memory>...</memory></user_memory_context>` without escaping closing tags, allowing prompt-quarantine breakout; and `writeUserMemory` / `appendUserMemoryNote` (`lines 25–60`) perform non-atomic unserialized writes.

- **`BUG-45` (`VALID` | Medium | 3/3 sub-bugs)**:
  1. **Valid**: `updateSession` (`gemma-desktop/src/renderer/src/hooks/useAppState.ts:813–824`) and `bridge.automations.onChanged` (`lines 453–467`) dispatch `SET_ACTIVE_SESSION` / `SET_ACTIVE_AUTOMATION` after `await` without verifying that the active selection has not changed.
  2. **Valid**: `AppNotificationManager.deliver()` (`gemma-desktop/src/main/notifications.ts:241–263`) calls `rememberDedupeKey` (`line 251`) before `getDeliverySupport()` (`line 253`), and `app.on('browser-window-focus')` (`ipc.ts:10500–10508`) marks `windowFocused = true` when `menuBarPopupWindow` is focused while `mainWindow` is minimized.
  3. **Valid**: `ShellSessionManager.start()` (`gemma-desktop/src/main/shellSessions.ts:65, 121`) calls `node-pty` `spawn()` without `try/catch` and overwrites duplicate `terminalId`s without disposing; `AppTerminalManager.start()` (`gemma-desktop/src/main/appTerminal.ts:47–50`) ignores `workingDirectory` changes while running; and both `shutdown()` methods omit `.dispose()` on PTY listeners.

- **`BUG-46` (`VALID` | Low | 4/4 sub-bugs)**:
  1. **Valid**: `collapseLimitFor` (`gemma-cli/packages/cli/src/tui/history/tool.ts:56–60`) returns `Number.POSITIVE_INFINITY` at `line 57` (`if (entry.kind !== 'tool')`) before `line 58` checks `entry.kind === 'error'`, preventing failed tool outputs from collapsing.
  2. **Valid**: `visibleHistoryEntries` (`gemma-cli/packages/cli/src/tui/frame.ts:49–57`) clamps `scrollOffset` against `allLines.length - maxLines` (rendered lines) and then slices `entries` by `entries.length - session.scrollOffset` (entries).
  3. **Valid**: `clipStart(text, 0)` (`gemma-cli/packages/cli/src/tui/text/clip.ts:11–19`) evaluates `text.slice(-0)` (`text.slice(0)`), returning the full string instead of `''`.
  4. **Valid**: `writeModelPreference` (`gemma-cli/packages/cli/src/modelPreferences.ts:36–54`) writes to a fixed `${target}.tmp` path without a unique suffix or write queue.

- **`BUG-47` (`VALID` | Low | 3/3 sub-bugs)**:
  1. **Valid**: `mapDoctorModel` (`gemma-desktop/src/main/doctor.ts:464–598`) checks `runtime.runtime.id` instead of `model.runtimeId`, omits `input.machine.totalMemoryBytes` for `resolveManagedLmStudioProfile`, and omits `requestedOptions` for `omlx-openai` and `gemini-api`.
  2. **Valid**: `buildDoctorIntegrationChecks` (`doctor.ts:1282–1333`) never checks `!input.settings.tools.chromeMcp.enabled`, making `'disabled'` status unreachable.
  3. **Valid**: `workspace:start-watch` (`gemma-desktop/src/main/ipc.ts:15062–15072`) never binds `event.sender.once('destroyed', ...)` to remove watcher subscriptions, and `disposeAllWorkspaceWatchers()` (`workspaceWatcher.ts:181–186`) is never called on shutdown.

- **`BUG-48` (`VALID` | Low | 2/2 sub-bugs)**:
  1. **Valid**: `pendingThinkingSummariesRef.current` (`gemma-desktop/src/renderer/src/hooks/useAppState.ts:134–182`) adds `dedupKey` at `line 141` and never removes it in `.catch()`, when `!summary`, or when `currentSession.id !== sessionId`.
  2. **Valid**: `SidebarStateStore.commit()` (`gemma-desktop/src/main/sidebarState.ts:398–414`) calls `fs.writeFile(this.filePath, ...)` directly without `writeFileAtomic` or a write queue.

---

## 4. Cross-Model Comparison & Overlap Matrix

### Shared Valid Bug Clusters (26 Clusters / 37 Valid Sub-Bugs Found by Both Models)

| # | Shared Defect Cluster | `gemini-4-argon-high` | `carbon-b` | Validated Severity |
| :---: | :--- | :---: | :---: | :---: |
| 1 | `workspace_command_agent` executes `runShellCommand` directly without policy/approval checks | `BUG-01.1` | `BUG-04.3` | **Critical** |
| 2 | `buildCommandPolicy.ts` bypasses (`$()`, `` `...` ``, single `&`, unanchored verification regex, `find -delete`, `sed -i.bak`/`-ni`) | `BUG-02` (4) | `BUG-01.2, 01.3, 01.4, 01.6` | **Critical** |
| 3 | Lexical-only workspace path resolution (`sdk-tools`, `sdk-node`, Desktop `tooling.ts`) allows symlink escapes | `BUG-04.1` | `BUG-04.2` | **High** |
| 4 | `copyInstalledSkillToGemmaDesktopRoot` lacks path-containment check before `removePathIfPresent` (`skills.ts`) | `BUG-05.1` | `BUG-05` | **Medium** |
| 5 | `Agent.run()` omits `options.onTurn` callback when returning on `max_turns` (`sdk-agent/src/agent.ts:310–319`) | `BUG-08.3` | `BUG-31.1` | **Medium** |
| 6 | `sdk-runtime-gemini` `stream()` truncates `historyParts` to final SSE chunk & returns early on first `functionCall` | `BUG-09.1, 09.2` | `BUG-03.1, 03.2` | **High** |
| 7 | `sdk-agent` `GeminiProvider.extractText` mixes `part.thought === true` into `content` (`geminiProvider.ts:205–209`) | `BUG-09.4` | `BUG-11.1` | **High** |
| 8 | `ollama-native` `stream()` withholds all `text.delta` after `<thought>` and drops final delta on split `<` tag | `BUG-10.3` | `BUG-14.1, 14.2` | **High** |
| 9 | `SessionStore.save()` leaves pre-relocation paths in memory & `setSnapshot()` mutates `sessionProjectPaths` early | `BUG-11.1, 11.2` | `BUG-22.1, 22.2` | **High** |
| 10 | Video `sampledFrames` never sent as `image_url` parts, `dataUrl`/frame collisions in `assetDir`, and leaked source files | `BUG-17.1–17.3` | `BUG-25.1, 25.2` + `BUG-41.1` | **High** |
| 11 | `WhisperCppServer.transcribe()` kills daemon on any error, `SpeechService` never disposed on quit/remove, `readline` leak | `BUG-19.2, 19.3` | `BUG-27.1, 27.3` | **Medium** |
| 12 | `ReadAloudService.synthesize()` awaits `ensureAssetsReady()` before assigning `currentAbortController` | `BUG-20.2` | `BUG-40.2` | **Medium** |
| 13 | `AutomationStore.save()` performs unserialized concurrent `writeFileAtomic` calls (`automations.ts:242–254`) | `BUG-21.2` | `BUG-43.1` | **Medium** |
| 14 | `userMemory.ts` performs non-atomic `fs.writeFile` and unserialized read-modify-write in `appendUserMemoryNote` | `BUG-21.3` | `BUG-44.2` | **Medium** |
| 15 | Missing `/v1` and trailing-slash URL normalization across `lmstudio`, `llamacpp`, `litertlm`, and `omlx` adapters | `BUG-22.1` | `BUG-16.1` | **Medium** |
| 16 | `runShellCommand` (`sdk-core/src/runtime.ts`) ignores pre-aborted `AbortSignal` and skips `SIGKILL` escalation on abort | `BUG-23.1` | `BUG-30.1, 30.2` | **Medium** |
| 17 | `resolveRipgrepPath` (`sdk-tools/src/workspace.ts`) permanently caches rejected download promises | `BUG-23.2` | `BUG-33.3` | **Medium** |
| 18 | `parseSse`/`parseJsonLines` reader lock leaks, unguarded `JSON.parse(line)`, and unbounded `transport.ts` base64 caches | `BUG-23.3` | `BUG-28.1` + `BUG-29.1, 29.2` | **Medium** |
| 19 | `SessionEngine` (`appendAssistantResponse` / `completedFromFinalizationToolResponse`) drops assistant text on tool turns | `BUG-24.2` | `BUG-08.1` | **High** |
| 20 | `gemma-cli` ACP server (`runAcp` in `acp.ts`) crashes on unguarded `JSON.parse(line)` and drops trailing EOF buffer | `BUG-25` | `BUG-21.2` | **High / Med** |
| 21 | `ProjectBrowserManager` disables `guardAgentNavigation` after `open()` and `setWindowOpenHandler` wipes `sessionId` | `BUG-26.1, 26.2` | `BUG-24.2, 24.3` | **High / Med** |
| 22 | `settings:update` early return on `__loadDefaultModels: true` skips bootstrap state & session model reconciliation | `BUG-27.1` | `BUG-23.1, 23.2` | **High** |
| 23 | `runSessionClearInternal` (`sessions:clear-history`) leaves running background shells & browser/DevTools sessions alive | `BUG-27.2` | `BUG-37.1` | **Medium** |
| 24 | `gemma-desktop-file://` handler (`src/main/index.ts:698`) runs `decodeURIComponent` outside `try/catch` (`URIError`) | `BUG-27.3` | `BUG-38.3` | **Medium** |
| 25 | `useTalkSession.ts` clears `isGenerating: false` prematurely on `generation_stopping` | `BUG-28.2` | `BUG-41.3` | **Medium** |
| 26 | `AppNotificationManager.deliver()` records `dedupeKey` before checking `getDeliverySupport()` (`notifications.ts:251`) | `BUG-28.4` | `BUG-45.2` | **Medium** |

---

### Unique Valid Discoveries by Model

#### Uniquely Found by `gemini-4-argon-high` (29 Valid Sub-Bugs Across 22 Entries)
- **Critical (1)**:
  - `BUG-01.2`: `start_background_process` unconditionally returns `{ allowed: true }` in `createAppToolPermissionPolicy()` (`ipc.ts:6430–6446`), bypassing `evaluateBuildExecCommandPolicy` and `requestToolApproval`.
- **High (13)**:
  - `BUG-03` (2): macOS iTerm launcher (`terminals.ts:101–112`) AppleScript `write text` double-quote shell injection (`$()`, `` `...` ``) and single-backslash quote unescaping.
  - `BUG-04.3, 04.4` (2): `sdk-agent` `isWithinQuotedSubstitutionExpression()` skipping outside-workspace paths inside `"s=1; cat /etc/passwd; a=1"` and `extractAbsolutePathReferences()` ignoring `/` and returning `[]` on `win32`.
  - `BUG-06` (2): `SessionEngine.executeTurn()` completely bypassing `requireVerificationAfterMutation`, `requireFinalizationAfterMutation`, and `completionVerifier` when `buildValidationStatus.attempted === false` (`session.ts:2246–2407`) and on `finalizationStep = maxSteps + 1` (`lines 2994–3088`).
  - `BUG-07` (2): `SessionEngine.executeTurn()` leaving unpaired `assistant` tool-call messages in `this.history` on pre-tool `capability_unsupported` / empty-response throws (`session.ts:2189, 2611`) and stripping all step-1 tools when `mode.requiredTools` do not intersect `this.availableTools` (`lines 2111–2135`).
  - `BUG-08.1, 08.4` (2): `Agent.run()` accepting unverified/broken final answers as `completed` after 2 retries (`agent.ts:228–250`) and pushing bare `{ role: 'tool' }` on unknown tool (`line 262`).
  - `BUG-09.3` (1): `sdk-runtime-gemini` `buildGenerateBody()` emitting consecutive `role: "user"` entries on parallel tool results (HTTP 400).
  - `BUG-10.1, 10.2` (2): `sdk-runtime-ollama` `normalizeInlineToolArguments()` injecting unescaped quotes inside string literals containing `{ key:` / `, key:` and `extractBalancedSection()` ignoring `<|"|>...<|"|>` delimiters.
  - `BUG-13` (1): `acquirePrimaryModelLease()` check-then-act race + silent return in `ensurePrimaryModelTargetLoadedUnlocked()` granting concurrent primary leases without loading the target model (`ipc.ts:2666–2672, 4014–4045`).
  - `BUG-14` (2): `sendSessionMessageInternal()` early return on `autoCompletedPlanExit` (`exit_plan_mode`) skipping model-override/CoBrowse restoration, and Assistant Chat heartbeat `restart` continuation running after override restoration and leaking `restartInstruction` into persisted history on error/abort (`ipc.ts:11696–11997`).
  - `BUG-16` (2): `ProjectBrowserManager` cross-session CoBrowse takeover when `controlOwner === 'user'` (`isUserControlledCoBrowse` returning `false` when `input.sessionId !== this.state.sessionId`) and `navigate()` `.catch()` clobbering state on `ERR_ABORTED (-3)`.
- **Medium (15 across 9 entries)**:
  - `BUG-05.2, 05.3` (`AutomationStore.remove` `.json` path traversal + `skills.ts` CLI flag injection), `BUG-12` (`createAppTools` capturing browser/DevTools managers by value), `BUG-18` (`useSessionTouchedFiles` PascalCase tool names + queue drain `useEffect` race), `BUG-19.1` (`SpeechRuntimeManager.inspect()` spawning `whisper-server` on every check), `BUG-20.1` (`ReadAloudService.getModel()` leaking duplicate `Worker` threads), `BUG-22.2, 22.3` (`sdk-runtime-llamacpp` missing inferred capabilities/`apiKey` + `sdk-agent` providers dropping `topK`), `BUG-23.2` (`spawnCollectLines` pre-abort + `resolveFdPath` cached `undefined`), `BUG-24.1` (`compact()` leading/consecutive `assistant` messages + duplicated `retainedTail`), `BUG-26.3` (`ProjectBrowserManager.close()` clearing `hostWindow`), `BUG-27.2, 27.3` (`clearTalkSessionInternal` browser leak, compaction/research approval override loss, `workspaceWatcher` error leak), `BUG-28.1` (`useVoiceMode` surface-adoption race killing voice session).

#### Uniquely Found by `carbon-b` (83 Valid Sub-Bugs Across 39 Entries)
- **Critical (6)**:
  - `BUG-01.1, 01.5, 01.6 (partial)` (2): `buildCommandPolicy.ts` `normalizeCommand` collapsing `\r\n` before `CHAIN_OR_REDIRECTION_PATTERN` (`ls\nrm -rf src` allowed), `env -u ls rm -rf src` flag-argument shifting, and `sort -o` / `awk -i` / `git branch -D` bypasses.
  - `BUG-02` (2): Shell command injection in `sdk-agent` `run_tests` via unquoted whitespace-free `file`/`name` arguments (`workspace.ts:1567`) and broken execution on `()`/`[]` paths.
  - `BUG-04.1, 04.4` (2): `sdk-agent` `resolveWritableInside` running `mkdir(parent)` before `realpath(parent)` containment check and following existing leaf symlinks (`workspace.ts:236–246`), plus `sdk-tools` `collectToolPathInputs` ignoring `exec_command` command strings and Windows cross-drive `inside()` omitting `!isAbsolute(rel)`.
- **High (33)**:
  - `BUG-06` (3): `buildMode.ts` `commandPassed || browserPassed` masking later failed tests, `peek_background_process` `status === "running"` mapped to `exitCode: 0`, and failed tools recorded as mutations/finalizations.
  - `BUG-07` (2): `typeof null === "object"` dereference crashes across `transport.ts` & `sdk-runtime-*` and trailing `"usage": null` overwriting token usage.
  - `BUG-08.1 (partial), 08.2, 08.3` (2): `SessionEngine` discarding `reasoning` on final turns, leaving dangling `userMessage` on Step-1 abort/error, and `runStreamed` closing `queue` synchronously on abort before `error.raised`.
  - `BUG-09` (2): Synchronous $O(N \times M)$ LCS matrix in `fileEdits.ts` freezing/OOMing main thread on large files and `splitDiffLines` erasing trailing-newline diffs.
  - `BUG-10` (2): `ModelProtocolMonitor` false-positive `ProtocolRetryError` aborting valid `write_file`/`apply_patch` streams with 8+ repeated elements and $O(N^2)$ per-chunk rescan.
  - `BUG-11.2, 11.3` (2): `GeminiProvider` `parseSse` dropping unterminated final SSE events on EOF and leaking stream reader locks.
  - `BUG-12` (4): `OpenAICompatibleLocalProvider` dropping native tool calls in `generateTextOnce` and on `finish_reason: "stop"`, concatenating partial retry chunks, and leaking `undici.Agent` pools.
  - `BUG-13` (3): `OpenAICompatibleLocalProvider` ignoring `contextTokens`, `withOllamaOpenAICompatibleSettings` dropping `num_ctx`/`keep_alive`, and `createOllamaOpenAICompatibleAdapter` omitting `lifecycle`.
  - `BUG-17.2, 17.3` (2): `applyPatch` `normalizePatchText` splitting source lines with literal `\n` / truncating hunks and 100% hunk match failure on CRLF files.
  - `BUG-18` (2): `normalizeCommandWorkspaceRootedPaths` (`sdk-tools/src/builtin.ts`) rewriting `/regex/` and `/route` arguments into workspace paths and emitting broken `\'` POSIX quoting.
  - `BUG-19` (1): `gemma-cli` TUI conversational memory permanently freezing after 32 messages due to `compactRuntimeHistory` returning a new array while `createRuntime` reads a closure-captured `history` reference.
  - `BUG-20` (3): `gemma-cli` `--resume` dropping stored provider/model/endpoint URLs, leaving default `model: undefined`, and `--resume latest` running `"latest"` as a headless prompt.
  - `BUG-21.1` (1): `gemma-cli` TUI `App.tsx` `submit()` missing `catch` block (`void submit()`) and slash commands (`/model`, `/settings`, `/think`, `/resume`) crashing the TUI.
  - `BUG-24.1` (1): `ProjectBrowserManager.open()` async race with `close()` / `releaseControlToUser()` crashing on destroyed `WebContents` or revoking user CoBrowse takeover.
  - `BUG-26` (4): `VoiceLiveSession` leaking mic/`AudioContext` on `socket.onclose` and `getUserMedia()` start/stop race, concatenating barge-in transcripts, and racing concurrent voice tool calls.
- **Medium (35) & Low (9)**:
  - `BUG-15.1` (`?key=` URL query param), `BUG-16.2` (`lmStudioProvider.ts` `Array.isArray(capabilities)` bug), `BUG-27.2` (`WhisperCppServer.shutdown()` vs `startInternal()` race), `BUG-31.2, 31.3` (`repairInvalidJsonEscapes` `\\d` corruption & `modelProfiles.ts` parser bugs), `BUG-32` (`gemma4:12b` audio mismatch, hardcoded image allowlist, leaked `ManagedShellCommand` / un-aborted `wait_command`), `BUG-33.1, 33.2` (`fetchAndExtractUrl` `looksLikeJson` crash & web/search abort misclassification), `BUG-34` (`ResearchRunner` `news-sweep` swallowed abort, `status.json` race, dropped session `geminiApiKey`), `BUG-35` (`batch.ts` dedup keys missing `engine`/`recency`/`maxChars`), `BUG-36.1, 36.3` (Ink TUI stuck `meta.pending` & `shell.ts` raw mode leak), `BUG-37.2, 37.3` (`ollamaLoadedConfigMatchesManagedProfile` unused, LM Studio residency always `true`, subdirectory git status bug), `BUG-38.1, 38.2` (`filePathToPreviewUrl` `#`/`?` truncation & double-encoding), `BUG-39.1, 39.2` (passive CoBrowse listeners & `chromeMcp.ts` `pageId: 0` falsy check), `BUG-40.1, 40.3` (stale `phaseRef` trapping cached Read Aloud in `'paused'` & premature queued narration), `BUG-41.2` (`smartContent.ts` leaked `rendered-pages/` OCR PNGs), `BUG-42` (cold-launch Startup Welcome permanently skipped before `bootstrapState.ready`), `BUG-43.2` (`'once'` automations re-running after crash), `BUG-44.1` (`</memory></user_memory_context>` XML tag injection), `BUG-45.1, 45.3` (`updateSession` active-session hijack & PTY manager disposable/spawn bugs), `BUG-46` (4 TUI rendering/clip/preference bugs), `BUG-47` (3 Doctor mapping & watcher leak bugs), `BUG-48` (2 thinking-summary dedup lockout & `SidebarStateStore` non-atomic write bugs).

---

### Qualitative Comparison of Audit Styles

| Dimension | `gemini-4-argon-high` | `carbon-b` |
| :--- | :--- | :--- |
| **Coverage Strategy** | Selective, invariant-driven deep dives into main-process orchestration (`ipc.ts`), session engine state machines (`session.ts`), and security gates (28 entries / 74 sub-bugs). | Systematic, exhaustive sweep across all 9 architectural areas including CLI/TUI internals, provider adapters, batch/research tools, and renderer hooks (48 entries / 126 sub-bugs). |
| **Greatest Strengths** | Best at spotting **multi-step control-flow & state-restoration bypasses** in large orchestrators: caught `SessionEngine.executeTurn` skipping verification/finalization when `attempted === false` (`BUG-06`), `acquirePrimaryModelLease` race (`BUG-13`), `sendSessionMessageInternal` early return on `exit_plan_mode` (`BUG-14`), `start_background_process` approval bypass (`BUG-01.2`), iTerm AppleScript RCE (`BUG-03`), and cross-session CoBrowse hijack (`BUG-16`). | Best at **cross-package depth, data-plane edge cases, and CLI/TUI fidelity**: caught TUI 32-message history freeze (`BUG-19`), `--resume` broken state/argv (`BUG-20`), `run_tests` shell injection (`BUG-02`), `buildCommandPolicy` newline-stripping dead code & `env -u` shift (`BUG-01`), `ModelProtocolMonitor` mid-JSON false positives (`BUG-10`), `typeof null === "object"` crashes (`BUG-07`), and `OpenAICompatibleLocalProvider` dropped tool calls & `num_ctx` (`BUG-12`, `BUG-13`). |
| **Primary Failure Modes** | Assumed concurrent execution where loops are sequential (`BUG-15` concurrent approvals in `SessionEngine`, `BUG-08.2` batched tool actions in `Agent.run`), and missed existing field/signal wiring in two spots (`outputPath` in `PATH_INPUT_FIELD_NAMES` in `BUG-04`, `AbortSignal` in `smartContent.ts` in `BUG-20`, `useGlobalChatSession` state reset in `BUG-28`). | Occasionally extrapolated a real bug in one module onto a neighboring module without verifying the symbol existed (`BUG-28` citing non-existent `imageAssetCache` in `content.ts`, `BUG-39.3` citing non-existent `AgentBrowserManager` in `agentBrowser.ts`), and missed caller-level guards once (`BUG-17.1` `allowRenames` omitted in `workspace.ts`). |
| **Complementarity** | High: `29 / 66` (**43.9%**) of `argon`'s valid sub-bugs were completely missed by `carbon-b`. | High: `83 / 120` (**69.2%**) of `carbon-b`'s valid sub-bugs were completely missed by `argon`. |
