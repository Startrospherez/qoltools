# MindMap V4.03 Pencil Modes Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Complete V4.03 with two strict Pencil modes, a persistent bottom-left mode button, and Scribble-safe connector creation without changing mouse, finger, or project-file behavior.

**Architecture:** Extend the existing transient Pointer Interaction Controller in `decoded/mindmap.html` with a device-local `pencilMode` state and a capture-phase Pencil gate. Decide each Pen gesture once at pointer-down and retain that decision until up/cancel; separately harden every connector `+` entry point against native Scribble. Keep the implementation in the existing single-file source, generate `tools/mindmap.html`, and extend the existing 1,000-Node browser harness.

**Tech Stack:** HTML/CSS, browser Pointer Events, DOM `contenteditable`, `localStorage`, vanilla JavaScript, Node.js build script, browser harness.

## Global Constraints

- Source of truth is `decoded/mindmap.html`; never edit `tools/mindmap.html` directly.
- Editable Help content is `content/mindmap-info.html`.
- Preserve `mindmap-project formatVersion: 1`; Pencil mode is never project data.
- Pencil mode affects only Pointer Events with `pointerType === "pen"`; mouse and finger behavior stay unchanged.
- Default mode is `control`; valid local values are exactly `control` and `write`.
- `🧭` and `✏️` remain visible above Zoom even when the toolbar is hidden.
- Do not begin V4.04 multi-touch, Goodnotes-style Undo/Redo, pressure/tilt, or stylus-button work.
- The working tree already contains the uncommitted V4.03 implementation. Do not make task-by-task app commits; take reviewer checkpoints and make one V4.03 app commit only after automated checks and the user's physical `file://`/iPad verification pass.
- Do not modify external JSON, ZIP, HTML, or image files.

---

## File Map

- Modify `decoded/mindmap.html`: Pencil mode UI, local preference, Pointer gate, connector creation guard, and cleanup.
- Modify `tests/mindmap-browser-harness.html`: deterministic Pointer tests for mode state, gesture routing, controls, storage, and regression paths.
- Modify `content/mindmap-info.html`: explain `🧭`/`✏️`, finger independence, and third-party stylus limitation.
- Generate `tools/mindmap.html`: built artifact produced by `node build-tools.js`.
- Modify `HANDOFF.md`: only after automated and physical verification, recording the final V4.03 behavior and test results.

---

### Task 1: Add Failing Pencil Mode State and UI Tests

**Files:**
- Modify: `tests/mindmap-browser-harness.html:1220-1310`
- Test: `tests/mindmap-browser-harness.html`

**Interfaces:**
- Consumes: existing `pointer(win, target, type, x, y, options)` helper and `runV403PointerChecks(win, report)`.
- Produces test contract for: `window.__pencilModeController`, `window.setPencilMode(mode, options)`, `window.togglePencilMode()`, and `#pencil-mode-btn`.

- [ ] **Step 1: Preserve and restore the device preference inside the harness**

Capture the prior value before tests and restore it in `finally` so the harness does not alter the developer's browser preference:

```js
const PENCIL_MODE_STORAGE_KEY = 'mindmap_pencil_mode';
const previousPencilMode = win.localStorage.getItem(PENCIL_MODE_STORAGE_KEY);
try {
  // V4.03 Pencil assertions
} finally {
  if (previousPencilMode === null) win.localStorage.removeItem(PENCIL_MODE_STORAGE_KEY);
  else win.localStorage.setItem(PENCIL_MODE_STORAGE_KEY, previousPencilMode);
  win.setPencilMode('control', { persist:false, toast:false });
}
```

- [ ] **Step 2: Add controller, button, storage, and history assertions**

Add exact assertions to `runV403PointerChecks`:

```js
const modeStart = win.eval(`({
  mode:window.__pencilModeController&&window.__pencilModeController.mode,
  button:document.getElementById('pencil-mode-btn')?.textContent.trim(),
  step:curStep,
  state:JSON.stringify(currentMindmapState())
})`);
assertion(report, 'Pencil mode defaults to control with a 🧭 floating control',
  modeStart.mode === 'control' && modeStart.button === '🧭');

win.togglePencilMode();
const writing = win.eval(`({
  mode:window.__pencilModeController.mode,
  button:document.getElementById('pencil-mode-btn').textContent.trim(),
  stored:localStorage.getItem('mindmap_pencil_mode'),
  step:curStep,
  state:JSON.stringify(currentMindmapState())
})`);
assertion(report, 'mode toggle stores write without changing graph or History',
  writing.mode === 'write' && writing.button === '✏️' &&
  writing.stored === 'write' && writing.step === modeStart.step &&
  writing.state === modeStart.state);

win.localStorage.setItem('mindmap_pencil_mode', 'invalid');
win.eval(`window.__reloadPencilModePreferenceForTest()`);
assertion(report, 'invalid Pencil preference falls back to control',
  win.__pencilModeController.mode === 'control');
```

- [ ] **Step 3: Assert positioning and toolbar-hide independence**

```js
win.eval(`if(uiHidden) toggleUI(); toggleUI();`);
const hidden = win.eval(`(() => {
  const pen=document.getElementById('pencil-mode-btn');
  const zoom=document.getElementById('zoom-status');
  const pr=pen.getBoundingClientRect(), zr=zoom.getBoundingClientRect();
  return {display:getComputedStyle(pen).display, above:pr.bottom <= zr.top};
})()`);
assertion(report, 'Pencil mode control remains visible above Zoom when toolbar is hidden',
  hidden.display !== 'none' && hidden.above, JSON.stringify(hidden));
win.toggleUI();
```

- [ ] **Step 4: Run the harness and verify the new tests fail for missing interfaces**

Run the local server and browser harness:

```powershell
python -m http.server 58423 --bind 0.0.0.0
```

Open `http://127.0.0.1:58423/tests/mindmap-browser-harness.html`, load the fixture, and run the benchmark.

Expected: existing checks continue to run; new Pencil mode tests fail because `#pencil-mode-btn` and `window.setPencilMode` do not exist.

- [ ] **Step 5: Reviewer checkpoint**

Review only the new harness contract. Do not commit app files yet.

---

### Task 2: Implement the Persistent Pencil Mode Controller and Floating Button

**Files:**
- Modify: `decoded/mindmap.html:74-75, 227-228, 297-402, 485-557, 934-945`
- Test: `tests/mindmap-browser-harness.html`

**Interfaces:**
- Consumes: `pointerInteraction`, existing modal/toolbar selectors, `window.showToast`, and `window.toggleUI`.
- Produces:
  - `window.__pencilModeController: { mode:'control'|'write', gestures:Map<number, PencilGesture> }`
  - `window.setPencilMode(mode, {persist?:boolean, toast?:boolean} = {}): string`
  - `window.togglePencilMode(): string`
  - `window.__reloadPencilModePreferenceForTest(): string`
  - `PencilGesture = { decision:'control'|'write'|'blocked'|'toolbar', target:EventTarget }`

- [ ] **Step 1: Add the bottom-left button and fixed positioning**

Place it immediately before `#zoom-status`, outside `.sys-ui` so toolbar hiding cannot remove it:

```html
<button id="pencil-mode-btn" type="button"
  onclick="window.togglePencilMode()"
  aria-label="โหมดควบคุมปากกา"
  title="🧭 โหมดควบคุมปากกา — แตะเพื่อเปลี่ยนเป็นโหมดเขียน">🧭</button>
<button id="zoom-status" ...>100%</button>
```

Add theme-compatible CSS with a distinct hit target and no overlap:

```css
#pencil-mode-btn {
  position:fixed; left:20px; bottom:52px; z-index:1001;
  width:36px; height:36px; padding:0; border:1px solid var(--bc);
  border-radius:50%; background:var(--tb); color:var(--fg);
  font-size:19px; line-height:34px; cursor:pointer;
}
```

- [ ] **Step 2: Add safe preference loading and rendering**

Add one controller near `pointerInteraction`:

```js
const PENCIL_MODE_STORAGE_KEY = 'mindmap_pencil_mode';
const pencilModeController = { mode:'control', gestures:new Map() };
window.__pencilModeController = pencilModeController;

function readPencilModePreference() {
  try {
    let value = localStorage.getItem(PENCIL_MODE_STORAGE_KEY);
    return value === 'write' ? 'write' : 'control';
  } catch (_) { return 'control'; }
}
function renderPencilMode() {
  let button = document.getElementById('pencil-mode-btn');
  if (!button) return;
  let writing = pencilModeController.mode === 'write';
  button.textContent = writing ? '✏️' : '🧭';
  button.setAttribute('aria-label', writing ? 'โหมดเขียนด้วยปากกา' : 'โหมดควบคุมปากกา');
  button.title = writing
    ? '✏️ โหมดเขียนด้วยปากกา — แตะเพื่อเปลี่ยนเป็นโหมดควบคุม'
    : '🧭 โหมดควบคุมปากกา — แตะเพื่อเปลี่ยนเป็นโหมดเขียน';
}
```

- [ ] **Step 3: Implement mode changes without graph/history mutation**

```js
window.setPencilMode = function(mode, options = {}) {
  let next = mode === 'write' ? 'write' : 'control';
  cancelPencilGestures();
  pencilModeController.mode = next;
  if (next === 'control' && isPointerEditable(document.activeElement))
    document.activeElement.blur();
  if (options.persist !== false) {
    try { localStorage.setItem(PENCIL_MODE_STORAGE_KEY, next); } catch (_) {}
  }
  renderPencilMode();
  if (options.toast !== false)
    showToast(next === 'write' ? '✏️ โหมดเขียนด้วยปากกา' : '🧭 โหมดควบคุมปากกา');
  return next;
};
window.togglePencilMode = () => window.setPencilMode(
  pencilModeController.mode === 'control' ? 'write' : 'control'
);
window.__reloadPencilModePreferenceForTest = () =>
  window.setPencilMode(readPencilModePreference(), {persist:false, toast:false});
```

Initialize the saved preference during `init()` after the fixed UI exists.

- [ ] **Step 4: Ensure toolbar hiding and export UI restoration never touch the Pencil button**

Audit `toggleUI()`, `doExportClick()`, `doExportDblClick()`, and `restoreUI()`; do not add `#pencil-mode-btn` to any hide/show list. Add it to Pointer UI exclusion selectors only where Canvas handlers must ignore the fixed button.

- [ ] **Step 5: Run the focused mode tests**

Run the browser harness.

Expected: Task 1 state, persistence, History, and positioning tests pass; gesture-routing tests remain unchanged.

- [ ] **Step 6: Reviewer checkpoint**

Inspect the UI at Sepia, Dark, and Sepia-with-Dark-Canvas themes and at 100%/20% Zoom. Do not commit app files yet.

---

### Task 3: Add Failing Strict Gesture-Routing Tests

**Files:**
- Modify: `tests/mindmap-browser-harness.html:1220-1310`
- Test: `tests/mindmap-browser-harness.html`

**Interfaces:**
- Consumes: `window.setPencilMode`, `pointer(...)`, Node `.nt/.nd`, Node `.p-*`, and current History counters.
- Produces test contract for capture helpers `classifyPencilGesture(event)` and connector guard cleanup observable through `window.__pencilModeController.gestures.size`.

- [ ] **Step 1: Test Control mode on Node and non-Node editable fields**

Dispatch Pen pointer-down/up on an unfocused Node title and assert selection without focus. Dispatch on a temporary `textarea` and assert it does not focus:

```js
win.setPencilMode('control', {persist:false, toast:false});
penField.blur();
pointer(win, penField, 'pointerdown', fieldX, fieldY,
  {pointerId:71,pointerType:'pen',isPrimary:true});
pointer(win, win, 'pointerup', fieldX, fieldY,
  {pointerId:71,pointerType:'pen',isPrimary:true});
assertion(report, 'Control mode selects Node text without focusing it',
  win.eval(`isSelected('node','n0') && document.activeElement !== document.querySelector('#n0 .nt')`));
```

- [ ] **Step 2: Test Writing mode decision lifetime**

Use a temporary editable and a Canvas target:

```js
win.setPencilMode('write', {persist:false, toast:false});
pointer(win, editable, 'pointerdown', ex, ey,
  {pointerId:72,pointerType:'pen',isPrimary:true});
pointer(win, win, 'pointermove', ex+120, ey+80,
  {pointerId:72,pointerType:'pen',isPrimary:true});
assertion(report, 'Writing gesture remains allowed after leaving its field',
  win.__pencilModeController.gestures.get(72)?.decision === 'write');
pointer(win, win, 'pointerup', ex+120, ey+80,
  {pointerId:72,pointerType:'pen',isPrimary:true});

const before = win.eval(`({x:parseFloat(n0.style.left),y:parseFloat(n0.style.top),step:curStep})`);
pointer(win, node, 'pointerdown', nx, ny,
  {pointerId:73,pointerType:'pen',isPrimary:true});
pointer(win, win, 'pointermove', nx+60, ny+40,
  {pointerId:73,pointerType:'pen',isPrimary:true});
pointer(win, win, 'pointerup', nx+60, ny+40,
  {pointerId:73,pointerType:'pen',isPrimary:true});
assertion(report, 'Writing mode blocks Pencil Canvas manipulation',
  JSON.stringify(before) === JSON.stringify(win.eval(`({x:parseFloat(n0.style.left),y:parseFloat(n0.style.top),step:curStep})`)));
```

- [ ] **Step 3: Test finger and mouse independence in both modes**

Repeat one Node drag using `pointerType:'touch'` in Writing mode and one using `pointerType:'mouse'` in Control mode. Assert both move and each produces one History activity.

- [ ] **Step 4: Test up, down, left, and right connector controls with a focused field**

For each selector `.p-t`, `.p-b`, `.p-l`, `.p-r`:

1. Focus the source `.nt` and store its `innerHTML`.
2. Set Control mode.
3. Pen-drag from the control to an empty point.
4. Assert one regular Node and one connector are added.
5. Assert source `innerHTML` is unchanged.
6. Undo to restore the fixture before the next direction.

Also dispatch Pen on a `+` in Writing mode and assert Node/connector counts do not change.

- [ ] **Step 5: Test cancellation and mode switching cleanup**

Start one blocked Writing gesture and one Control connector gesture, then cover `pointercancel`, `window.blur`, and mode switching. Assert:

```js
assertion(report, 'Pencil cancellation leaves no transient gesture or connector',
  win.__pencilModeController.gestures.size === 0 &&
  !win.document.querySelector('line[data-pencil-preview="true"]'));
```

- [ ] **Step 6: Run tests and verify strict-routing assertions fail before implementation**

Expected: controller UI tests pass; strict Control/Writing and connector protection tests fail.

- [ ] **Step 7: Reviewer checkpoint**

Confirm the failures identify the missing behavior rather than fixture or timing problems. Do not commit app files yet.

---

### Task 4: Implement Strict Pencil Routing and Scribble-Safe Connector Creation

**Files:**
- Modify: `decoded/mindmap.html:485-557, 1851, 2020-2075, 2153-2205`
- Test: `tests/mindmap-browser-harness.html`

**Interfaces:**
- Consumes: controller from Task 2 and tests from Task 3.
- Produces:
  - `classifyPencilGesture(event): 'toolbar'|'write'|'control'|'blocked'`
  - `cancelPencilGestures(): void`
  - `beginConnectorCreationGuard(event): ConnectorGuard|null`
  - `finishConnectorCreationGuard(pointerId): void`

- [ ] **Step 1: Classify Pencil once at pointer-down**

Use exact rules:

```js
function isPencilToolbarTarget(target) {
  return !!(target && target.closest && target.closest(
    '#pencil-mode-btn, #mm-ui, #float-ui-btn, #about-btn'
  ));
}
function classifyPencilGesture(event) {
  if (event.pointerType !== 'pen') return 'control';
  if (isPencilToolbarTarget(event.target)) return 'toolbar';
  if (pencilModeController.mode === 'write')
    return isPointerEditable(event.target) ? 'write' : 'blocked';
  return 'control';
}
```

Store `{decision,target}` in `pencilModeController.gestures` before generic Pointer handlers run.

- [ ] **Step 2: Enforce Writing mode at capture phase**

Classify Pen before the existing early `isPointerUI(event.target)` return. This ordering is required so Control mode also blocks Pen focus in Find, Node Note, Area Note, prompts, and other modal text fields, while Writing mode permits those same fields. For `blocked`, call `preventDefault()` and `stopImmediatePropagation()` on down/move/up/cancel. For `write`, allow native events for the full gesture even when subsequent move/up targets lie outside the field. For `toolbar`, allow existing UI handlers.

- [ ] **Step 3: Replace the focus-aware Pen-first behavior with strict Control routing**

Remove the prior “first tap focuses, second tap Scribbles” behavior. In Control mode:

- Node `.nt/.nd` temporarily lose editability for the gesture and enter `beginObjectDrag`.
- Restore `contentEditable` after up/cancel without focusing.
- Non-Node editable fields suppress Pen focus/input but remain usable by finger/mouse.

Keep the 10 CSS-pixel Pen/Touch movement threshold for Node drag.

- [ ] **Step 4: Add a connector creation guard at every `startLineDrag` entry**

Before creating the preview line:

```js
function beginConnectorCreationGuard(event) {
  if (event.pointerType === 'pen' && pencilModeController.mode === 'write') {
    event.preventDefault();
    event.stopImmediatePropagation();
    return null;
  }
  event.preventDefault();
  event.stopPropagation();
  let active = document.activeElement;
  if (active && isPointerEditable(active)) active.blur();
  return {pointerId:event.pointerId, pointerType:event.pointerType || 'mouse'};
}
```

Apply it to Node `.p-r/.p-l/.p-t/.p-b`, junction branch `+`, and connector-middle branch creation. Preserve the existing target-Node/target-Line/empty-Canvas outcomes.

- [ ] **Step 5: Bind connector move/up/cancel to the initiating pointer**

Mark the temporary preview with `tl.dataset.pencilPreview = 'true'` so cleanup is observable and deterministic. Ignore unrelated pointer IDs. Share one idempotent cleanup function that removes preview lines, restores connector hit widths, restores `userSelect`, and clears controller gesture state. Handle `pointercancel` and `window.blur` without creating a Node.

- [ ] **Step 6: Preserve finger and mouse behavior**

Verify `preventDefault()` is applied only at established Canvas controls and does not prevent toolbar scrolling, finger text focus, one-finger Node drag, or mouse connector creation.

- [ ] **Step 7: Run focused tests until all Task 3 assertions pass**

Expected: Control/Write routing, all four `+` directions, focused-field protection, finger/mouse independence, and cancellation tests pass.

- [ ] **Step 8: Reviewer checkpoint**

Inspect the diff for Pointer capture ordering, listener cleanup, and duplicate `doSaveState()` calls. Do not commit app files yet.

---

### Task 5: Help, Build, Full Regression, and Physical Gate

**Files:**
- Modify: `content/mindmap-info.html`
- Generate: `tools/mindmap.html`
- Modify after verification: `HANDOFF.md`
- Test: `tests/mindmap-browser-harness.html`

**Interfaces:**
- Consumes: complete Pencil mode behavior from Tasks 2 and 4.
- Produces: generated V4.03 page, final test record, and one reviewable V4.03 app commit after user approval.

- [ ] **Step 1: Update Help copy**

Under the iPad/Pencil guidance, document:

```text
🧭 ควบคุม — ปากกาใช้เลือก ลาก สร้าง และจัดโครงสร้าง แต่เขียนไม่ได้
✏️ เขียน — ปากกาเขียนได้เฉพาะเมื่อจิ้มตรงช่องข้อความ และควบคุม Canvas ไม่ได้
นิ้วและเมาส์ยังทำงานตามปกติในทั้งสองโหมด
ปากกาบางรุ่นที่ Safari รายงานเป็นนิ้วจะใช้พฤติกรรมแบบ Touch
```

- [ ] **Step 2: Build the generated page**

Run:

```powershell
node build-tools.js
```

Expected: `tools/mindmap.html` is regenerated from source and Help content; no Firebase/API residue is reported.

- [ ] **Step 3: Run inline JavaScript syntax checks**

Run the established `vm.Script` check against:

- `decoded/mindmap.html`
- `tools/mindmap.html`
- `tests/mindmap-browser-harness.html`

Expected: every inline script parses.

- [ ] **Step 4: Run whitespace and generated-source checks**

Run:

```powershell
git diff --check
git status --short
```

Expected: no whitespace errors; only intended V4.03 files and documentation are modified.

- [ ] **Step 5: Run the complete browser harness**

Use the 1,000-Node fixture and 975 connectors.

Expected: all correctness checks pass, including active-state buttons, text arrows, mouse/touch/pen paths, two Pencil modes, connector guards, persistence, cancellation, History stability, and existing performance checks.

- [ ] **Step 6: Ask the user to test the local `file://` page on PC and the HTTP page on iPad**

Physical checklist:

1. `🧭`: Pen cannot Scribble anywhere.
2. `🧭`: Pen drags `+` from all four Node sides with no text mutation.
3. Repeat while title or Description is focused.
4. `✏️`: Pen writes in Node, Floating Text, Find, Node Note, and Area Note.
5. `✏️`: Pen cannot move or create Canvas objects.
6. `✏️`: Finger still moves Nodes and creates from `+`.
7. Hide the toolbar; mode button stays above Zoom.
8. Reload; last mode is restored.

Expected: user explicitly reports the physical gate passed or identifies a reproducible correction.

- [ ] **Step 7: Update durable history only after verification**

Update `HANDOFF.md` from “physical refinements pending” to include Pencil modes, connector guard, harness result, and the user's PC/iPad verification date.

- [ ] **Step 8: Rebuild and rerun final checks after the HANDOFF update**

Run `node build-tools.js`, inline syntax checks, and `git diff --check` one final time.

- [ ] **Step 9: Commit the completed V4.03 implementation**

Stage only:

```powershell
git add -- HANDOFF.md content/mindmap-info.html decoded/mindmap.html tests/mindmap-browser-harness.html tools/mindmap.html
git commit -m "Implement MindMap V4.03 pointer and Pencil modes"
git show --name-only --oneline HEAD
```

Expected: the commit contains only the five intended V4.03 files. Push only when the user explicitly approves publishing or when continuing the already-approved MindMap release workflow.
