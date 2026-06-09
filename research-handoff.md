# Handoff: Neovim-as-Modal-Engine Integration for JetBrains IDE Plugin

## User intent

The user wants to build a JetBrains IDE plugin that integrates Neovim as the modal editing engine inside JetBrains IDEs. They have already created a local repository using the IntelliJ Platform Plugin SDK. They explicitly do **not** want implementation actions in this handoff. They want the important findings from the research preserved so a fresh agent can continue from the same understanding.

The target architecture the user prefers is **embedding Neovim as the modal engine**, not merely copying Vim behavior. The plugin should ideally let Neovim provide modal semantics, commands, motions, operators, registers, macros, and related behavior, while JetBrains remains the visible editor and IDE feature host.

## Main conclusion from research

The most feasible architecture is a **hybrid native-editor integration**:

JetBrains’ own `Editor` and `Document` remain the visible text editor and source-of-truth UI surface. Neovim runs as an embedded child process, likely via `nvim --embed`, and acts as the modal editing engine through RPC. The plugin captures input from the JetBrains editor, forwards modal-mode input to Neovim, mirrors text changes between JetBrains and Neovim buffers, and projects Neovim state such as mode, command line, messages, and possibly highlights back into the JetBrains UI.

The research strongly argues **against** trying to replace the JetBrains editor with a full Neovim-rendered UI as the main product architecture. A full renderer is possible in principle using Neovim’s UI protocol, but it would require rebuilding too much of JetBrains’ native editor experience: gutters, diagnostics, inlays, code completion UI, refactoring affordances, breakpoints, inspections, accessibility behavior, and remote-development behavior.

The best framing is:

> Neovim should be embedded as the modal editing engine. JetBrains should remain the editor renderer, document owner, PSI/code-intelligence host, and IDE action provider.

## VSCode Neovim findings

The VSCode Neovim extension is the closest public reference architecture.

Important findings:

* VSCode Neovim runs a real embedded Neovim instance rather than reimplementing Vim behavior.
* It keeps the host editor as the visible editor surface.
* It delegates many host-native features to VSCode, especially insert-mode typing, completion, snippets, LSP integration, multi-cursor support, and general editor integration.
* It uses manager-style components for synchronization, typing, buffers, cursor state, messages, and mode handling.
* Its design validates the “embedded Neovim backend + host-native editor frontend” approach.
* It documents that Neovim UI events are useful but incomplete for some integration needs, so it uses Lua/autocommand shims and custom events where the UI protocol does not expose enough semantic state.
* Its `TypingManager` concept is especially relevant: input handling changes depending on Neovim mode. In insert mode, the host editor should usually be allowed to handle typing natively. In normal/visual/operator-pending/command modes, input is forwarded to Neovim.

The key conceptual lesson from VSCode Neovim is that the integration should not make every keystroke a raw Neovim operation. Host-native insert mode is important for latency, IME behavior, completion, snippets, and general IDE compatibility.

## IdeaVim findings

IdeaVim is the most important JetBrains-side reference, especially for input capture.

Relevant findings:

* IdeaVim captures ordinary typed characters through a typed-action path.
* `VimTypedActionHandler` is a central reference point. Its purpose is to receive regular keystrokes and route them into IdeaVim’s key handling.
* Shortcut-conflicted keys are handled separately through action-based handling.
* `VimShortcutKeyAction` is important because some keys never arrive as plain typed characters; JetBrains routes them through the Action System because they are registered as IDE shortcuts.
* This implies that a Neovim engine plugin will likely need two input paths:

  1. A typed-character path for normal text/editor typing.
  2. An action/shortcut path for keys intercepted by the IDE keymap.
* IdeaVim’s support for mapping JetBrains actions via `<Action>` is conceptually important. A Neovim integration should expose a similar bridge so Neovim mappings can invoke JetBrains IDE actions directly instead of simulating IDE shortcuts.
* IdeaVim internals are useful for architectural study, but not necessarily safe to depend on directly. Some relevant IdeaVim classes are internal or implementation-specific, and JetBrains discourages depending on internal APIs.

The important IdeaVim lesson is that **input capture in JetBrains is split between typed-action handling and shortcut/action handling**. A Neovim-backed plugin should expect the same split.

## JetBrains Platform API findings

The JetBrains APIs most relevant to this design are:

* `Editor`
* `Document`
* `DocumentListener`
* `EditorFactoryListener`
* `TypedActionHandler`
* `TypedHandlerDelegate`
* `EditorActionManager`
* Action System / `AnAction`
* `VirtualFile`
* `FileDocumentManager`
* `PsiDocumentManager`
* `FileEditorManager`
* possibly `FileEditorProvider` only if experimenting with a full custom editor tab

Important API conclusions:

* The visible text model in JetBrains is the `Document`.
* The stable file identity is usually `VirtualFile`.
* `Document` objects are not meant to be cached forever without care; they are tied to editor/file lifecycle.
* Document writes need to respect JetBrains write-action and command/undo rules.
* UI work belongs on the EDT.
* Blocking I/O, including Neovim process management and RPC, should not run on the EDT.
* `EditorFactoryListener.editorCreated()` is a likely way to attach per-editor bridge state.
* `TypedActionHandler` via `EditorActionManager` is the public input interception path for typed characters.
* `TypedHandlerDelegate` may be relevant when cooperating with completion and typed-character behavior.
* The Action System is the right mechanism for shortcut-conflicted keys and for exposing JetBrains IDE actions to Neovim mappings.
* `FileEditorProvider` is relevant only for a custom editor surface, which is not the recommended main architecture.

## Neovim API findings

The Neovim side has two distinct API families relevant to this plugin.

### Buffer/content APIs

Relevant for actual document synchronization:

* `nvim_buf_attach()`
* buffer update events
* `changedtick`
* `nvim_buf_set_text()`
* `nvim_buf_set_lines()`
* `nvim_paste()`

Key findings:

* `nvim_buf_attach()` can subscribe to buffer update events and provide structured change notifications.
* `changedtick` is important for versioning and avoiding synchronization loops.
* `nvim_buf_set_text()` is better for partial-line edits than replacing entire lines, because it better preserves unaffected metadata such as extmarks.
* `nvim_paste()` is better than feeding many characters with `nvim_input()` for paste-like blocks and helps preserve dot-repeat semantics.

### UI/state APIs

Relevant for projecting Neovim state into JetBrains:

* `nvim_ui_attach()`
* `ext_linegrid`
* `ext_cmdline`
* `ext_messages`
* `ext_multigrid`
* mode-change and redraw events
* `flush` batching semantics

Key findings:

* Neovim’s UI protocol can support a full external UI.
* New external UIs are expected to use `ext_linegrid`.
* `ext_cmdline` and `ext_messages` are useful for rendering command-line and message state in the host.
* Redraw events must be processed in order and displayed only after `flush`.
* For this plugin, the UI protocol should probably be used for state such as mode, command line, messages, and optional highlighting—not for rendering the whole text editor.

## Recommended ownership model

The most promising ownership model is mode-dependent.

### Insert mode

JetBrains should own actual text insertion.

Reasons:

* Preserves native typing latency.
* Preserves IME behavior.
* Preserves JetBrains completion, snippets, auto-pairing, live templates, and editor typing affordances.
* Preserves the natural JetBrains undo stack for ordinary typing.
* Aligns with VSCode Neovim’s successful architecture.

In insert mode, JetBrains document changes should be mirrored into the Neovim buffer via document listeners and Neovim buffer/paste APIs.

### Normal/visual/operator-pending/command modes

Neovim should own modal semantics.

Keystrokes should be forwarded to Neovim, probably via `nvim_input()`. When Neovim changes its buffer, those changes should be applied back to the JetBrains `Document` in a coalesced write command.

This preserves real Neovim semantics for motions, operators, macros, registers, command-line operations, and dot-repeat behavior while still keeping JetBrains as the visible editor.

## Synchronization findings

Synchronization is the hardest part of the project.

The plugin will need to handle:

* JetBrains-to-Neovim document changes.
* Neovim-to-JetBrains buffer changes.
* Cursor and selection projection.
* Mode transitions.
* Undo grouping.
* Avoiding ping-pong loops.
* Handling full-buffer resync when versions diverge.
* Buffer lifecycle across tabs/files.
* File reload/save interactions.
* Multiple editors for the same file.
* Multiple files/buffers.
* External file changes.

Important design findings:

* Use explicit versioning/guards. JetBrains document versioning plus Neovim `changedtick` should be used to detect stale updates.
* Use recursion locks or origin markers to avoid applying a JetBrains document change, mirroring it into Neovim, receiving it back from Neovim, and applying it again.
* In normal-mode operations, Neovim-originated changes should be batched into one JetBrains command/write action where possible, so undo behavior is sensible.
* Insert-mode typing should remain native JetBrains typing whenever possible.
* Buffer mapping should likely key JetBrains `VirtualFile`/`Document` to Neovim buffer handles.
* Do not let Neovim independently write files behind JetBrains’ back except for carefully controlled save flows, because JetBrains VFS/PSI state can become stale.

## Undo findings

Undo is a major risk area.

JetBrains undo units are based on commands/write actions. Neovim undo has its own semantics. A naive bridge that applies every small Neovim change as a separate JetBrains document edit will produce bad undo behavior.

Research conclusion:

* Native insert-mode typing should use JetBrains undo.
* Neovim-originated commands should be grouped into coherent JetBrains undo commands.
* Paste-like changes should consider `nvim_paste()` because it preserves Neovim semantics better than raw character input.
* Undo equivalence between JetBrains and Neovim will probably be imperfect at first and should be treated as a core design challenge.

## Rendering findings

Three rendering strategies were compared.

### 1. Native JetBrains editor rendering

This is the recommended path.

JetBrains renders the editor. Neovim provides modal semantics. The plugin overlays or integrates Neovim state where needed.

Advantages:

* Preserves JetBrains editor features.
* Best compatibility with code intelligence.
* Best path for debugging, diagnostics, inlays, breakpoints, completion, and refactoring.
* Closest to VSCode Neovim’s proven design.
* More feasible as an IntelliJ Platform plugin.

Risk: synchronization and key handling remain hard.

### 2. Full Neovim renderer inside a JetBrains editor tab

Possible in principle using Neovim UI protocol and a custom `FileEditorProvider`.

Not recommended as the main architecture.

Problems:

* Rebuilds too much of JetBrains editor UX.
* Loses native editor features unless they are reimplemented or bridged manually.
* High risk around diagnostics, completion, inlays, gutter, debugging, accessibility, and remote dev.
* Becomes more of a “Neovim GUI inside JetBrains” than a JetBrains editor integration.

### 3. Terminal-based Neovim

Useful only as a prototype or fallback.

Not a good product architecture because it does not integrate deeply with JetBrains editor features.

## IDE feature integration findings

JetBrains should remain the source of code intelligence.

This means:

* Do not try to make Neovim LSP the primary LSP/completion/diagnostics provider inside JetBrains.
* Let JetBrains handle completion, inspections, quick fixes, refactorings, navigation, debugging, and project model.
* Expose a Neovim-to-JetBrains action bridge so Neovim mappings can invoke IDE actions.
* Avoid duplicating language intelligence layers.

The plugin should treat Neovim as the editing/modal engine, not as the IDE engine.

## Action bridge findings

A Neovim-backed plugin should almost certainly provide an action bridge.

Conceptually:

* User maps a Neovim key or command.
* Neovim sends an RPC request to the plugin.
* Plugin invokes a JetBrains action through the Action System.
* JetBrains shows native UI for rename, quick fix, go to declaration, completion, etc.
* Plugin then resynchronizes cursor/document/mode state as needed.

This mirrors IdeaVim’s `<Action>` idea and avoids brittle key simulation.

## Threading and process findings

Neovim process management and RPC should run off the EDT.

JetBrains rules to preserve:

* UI work on EDT.
* Write actions/commands for document mutation.
* No blocking I/O on EDT.
* Use background/coroutine/IO dispatching for external process communication.
* Be careful with read/write locks and PSI/document commits.

Neovim side:

* `nvim_input()` is asynchronous/non-blocking.
* `nvim_paste()` is better for block insertion.
* UI redraw events must be processed in order and flushed coherently.

The plugin probably needs separate conceptual lanes:

1. Frontend/editor lane for key capture and UI.
2. RPC/process lane for Neovim communication.
3. Sync lane for serializing document, cursor, and mode updates.

## Remote Development / Split Mode findings

Remote Development / Split Mode should not be treated as part of the initial mental model unless explicitly targeted.

JetBrains documentation distinguishes frontend, backend, and shared APIs. Typing assistance belongs on the frontend because latency is critical. A plugin that handles typing from the backend can appear functionally correct but feel bad in remote contexts.

For the local repo’s likely initial development, assume monolithic local IDE support first. Remote/Split Mode is a separate architectural concern.

## Security findings

The main security risk is not only launching Neovim, but what Neovim is allowed to load or execute.

Important points:

* The plugin should be careful with project-local Neovim config/plugin execution.
* Trusted Project behavior matters.
* Do not automatically execute arbitrary project-local shell commands or Neovim config in untrusted projects.
* User-supplied Neovim path is probably safer and simpler for early versions than bundling Neovim binaries.
* Sensitive values should use JetBrains secure storage where applicable.

## Packaging findings

For early releases, requiring a user-installed Neovim binary is likely better than bundling binaries.

Reasons:

* Simpler plugin artifact.
* Avoids cross-platform native binary packaging complexity.
* Matches VSCode Neovim’s general expectation that users provide Neovim.
* Lets the plugin focus on integration first.

Later, bundling Neovim could be considered but would add size, verification, update, and platform-resolution complexity.

## Testing findings

Important test areas:

* Key translation.
* Mode transitions.
* Document delta computation.
* Changedtick/version handling.
* Undo grouping.
* Insert-mode handoff.
* Neovim-originated normal-mode edits.
* Cursor and selection projection.
* Multi-file/buffer behavior.
* Completion popup behavior during insert-mode transitions.
* Gutter/debug/diagnostic regression behavior.
* Command-line/message UI.
* Plugin compatibility across JetBrains IDE versions.

JetBrains light tests are useful for isolated logic. Heavier/integration tests are needed for editor/document/action-system behavior.

## Known hard problems

The hardest technical problems are:

* Correct synchronization without lag or loops.
* Undo model reconciliation.
* Shortcut capture across JetBrains keymaps.
* Preserving completion and typing affordances.
* Mapping Neovim visual/block modes to JetBrains selection/caret APIs.
* Supporting multiple carets.
* Supporting multiple editors for one file.
* Handling file reload/save/external changes.
* Keeping PSI/VFS/document state coherent.
* Avoiding degraded UX in Remote Development.
* Deciding how much Neovim UI state to render in JetBrains.
* Handling Neovim plugins that expect to own the whole UI or LSP stack.

## Important source references from the research

Primary sources examined:

* VSCode Neovim README: `https://github.com/vscode-neovim/vscode-neovim/blob/master/README.md`
* VSCode Neovim CONTRIBUTING: `https://github.com/vscode-neovim/vscode-neovim/blob/master/CONTRIBUTING.md`
* IdeaVim plugin XML: `https://raw.githubusercontent.com/JetBrains/ideavim/master/src/main/resources/META-INF/plugin.xml`
* IdeaVim `VimTypedActionHandler`: `https://github.com/JetBrains/ideavim/blob/master/src/main/java/com/maddyhome/idea/vim/VimTypedActionHandler.kt`
* IdeaVim `VimShortcutKeyAction`: `https://github.com/JetBrains/ideavim/blob/master/src/main/java/com/maddyhome/idea/vim/action/VimShortcutKeyAction.kt`
* IdeaVim `IjVimEditor`: `https://github.com/JetBrains/ideavim/blob/master/src/main/java/com/maddyhome/idea/vim/newapi/IjVimEditor.kt`
* Neovim API docs: `https://neovim.io/doc/user/api/`
* Neovim UI events docs: `https://neovim.io/doc/user/api-ui-events/`
* JetBrains editor events docs: `https://plugins.jetbrains.com/docs/intellij/editor-events.html`
* JetBrains documents docs: `https://plugins.jetbrains.com/docs/intellij/documents.html`
* JetBrains working with text docs: `https://plugins.jetbrains.com/docs/intellij/working-with-text.html`
* JetBrains virtual file docs: `https://plugins.jetbrains.com/docs/intellij/virtual-file.html`
* JetBrains threading model docs: `https://plugins.jetbrains.com/docs/intellij/threading-model.html`
* JetBrains coroutine dispatchers docs: `https://plugins.jetbrains.com/docs/intellij/coroutine-dispatchers.html`
* JetBrains action system docs: `https://plugins.jetbrains.com/docs/intellij/action-system.html`
* JetBrains Split Mode / Remote Development docs: `https://plugins.jetbrains.com/docs/intellij/split-mode-and-remote-development.html`
* JetBrains frontend/backend/shared APIs docs: `https://plugins.jetbrains.com/docs/intellij/frontend-backend-shared-apis.html`

## State of the prior research plan

The prior research plan had these statuses:

* Review VSCode Neovim architecture: completed.
* Analyze IdeaVim input capture and key handling: completed.
* Investigate JetBrains editor APIs and extension points: partially completed / in progress at the time, but enough was gathered to identify the key APIs.
* Identify integration challenges: substantially covered in the final report.
* Propose feasible plugin design options: substantially covered in the final report.

## Bottom-line architecture to preserve

The intended architecture going forward should be remembered as:

> A JetBrains native editor plugin that embeds Neovim as an RPC-driven modal engine. JetBrains owns rendering, document UI, code intelligence, completion, diagnostics, refactoring, debugging, and IDE actions. Neovim owns modal semantics, motions, operators, command-line behavior, registers, macros, and Vim/Neovim editing semantics. The plugin bridges the two through input capture, buffer synchronization, mode projection, and an IDE action bridge.

