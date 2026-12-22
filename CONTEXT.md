# Idea Neovim

Idea Neovim is a JetBrains plugin that embeds Neovim as the modal editing engine while leaving JetBrains as the visible editor and IDE host. This context exists to keep the project language precise as the integration boundary is designed.

## Language

**Idea Neovim**:
The JetBrains plugin being built in this repository. It integrates Neovim into JetBrains IDEs rather than reimplementing Vim behavior from scratch.
_Avoid_: plugin, integration, editor

**Modal Engine**:
The part of the system that owns modal editing semantics such as modes, motions, operators, registers, and command execution. In this project, Neovim is the modal engine.
_Avoid_: renderer, text editor

**Host Editor**:
The visible JetBrains editor surface that renders text and preserves native IDE features such as completion, inspections, and editor UI. The host editor is not the modal engine.
_Avoid_: Neovim UI, frontend

**First Shippable Product**:
The initial supported scope for Idea Neovim. It covers one local file in one JetBrains editor tab, with JetBrains owning insert-mode text entry and Neovim owning normal, visual, operator-pending, and command semantics.
_Avoid_: MVP, prototype

**Host-Native Insert Mode**:
The insert-mode strategy where JetBrains performs actual text insertion and the resulting document changes are mirrored into Neovim. This preserves JetBrains typing behavior even though some Neovim insert-mode semantics are deferred.
_Avoid_: true Neovim insert mode, raw key forwarding

**Authoritative Document State**:
The rule that JetBrains owns the canonical text state for the file being edited in the first shippable product. Neovim holds a synchronized working copy that must be repaired from JetBrains when divergence is detected.
_Avoid_: dual source of truth, Neovim-owned file state

**JetBrains-Owned Save Flow**:
The rule that file writes go through JetBrains save APIs rather than direct Neovim disk writes. Neovim may express save intent, but JetBrains performs the actual write.
_Avoid_: direct `:w`, Neovim-owned save

**Initial Divergence Policy**:
The first prototype may recover from detected JetBrains and Neovim buffer divergence by fully resyncing Neovim from JetBrains. This is an initial behavior for validation, not a locked product decision.
_Avoid_: final merge policy, settled resync strategy

**Projected Neovim UI**:
Lightweight Neovim state such as mode, command-line input, and messages is shown through JetBrains-native UI while the host editor remains intact. Arbitrary Neovim-rendered editor surfaces are out of scope for the first shippable product.
_Avoid_: full Neovim renderer, terminal editor surface

**Projected Command Line**:
The `:` surface is rendered with JetBrains-native UI, but submitted commands are normally executed by Neovim. Save-related commands are the explicit exception and are intercepted so JetBrains performs the actual save flow.
_Avoid_: JetBrains-interpreted ex mode, direct `:w`

**Coalesced Host Undo**:
When a single Neovim operation changes text, the plugin should apply the resulting edits back into JetBrains as one host undo unit whenever practical. The goal is user-visible undo behavior that matches modal operations rather than low-level buffer events.
_Avoid_: per-event undo, exact Neovim undo parity

**Correctness-First Undo Fallback**:
If the plugin cannot reliably determine a single Neovim operation boundary, it should preserve correct synchronized text state even if the result spans multiple JetBrains undo units. Undo fidelity is secondary to state correctness in those cases.
_Avoid_: fragile undo inference, sync sacrificed for undo purity

**Deferred Action Bridge**:
An explicit bridge for invoking JetBrains actions from Neovim mappings is intentionally out of scope for the first shippable product. It belongs to the immediate release after the minimal working editor experience.
_Avoid_: shortcut simulation as core integration, v1 action mapping

**Deferred Blockwise Visual Mode**:
Blockwise visual mode and any selection semantics that JetBrains cannot natively represent are out of scope for the first shippable product. They belong to the immediate release after the minimal working editor experience.
_Avoid_: v1 block selection parity, exotic host selection emulation

**In-Scope Neovim Registers And Macros**:
Registers and macros are part of the first shippable product because Neovim remains the modal engine for supported editing interactions. Their behavior is expected within the supported editor surface, not across deferred host integrations.
_Avoid_: motion-only prototype, host-owned macro semantics

**Supported-Surface Macro Replay**:
Macro replay in the first shippable product is only guaranteed for supported editor interactions. Steps that depend on deferred features should fail or no-op predictably rather than relying on partial emulation.
_Avoid_: implicit feature expansion through macros, best-effort hidden emulation

**Mode-Dependent Caret Policy**:
Host-native insert mode may use JetBrains multi-caret behavior. Outside insert mode, modal control collapses to one caret: preferably the original caret, or otherwise the topmost caret if that original position can no longer be preserved.
_Avoid_: multi-caret modal editing, parallel host cursor mapping

**Caret Collapse On Mode Exit**:
If JetBrains has multiple carets during host-native insert mode, they collapse to one immediately when leaving insert mode, before the next modal command is processed.
_Avoid_: delayed collapse after mode switch, ambiguous normal-mode caret state

**Fail-Closed Modal Entry**:
If the plugin cannot establish a valid single-caret modal state when leaving insert mode, it should refuse the mode transition and keep the editor in host-native insert mode.
_Avoid_: broken normal mode, best-effort modal entry with invalid state

**Visible Modal Entry Refusal**:
When the plugin refuses modal entry, it should surface that outcome explicitly through JetBrains UI rather than silently leaving the user in insert mode.
_Avoid_: silent mode failure, invisible escape rejection

**Window-Scoped Neovim Process**:
The first shippable product uses one shared Neovim process per JetBrains IDE window, with plugin-managed buffers inside that process. This preserves one modal environment across the window instead of creating a separate Neovim instance per editor session.
_Avoid_: per-editor Neovim process, per-tab modal engine

**User-Confirmed Process Recovery**:
If the shared Neovim process dies, the plugin should ask the user before recreating the process and rebuilding state from JetBrains.
_Avoid_: silent process restart, mandatory IDE window restart

**Plain-Editor Fallback After Recovery Refusal**:
If the user declines shared-process recovery, that IDE window falls back to plain JetBrains editing with Idea Neovim inactive until the user explicitly re-enables it.
_Avoid_: half-active plugin state, broken modal shell after crash

**Lazy Window Process Startup**:
The shared Neovim process starts lazily when the first eligible editor in an IDE window needs modal editing, not eagerly when the window opens.
_Avoid_: eager process boot on window open, always-on background Neovim

**Eligible Editor Surface**:
The first shippable product activates only for ordinary file-backed text editors. Special JetBrains editor surfaces such as commit dialogs, consoles, diff viewers, and other custom editors are deferred.
_Avoid_: every editor-like widget, non-file modal activation

**Quiet Non-Activation**:
When focus moves to an ineligible editor surface, Idea Neovim stays inactive without prompting by default. The limitation is surfaced only when the user explicitly hits a modal boundary there.
_Avoid_: noisy unsupported-editor prompts, unexplained active-looking modal state

**Neovim-Owned Marks And Motions**:
Marks and cursor motions are part of the first shippable product as Neovim-owned modal semantics. Visual presentation details such as exact host scrolling or viewport alignment may approximate Neovim when JetBrains rendering constraints require it.
_Avoid_: host-owned motion semantics, exact viewport parity as a release gate

**Best-Effort Viewport Commands**:
When a Neovim command depends on viewport presentation, the semantic cursor result is required but scrolling and viewport placement may degrade to best-effort JetBrains behavior in the first shippable product.
_Avoid_: renderer-grade viewport reproduction, viewport exactness over modal correctness

**Neovim-Owned Search Semantics**:
Search commands such as `/`, `?`, `n`, and `N` remain Neovim-owned modal semantics in the first shippable product. JetBrains serves as the display surface for the resulting cursor movement and related lightweight UI.
_Avoid_: host find dialog as core modal search, JetBrains-owned search navigation

**Deferred Search Highlight Projection**:
Visible projection of Neovim search match highlighting is deferred to the release after the first shippable product. Search navigation semantics come first.
_Avoid_: v1 dynamic search highlight parity, search visuals as release gate

**Projected Neovim Messages**:
Neovim messages such as command errors, status text, and search feedback are projected into JetBrains UI in the first shippable product. They are part of the lightweight host-side Neovim surface.
_Avoid_: hidden modal feedback, log-only command errors

**Lightweight Message Projection**:
The first shippable product needs only the current or recent Neovim message stream in JetBrains UI, not a full browsable message history.
_Avoid_: host-side message browser, full `:messages` parity as a release gate

**Normal-Mode Activation**:
When Idea Neovim activates for an eligible editor, the default starting mode is normal mode.
_Avoid_: insert-mode-by-default activation, host-first mode entry

**Preserved Editor Modal State**:
When the user returns to an eligible editor in the same IDE window, Idea Neovim should restore that editor's last modal state where practical instead of always resetting to normal mode.
_Avoid_: stateless refocus reset, always-normal refocus

**Fail-Closed Insert Restore**:
If an editor's preserved insert-mode state cannot be safely restored on refocus, the plugin should fall back to normal mode and surface that outcome explicitly.
_Avoid_: broken insert-mode restoration, silent invalid state restore

**Canceled Command-Line Refocus**:
If the user leaves an editor while the projected Neovim command line is open, the first shippable product cancels that command-line interaction and returns the editor to a stable normal-mode state instead of preserving partial command entry across refocus.
_Avoid_: preserved partial ex entry across focus change, fragile command-line restore

**Window-Shared Registers And Macros**:
Because the first shippable product uses one shared Neovim process per IDE window, registers and macros are shared across eligible files within that window.
_Avoid_: per-file register isolation, per-editor macro memory

**Neovim-Style Mark Scope**:
Marks follow Neovim's usual scope model in the first shippable product: buffer-local marks stay tied to their file or buffer, while global marks may refer across eligible files within the same IDE window.
_Avoid_: plugin-specific mark rules, per-editor-only mark scope

**Cross-File Global Mark Jump**:
Jumping to a global mark may switch the active JetBrains editor to another eligible file in the same IDE window and place the caret at the target position.
_Avoid_: inert cross-file marks, picker-mediated global mark jump

**Fail-Visible Global Mark Recovery**:
If a global mark points to a file that can still be opened but not to an exactly restorable position, the jump may fall back to the nearest restorable location with visible feedback. If the file itself cannot be opened in an eligible editor, the jump fails visibly.
_Avoid_: silent mark drift, fake-success cross-file jump

**JetBrains-Led External Reload**:
When JetBrains detects an external file change or reload for an eligible editor, the reloaded JetBrains document state remains authoritative and the synchronized Neovim buffer is rebuilt from it.
_Avoid_: independent Neovim reload authority, dual reload reconciliation paths

**Fail-Closed Reload Interruption**:
If an external reload arrives during a modal interaction that cannot safely survive buffer replacement, the first shippable product cancels that interaction, rebuilds from JetBrains, and surfaces the interruption explicitly.
_Avoid_: preserved invalid modal interaction across reload, silent reload disruption

**Host-Owned Unsaved-Document Policy**:
Cross-file Neovim actions rely on JetBrains' existing unsaved-document handling instead of adding a separate Idea Neovim confirmation or save policy.
_Avoid_: plugin-specific save guardrails, duplicated unsaved-file prompts

**Plugin-Managed Neovim Configuration**:
The first shippable product starts Neovim with a constrained Idea Neovim-managed configuration surface instead of loading the user's full normal Neovim setup by default.
_Avoid_: full user config by default, uncontrolled Neovim plugin environment

**Deferred User Configuration Surface**:
User-provided Idea Neovim configuration, including remaps and option overrides, is deferred to the release after the first shippable product.
_Avoid_: v1 user init customization, early config compatibility surface

**Stock-Neovim Default Bias**:
Plugin-managed defaults in the first shippable product should behave like stock Neovim unless that would break the host-editor contract established by Idea Neovim.
_Avoid_: JetBrains-first modal defaults, silent host-biased semantic drift

**Unnamedplus Clipboard Default**:
The plugin-managed Neovim defaults should set `clipboard=unnamedplus` in the first shippable product so clipboard-oriented operations mostly follow normal Neovim clipboard behavior while integrating with the host or system clipboard.
_Avoid_: custom clipboard bridge rules as the primary model, host-disconnected copy and paste

**Supported-Surface Dot Repeat**:
The `.` command is required for supported Neovim-owned editing operations in the first shippable product. Exact repeat parity is not required for host-native insert-mode behavior that stays outside fully Neovim-owned semantics.
_Avoid_: dot-repeat omission, insert-mode parity as a release gate

**Truthful Dot-Repeat Boundary**:
If host-native insert-mode behavior cannot participate in truthful `.` repeat semantics, the first shippable product should exclude that behavior from repeat rather than pretending it is repeatable.
_Avoid_: fake repeat parity, silently over-recorded insert behavior

**Visible Dot-Repeat Refusal**:
When `.` depends on unsupported or unrecorded host-native insert behavior, the first shippable product should fail visibly rather than silently doing nothing or partially replaying.
_Avoid_: silent repeat failure, ambiguous partial dot replay

**Visible Ex-Boundary Refusal**:
Ex commands that would open or manipulate non-eligible surfaces, spawn terminal workflows, or depend on general Neovim UI or plugin features are unsupported in the first shippable product and should fail with visible feedback rather than partial emulation.
_Avoid_: backdoor scope expansion through ex mode, silent unsupported ex behavior

**Eligible-File Buffer Navigation**:
Basic file-to-file buffer navigation that stays within eligible file-backed editors is in scope for the first shippable product as real Neovim-driven navigation.
_Avoid_: editor-local-only modal navigation, artificial refusal of eligible file switching

**On-Demand Eligible File Opening**:
When Neovim-driven navigation targets another eligible file, Idea Neovim may ask JetBrains to open that file on demand in the first shippable product.
_Avoid_: already-open-tabs-only modal navigation, tab-local shared-process behavior

**Fail-Visible Non-Eligible Navigation**:
If Neovim-driven navigation resolves to a destination that JetBrains opens in a non-eligible surface, the first shippable product should refuse the navigation visibly and keep the current modal context intact.
_Avoid_: partial navigation into unsupported editor surfaces, silent modal-context loss

**In-Scope Ordinary Visual Mode**:
Characterwise and linewise visual mode are explicitly in scope for the first shippable product. Only blockwise visual mode is deferred.
_Avoid_: visual-mode omission from v1, blockwise parity as the baseline visual requirement

**Canceled Visual Refocus**:
If the user leaves an editor while in characterwise or linewise visual mode, the first shippable product cancels visual mode and returns to a stable normal-mode state instead of preserving that transient selection across refocus.
_Avoid_: preserved visual selection across blur, fragile visual-state restoration

**Deferred Mouse-Driven Visual Entry**:
Mouse-created or mouse-changed selections do not enter visual mode in the first shippable product. Visual-mode entry remains keyboard-driven even though select mode may still be entered from mouse-created selection.
_Avoid_: v1 mouse-entered visual mode, implicit mouse-to-visual synchronization

**Mouse-Entered Select Mode**:
In the first shippable product, mouse-created selection may enter select mode even though mouse-driven visual-mode entry is deferred.
_Avoid_: mouse selection ignored by select mode, visual-mode and select-mode mouse behavior treated as identical

**Host-Native Mouse Select Replacement**:
When mouse-created selection enters select mode in the first shippable product, typed replacement still follows the same host-native text-entry behavior as other select-mode flows.
_Avoid_: separate mouse-select typing model, fully Neovim-owned mouse replacement typing

**Collapsed Exit From Select Mode**:
When the user leaves select mode in the first shippable product, Idea Neovim immediately collapses back to a single-caret normal-mode state before the next modal command is processed.
_Avoid_: lingering multi-caret modal state after select mode, delayed collapse after select-mode exit

**Multi-Caret Select Mode**:
While select mode is active in the first shippable product, JetBrains multi-caret behavior is allowed as part of the host-native text-entry model. Modal control still collapses back to one caret when select mode ends.
_Avoid_: single-caret-only select mode, multi-caret modal control after select-mode exit

**Insert-Only Host Editing Affordances**:
Host-side autocomplete, snippets, autopairs, and similar JetBrains editing affordances remain active only in host-native insert mode in the first shippable product.
_Avoid_: host completion semantics leaking into normal mode, host-first modal editing

**Window-Wide Eligible Activation**:
In the first shippable product, Idea Neovim activates as a window-wide mode for all eligible editors in the IDE window rather than being toggled per editor or tab.
_Avoid_: per-tab modal toggles, mixed activation state inside one shared-process window

**Window-Wide Temporary Disable**:
The first shippable product should let users temporarily disable Idea Neovim for the whole IDE window and fall back to plain JetBrains editing without unloading the plugin.
_Avoid_: per-tab opt-out, restart-only escape hatch

**Non-Destructive Temporary Disable**:
When Idea Neovim is temporarily disabled for an IDE window, the shared Neovim process stays alive so that re-enabling can preserve window-scoped modal state such as registers, marks, and macros.
_Avoid_: temporary disable as implicit modal reset, process teardown on opt-out

**Normalizing Re-Enable**:
When Idea Neovim is re-enabled for an IDE window, eligible editors do not restore their prior editor-local modal state. Re-enable returns them to a stable normal-mode baseline while preserving window-scoped Neovim state such as registers, marks, and macros.
_Avoid_: editor-local mode restoration on re-enable, transient-state revival after opt-out

**Explicit Window Activation Controls**:
Temporary disable and re-enable are exposed as explicit Idea Neovim user actions for the IDE window rather than being inferred from failure paths or recovery prompts.
_Avoid_: implicit activation toggles, accidental control through error handling

**Fail-Visible Lazy Startup**:
If the shared Neovim process cannot start when an eligible editor first needs modal editing, Idea Neovim should block activation for that IDE window and surface the failure explicitly instead of silently falling back to plain editing.
_Avoid_: silent startup fallback, half-active modal window state

**Single Buffer Per Eligible File**:
The first shippable product supports one synchronized Neovim buffer per eligible JetBrains file. Multiple simultaneous host views of the same file are deferred complexity rather than part of the v1 model.
_Avoid_: multi-view same-file synchronization, parallel host views for one modal file state

**Primary-View Eligibility**:
If JetBrains opens additional views onto the same eligible file, Idea Neovim remains active only in one primary synchronized view. Extra same-file views are treated as non-eligible in the first shippable product.
_Avoid_: file-wide modal disable on extra view, multi-view modal synchronization

**Quiet Extra-View Non-Activation**:
When an extra same-file view is non-eligible, Idea Neovim stays quietly inactive there by default and explains the limitation only if the user explicitly hits a modal boundary in that view.
_Avoid_: noisy extra-view warnings, active-looking unsupported same-file views

**Eligible-Buffer Teardown On Last Close**:
When the last eligible primary view for a file closes, the synchronized Neovim buffer for that file is removed in the first shippable product instead of being kept resident for later reuse.
_Avoid_: orphaned file buffers in the shared process, Neovim-owned file lifecycle

**Window-State Persistence Across File Close**:
When a file's synchronized Neovim buffer is removed after its last eligible view closes, window-scoped Neovim state such as registers, macros, and global marks remains intact while file-local transient state for that buffer is discarded.
_Avoid_: full-session reset on file close, lingering closed-file local state

**Fresh Reopen Synchronization**:
When a previously closed eligible file is reopened in the same IDE window, the first shippable product treats it as a fresh synchronized buffer rebuilt from the current authoritative JetBrains document state rather than restoring old file-local transient Neovim state.
_Avoid_: stale buffer-local state resurrection, reopened-file modal session restore

**Project-Scoped File Targeting**:
In the first shippable product, Neovim-driven navigation and ex commands that target files are limited to the current JetBrains project or IDE window context rather than arbitrary local filesystem paths.
_Avoid_: arbitrary local file opening through modal commands, filesystem-wide navigation scope

**Ephemeral Window Session**:
When the IDE window closes, the shared Neovim process is torn down and the first shippable product does not attempt to persist Idea Neovim session state across IDE restarts.
_Avoid_: cross-restart modal session restore, persistent window-scoped Neovim state

**Host-Owned Editor Overlays**:
JetBrains-native diagnostics, inlays, breakpoints, gutters, and other editor overlays remain fully host-owned and visible in the first shippable product. Idea Neovim does not reinterpret or suppress them as part of modal state.
_Avoid_: modal overlay suppression, Neovim-owned IDE chrome

**Mode-Dependent Caret Styling**:
The first shippable product may project modal state into host-side caret appearance, such as different caret styles for normal and insert modes, without taking over full editor rendering.
_Avoid_: JetBrains-default-only caret regardless of mode, renderer-style visual takeover

**Modal Undo And Redo Commands**:
The first shippable product treats `u` and `<C-r>` as required Neovim-owned modal commands even though their effect is implemented against JetBrains' undo model rather than a fully standalone Neovim undo tree.
_Avoid_: missing modal undo commands, standalone Neovim undo parity as a release gate

**Truthful Host Undo Traversal**:
When JetBrains undo history boundaries make exact Neovim-style undo or redo traversal impossible, Idea Neovim should follow the host-applied result and surface any mismatch visibly rather than simulating a separate undo tree.
_Avoid_: fake parallel undo model, hidden undo-semantic drift

**In-Scope Text Objects And Operators**:
Neovim text objects and operators are explicitly in scope for the first shippable product wherever they act on the ordinary eligible text surface of the current file. Host-specific editor structures outside that surface are not part of the v1 contract.
_Avoid_: motion-only modal core, host-structure parity as a prerequisite for operators

**Host-Owned Fold Presentation**:
Code folds remain JetBrains-owned presentation in the first shippable product. Neovim motions and operators act on the underlying eligible text surface, while fold open and close behavior is handled only on a best-effort host basis.
_Avoid_: fold state as modal source of truth, renderer-grade fold parity

**Deferred Injected Editor Support**:
Injected editors and embedded language fragments are out of scope for the first shippable product unless JetBrains exposes them as ordinary eligible text editor surfaces.
_Avoid_: v1 embedded-editor modal parity, special-case injected editing contexts

**Focused-Editor Modal Effects**:
Neovim-driven navigation and editing side effects are limited to the currently focused eligible editor in the first shippable product unless an explicit cross-file command deliberately switches the active file.
_Avoid_: background modal mutation across open editors, shared-process live editing in unfocused views

**Extended In-Scope Modes**:
The first shippable product includes Neovim modes beyond normal, insert, visual, operator-pending, and command-line. Replace mode and select mode are in scope rather than deferred.
_Avoid_: five-mode-only modal boundary, deferred replace mode, deferred select mode

**Host-Native Replace Mode**:
In the first shippable product, replace mode follows the same ownership split as insert mode: JetBrains owns actual text entry while Idea Neovim preserves the modal semantics around entering, leaving, and recognizing replace mode.
_Avoid_: fully Neovim-owned replace typing, separate replace-mode ownership model

**Host-Native Select Mode**:
In the first shippable product, select mode follows the same ownership split as other host-native text-entry modes: JetBrains owns the actual selection and typed replacement behavior while Idea Neovim preserves the modal semantics of being in select mode.
_Avoid_: fully Neovim-owned select typing, separate select-mode ownership model
