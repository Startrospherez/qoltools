# MindMap V4.04 Freeform-Style iPad Gestures Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the partial iPad Pointer layer with Freeform-style Touch navigation, strict Pencil control/writing modes, and an experimental Board-wide Scribble target surface without changing PC behavior or project format.

**Architecture:** Keep the single-file MindMap architecture, but introduce three explicit transient controllers inside `decoded/mindmap.html`: `TouchGestureController`, `PencilModeController`, and `ScribbleSurfaceController`. All Touch streams are classified once in the capture phase and routed to existing selection, drag, view, History, and text-update primitives; the generated `tools/mindmap.html` continues to come only from `node build-tools.js`.

**Tech Stack:** Plain HTML/CSS/JavaScript, Pointer Events, `requestAnimationFrame`, `contenteditable`, existing Selection Registry and History system, Node.js build script, localhost browser harness, Safari/iPad physical verification.

## Global Constraints

- Source of truth is `decoded/mindmap.html`; never edit `tools/mindmap.html` directly.
- Help source is `content/mindmap-info.html`; rebuild generated output with `node build-tools.js`.
- Preserve `mindmap-project` `formatVersion: 1` and compatibility with old projects that omit optional fields.
- Gesture state, Pencil mode, armed text target, inertia, diagnostics, and Scribble proxy content are transient and must not enter graph state, History snapshots, JSON, ZIP, HTML, PNG, or project IndexedDB records.
- Mouse and keyboard behavior on PC remains unchanged.
- Normal Touch marquee selects Node, image, and Floating Text but not Timeline Line.
- Strict `🧭`/`✏️` field locking applies only to the iPad/Pencil path or the browser-harness override.
- No Alignment Guide, Object Lock, permanent Group, freehand drawing, Pencil pressure/tilt, or stylus-button work in this plan.
- Keep the current 1,000-Node/975-connector fixture and do not track generated test maps or exports.
- Do not push V4.04 until the matching automated checks and physical iPad checkpoint pass.

## File Map

- Modify `decoded/mindmap.html`: transient controllers, gesture routing, strict editability, Scribble proxy, CSS, version wiring.
- Modify `tests/mindmap-browser-harness.html`: forced iPad path and V4.04 correctness tests.
- Modify `content/mindmap-info.html`: final Freeform-style Touch and Pencil instructions.
- Modify `HANDOFF.md`: V4.03 physical findings, V4.04 checkpoints, automated results, and user verification.
- Regenerate `tools/mindmap.html`: build output only.

---

### Task 1: Preserve the Current V4.03 Work as a Recoverable Baseline

**Files:**
- Modify: `HANDOFF.md`
- Verify: `decoded/mindmap.html`
- Verify: `content/mindmap-info.html`
- Verify: `tests/mindmap-browser-harness.html`
- Regenerate: `tools/mindmap.html`

**Interfaces:**
- Consumes: current dirty V4.03 implementation and physical iPad findings.
- Produces: one recoverable Git commit from which V4.04 work can safely branch; no release push.

- [ ] **Step 1: Record the failed physical V4.03 gate in HANDOFF**

Add a dated subsection that records these exact observations:

```markdown
### V4.03 physical Pencil gate — 2026-08-01

- The mode preference survives reload and the floating control is present.
- `🧭` still allows native Scribble when Pencil touches editable Node text.
- Dragging Node `+` can still join Scribble when an editor has been activated.
- The intended two-finger Board Pan/Pinch is not implemented; the second Touch
  is suppressed by the current Pointer foundation.
- V4.03 is retained as a recoverable development baseline. V4.04 supersedes
  its Pencil-focus policy with strict read-only Control mode and a central
  Freeform-style Touch controller.
```

- [ ] **Step 2: Build and parse all inline JavaScript**

Run:

```powershell
node build-tools.js
node -e "const fs=require('fs'),vm=require('vm');for(const file of ['decoded/mindmap.html','tools/mindmap.html','tests/mindmap-browser-harness.html']){const html=fs.readFileSync(file,'utf8');const re=new RegExp('<script(?:\\s[^>]*)?>([\\s\\S]*?)<\\/script>','gi');[...html.matchAll(re)].forEach((m,i)=>new vm.Script(m[1],{filename:file+':inline-'+(i+1)}));console.log('INLINE_JS_OK',file)}"
git diff --check
```

Expected: build succeeds, each file prints `INLINE_JS_OK`, and `git diff --check` exits 0.

- [ ] **Step 3: Run the current browser harness**

Run the server:

```powershell
node tests/mindmap-test-server.js --port=58423
```

Open `http://127.0.0.1:58423/tests/mindmap-browser-harness.html`, load the fixture, and run the benchmark.

Expected: `PASS`, version `4.03`, exactly 1,000 regular Nodes and 975 connectors, zero correctness failures, zero paint fallbacks, and zero throttled paints.

- [ ] **Step 4: Commit only the V4.03 baseline files**

Run:

```powershell
git add -- HANDOFF.md content/mindmap-info.html decoded/mindmap.html tests/mindmap-browser-harness.html tools/mindmap.html
git diff --cached --stat
git commit -m "Checkpoint MindMap V4.03 pointer foundation"
git show --name-only --format=oneline HEAD
```

Expected: the commit contains exactly those five project files and is not pushed.

---

### Task 2: Add the Touch State Machine, Blank-Board Pan, and Long-Press Marquee

**Files:**
- Modify: `tests/mindmap-browser-harness.html:279-310,1221-1450`
- Modify: `decoded/mindmap.html:485-610,2186-2310`
- Regenerate: `tools/mindmap.html`

**Interfaces:**
- Consumes: `pointer(win, target, type, x, y, options)`, Selection Registry, `beginObjectDrag(event, element, kind)`, `collectMarqueeSelection(rect, includeLines)`, `updateTransform()`.
- Produces: `window.__touchGestureController`, `transitionTouchGesture(next, patch)`, `touchGestureDown(event, hitTarget)`, `touchGestureMove(event)`, `touchGestureEnd(event, cancelled)`, `updateTouchMarquee(clientX, clientY)`, `cancelTouchGesture(reason)`.

- [ ] **Step 1: Add failing V4.04 single-Touch harness checks**

Add a runner after `runV403PointerFoundationChecks`:

```javascript
async function runV404FreeformTouchChecks(win, report) {
  progress('15/16 ทดสอบ V4.04A: Freeform Touch navigation');
  const controller = win.__touchGestureController;
  assertion(report, 'V4.04 exposes one Touch gesture controller',
    Boolean(controller && controller.pointers instanceof win.Map && controller.state === 'idle'));

  const board = win.document.getElementById('b');
  const viewBefore = win.eval('({cx,cy,zoom,step:curStep})');
  pointer(win, board, 'pointerdown', 720, 520, {pointerId:201,pointerType:'touch',isPrimary:true});
  pointer(win, win, 'pointermove', 770, 548, {pointerId:201,pointerType:'touch',isPrimary:true});
  pointer(win, win, 'pointerup', 770, 548, {pointerId:201,pointerType:'touch',isPrimary:true});
  const viewAfter = win.eval('({cx,cy,zoom,step:curStep})');
  assertion(report, 'one-finger blank drag pans without History',
    (viewAfter.cx !== viewBefore.cx || viewAfter.cy !== viewBefore.cy) && viewAfter.step === viewBefore.step);

  const node = win.document.getElementById('n20');
  win.eval('clearSel()');
  const original = exactPosition(node), r = node.getBoundingClientRect();
  pointer(win, node, 'pointerdown', r.left+8, r.top+8, {pointerId:202,pointerType:'touch',isPrimary:true});
  pointer(win, win, 'pointermove', r.left+38, r.top+28, {pointerId:202,pointerType:'touch',isPrimary:true});
  pointer(win, win, 'pointerup', r.left+38, r.top+28, {pointerId:202,pointerType:'touch',isPrimary:true});
  assertion(report, 'first drag attempt selects an unselected Object without moving it',
    node.classList.contains('sel') && samePosition(original, exactPosition(node)));

  const marqueeStep = win.eval('curStep');
  pointer(win, board, 'pointerdown', 460, 360, {pointerId:203,pointerType:'touch',isPrimary:true});
  await new Promise(resolve => setTimeout(resolve, 430));
  pointer(win, win, 'pointermove', 900, 680, {pointerId:203,pointerType:'touch',isPrimary:true});
  pointer(win, win, 'pointerup', 900, 680, {pointerId:203,pointerType:'touch',isPrimary:true});
  assertion(report, 'long-press blank drag performs marquee without selecting Timeline Lines',
    win.eval("selectedIds('node').length + selectedIds('image').length + selectedIds('text').length > 0 && selectedIds('line').length === 0 && curStep === " + marqueeStep));
}
```

Call it from `runBenchmark()` immediately after V4.03.

- [ ] **Step 2: Run the harness and verify the new checks fail**

Run the localhost harness.

Expected: FAIL at `V4.04 exposes one Touch gesture controller` because `window.__touchGestureController` does not exist.

- [ ] **Step 3: Add the controller state and transition boundary**

Add near `pointerInteraction`:

```javascript
const touchGestureController = {
  state:'idle', pointers:new Map(), primaryId:null, hit:null,
  longPressTimer:null, startView:null, lastSamples:[],
  pinch:null, inertiaFrame:null, touchSlop:10
};
window.__touchGestureController = touchGestureController;
function transitionTouchGesture(next, patch = {}) {
  touchGestureController.state = next;
  Object.assign(touchGestureController, patch);
  return next;
}
function clearTouchLongPress() {
  if(touchGestureController.longPressTimer !== null) clearTimeout(touchGestureController.longPressTimer);
  touchGestureController.longPressTimer = null;
}
```

- [ ] **Step 4: Route Touch once in capture phase**

Add explicit entry points and call them before legacy Pointer handlers:

```javascript
function touchSelectionHit(target) {
  const node = target.closest && target.closest('.n');
  if(node) return {kind:'node',id:node.id,element:node};
  const image = target.closest && target.closest('.img-float');
  if(image) return {kind:'image',id:image.dataset.placementId,element:image};
  const text = target.closest && target.closest('.annotation-text');
  if(text) return {kind:'text',id:text.dataset.annotationTextId,element:text};
  const area = areaEditMode && target.closest && target.closest('.annotation-area');
  return area ? {kind:'area',id:area.dataset.annotationAreaId,element:area} : null;
}
function touchGestureDown(event, hitTarget = event.target) {
  if(event.pointerType !== 'touch') return false;
  const point = {id:event.pointerId,x:event.clientX,y:event.clientY,startX:event.clientX,startY:event.clientY,target:hitTarget};
  touchGestureController.pointers.set(event.pointerId, point);
  if(touchGestureController.pointers.size > 1) return false;
  touchGestureController.primaryId = event.pointerId;
  const hit = touchSelectionHit(hitTarget);
  if(hit) {
    transitionTouchGesture('tap-candidate',{hit,selectedAtStart:isSelected(hit.kind,hit.id)});
  } else {
    transitionTouchGesture('marquee-pending',{hit:null,startView:{cx,cy},startCanvas:{x:(event.clientX-cx)/zoom,y:(event.clientY-cy)/zoom}});
    touchGestureController.longPressTimer = setTimeout(() => {
      if(touchGestureController.state === 'marquee-pending') transitionTouchGesture('marquee');
    }, 400);
  }
  event.preventDefault(); event.stopImmediatePropagation();
  return true;
}
function updateTouchMarquee(clientX, clientY) {
  const start = touchGestureController.startCanvas;
  const end = {x:(clientX-cx)/zoom,y:(clientY-cy)/zoom};
  const rect = {left:Math.min(start.x,end.x),top:Math.min(start.y,end.y),right:Math.max(start.x,end.x),bottom:Math.max(start.y,end.y)};
  const next = collectMarqueeSelection(rect,false);
  selectionRegistry.items = next;
  selectionRegistry.primary = next.size ? Array.from(next.keys()).pop() : null;
  syncSelectionVisuals();
  sb.style.left=rect.left+'px'; sb.style.top=rect.top+'px';
  sb.style.width=(rect.right-rect.left)+'px'; sb.style.height=(rect.bottom-rect.top)+'px'; sb.style.display='block';
}
function touchGestureMove(event) {
  const point = touchGestureController.pointers.get(event.pointerId); if(!point) return false;
  point.x = event.clientX; point.y = event.clientY;
  const dx = point.x-point.startX, dy = point.y-point.startY, moved = Math.hypot(dx,dy) > touchGestureController.touchSlop;
  if(touchGestureController.state === 'marquee-pending' && moved) { clearTouchLongPress(); transitionTouchGesture('board-pan'); }
  if(touchGestureController.state === 'board-pan') { cx=touchGestureController.startView.cx+dx; cy=touchGestureController.startView.cy+dy; updateTransform(); }
  if(touchGestureController.state === 'tap-candidate' && moved && touchGestureController.selectedAtStart) { beginObjectDrag(event,touchGestureController.hit.element,touchGestureController.hit.kind); transitionTouchGesture('object-drag'); }
  if(touchGestureController.state === 'object-drag') scheduleNodeDrag(event);
  if(touchGestureController.state === 'marquee' && moved) updateTouchMarquee(point.x,point.y);
  event.preventDefault(); event.stopImmediatePropagation();
  return true;
}
function touchGestureEnd(event, cancelled = false) {
  const point = touchGestureController.pointers.get(event.pointerId); if(!point) return false;
  if(!cancelled && touchGestureController.state === 'tap-candidate' && !touchGestureController.selectedAtStart) replaceSelection(touchGestureController.hit.kind,touchGestureController.hit.id);
  if(!cancelled && touchGestureController.state === 'marquee-pending') clearSel();
  if(touchGestureController.state === 'object-drag') finishCanvasPointerInteraction(event);
  clearTouchLongPress(); touchGestureController.pointers.delete(event.pointerId);
  transitionTouchGesture('idle',{primaryId:null,hit:null,startView:null});
  event.preventDefault(); event.stopImmediatePropagation();
  return true;
}
function cancelTouchGesture(reason) {
  clearTouchLongPress(); touchGestureController.pointers.clear();
  sb.style.display='none'; transitionTouchGesture('idle',{primaryId:null,hit:null,startView:null,cancelReason:reason});
}
```

For handled Touch events, call `preventDefault()` and `stopImmediatePropagation()` in capture. Blank movement beyond 10 px before 400 ms transitions to `board-pan`; the timer transitions an unmoved blank candidate to `marquee-pending`. An unselected Object becomes selected on release and cannot move during that first stream. An already selected Object may call the existing `beginObjectDrag` path.

- [ ] **Step 5: Run build, syntax checks, and harness**

Expected: all V4.03 checks and the new single-Touch checks pass; counts remain 1,000/975 before mutation tests.

- [ ] **Step 6: Commit the single-Touch controller**

```powershell
git add -- decoded/mindmap.html tests/mindmap-browser-harness.html tools/mindmap.html
git commit -m "Add Freeform-style single-touch navigation"
```

---

### Task 3: Add Two-Finger Pan/Pinch, Await-All-Up, and Inertial Pan

**Files:**
- Modify: `tests/mindmap-browser-harness.html`
- Modify: `decoded/mindmap.html`
- Regenerate: `tools/mindmap.html`

**Interfaces:**
- Consumes: `touchGestureController`, `transitionTouchGesture`, `updateTransform()`, `clearFitRestore()`.
- Produces: `beginTouchPinch()`, `applyTouchPinch()`, `recordPanSample()`, `startTouchInertia()`, `cancelTouchInertia()`.

- [ ] **Step 1: Add failing Pan/Pinch and cancellation tests**

Add checks that dispatch two Touch pointers over a Node and blank Board:

```javascript
const pinchNode = win.document.getElementById('n30');
const pinchNodeBefore = exactPosition(pinchNode);
const pinchViewBefore = win.eval('({cx,cy,zoom,step:curStep})');
pointer(win, pinchNode, 'pointerdown', 560, 420, {pointerId:211,pointerType:'touch',isPrimary:true});
pointer(win, board, 'pointerdown', 760, 420, {pointerId:212,pointerType:'touch',isPrimary:false});
pointer(win, win, 'pointermove', 520, 450, {pointerId:211,pointerType:'touch',isPrimary:true});
pointer(win, win, 'pointermove', 820, 450, {pointerId:212,pointerType:'touch',isPrimary:false});
pointer(win, win, 'pointerup', 820, 450, {pointerId:212,pointerType:'touch',isPrimary:false});
const waiting = win.__touchGestureController.state;
pointer(win, win, 'pointermove', 500, 470, {pointerId:211,pointerType:'touch',isPrimary:true});
pointer(win, win, 'pointerup', 500, 470, {pointerId:211,pointerType:'touch',isPrimary:true});
const pinchViewAfter = win.eval('({cx,cy,zoom,step:curStep})');
assertion(report, 'Pinch over an Object changes view without moving the Object or History',
  pinchViewAfter.zoom !== pinchViewBefore.zoom && samePosition(pinchNodeBefore, exactPosition(pinchNode)) && pinchViewAfter.step === pinchViewBefore.step);
assertion(report, 'lifting one Pinch pointer waits for all pointers up', waiting === 'await-all-up');
```

Add an inertia check that performs a fast blank Pan, confirms `inertiaFrame !== null`, dispatches a new Touch, and confirms the frame is cancelled without History.

- [ ] **Step 2: Run the harness and verify the Pinch check fails**

Expected: the view does not Zoom or controller never reaches `await-all-up`.

- [ ] **Step 3: Implement centroid-anchored Pan/Pinch**

Use these controller records:

```javascript
function beginTouchPinch() {
  const points = Array.from(touchGestureController.pointers.values()).slice(0,2);
  const midpoint = {x:(points[0].x+points[1].x)/2,y:(points[0].y+points[1].y)/2};
  touchGestureController.pinch = {
    ids:[points[0].id,points[1].id],
    startDistance:Math.hypot(points[1].x-points[0].x,points[1].y-points[0].y),
    anchorX:(midpoint.x-cx)/zoom, anchorY:(midpoint.y-cy)/zoom,
    startZoom:zoom
  };
  transitionTouchGesture('pinch-pan');
}
```

On move, clamp Zoom to `0.1..3`, then calculate `cx = midpoint.x - anchorX * zoom` and `cy = midpoint.y - anchorY * zoom`. On first Pinch release, transition to `await-all-up`; return to `idle` only when the pointer map is empty.

- [ ] **Step 4: Implement cancellable inertia**

Keep the latest five Pan samples with timestamps. On release, start a `requestAnimationFrame` loop capped at 650 ms, decay velocity per elapsed time, call `updateTransform()`, and stop below `0.08 px/ms`. `cancelTouchInertia()` must run on every new pointer, mode change, modal opening, view reset, import, Undo, and Redo.

- [ ] **Step 5: Run build, syntax checks, and complete harness**

Expected: all Pan/Pinch/inertia checks pass; navigation creates no History and no Object movement.

- [ ] **Step 6: Commit multi-touch navigation**

```powershell
git add -- decoded/mindmap.html tests/mindmap-browser-harness.html tools/mindmap.html
git commit -m "Add MindMap touch Pan Pinch and inertia"
```

---

### Task 4: Add Touch Multi-Selection and 45-Degree Object Lock

**Files:**
- Modify: `tests/mindmap-browser-harness.html`
- Modify: `decoded/mindmap.html`
- Regenerate: `tools/mindmap.html`

**Interfaces:**
- Consumes: Selection Registry APIs `toggleSelection`, `setPrimarySelection`, `syncSelectionVisuals`, existing mixed-selection `beginObjectDrag` geometry.
- Produces: `beginTouchObjectHold()`, `toggleTouchHeldSelection()`, `lockDeltaToNearestAxis(dx, dy)`.

- [ ] **Step 1: Add failing additive-selection and axis-lock tests**

Test a held selected Node plus a second-finger tap on an image or Floating Text, then assert both Selection Registry keys exist. Test a later second-finger tap on the same Object removes it. Test a selected Node drag with a helper finger where a `(90,35)` raw delta resolves to horizontal and a `(70,62)` raw delta resolves to 45 degrees.

Use this assertion shape:

```javascript
const locked = win.eval('lockDeltaToNearestAxis(70,62)');
assertion(report, 'helper Touch supports diagonal 45-degree movement lock',
  Math.abs(Math.abs(locked.dx)-Math.abs(locked.dy)) < 0.001, JSON.stringify(locked));
```

- [ ] **Step 2: Run the harness and verify the lock function is missing**

Expected: FAIL because `lockDeltaToNearestAxis` is not defined.

- [ ] **Step 3: Implement deterministic nearest-axis locking**

```javascript
function lockDeltaToNearestAxis(dx, dy) {
  const length = Math.hypot(dx, dy); if(!length) return {dx:0,dy:0};
  const step = Math.PI / 4;
  const angle = Math.round(Math.atan2(dy, dx) / step) * step;
  return {dx:Math.cos(angle)*length, dy:Math.sin(angle)*length};
}
```

When a second Touch arrives during `object-drag`, mark it as a helper and enter `axis-lock`, not `pinch-pan`. Releasing only the helper returns to `object-drag`; releasing the primary commits one existing drag activity.

- [ ] **Step 4: Implement held-Object additive selection**

Do not start Object movement until the primary pointer crosses slop. While it remains held, a second Touch tap calls the same Selection Registry toggle used by Shift+click. Do not show a context menu and do not alter History.

- [ ] **Step 5: Run full harness and commit**

Expected: mixed selection, lock, existing Align/Dist, batch Delete, Undo/Redo, and all earlier checks pass.

```powershell
git add -- decoded/mindmap.html tests/mindmap-browser-harness.html tools/mindmap.html
git commit -m "Add touch multi-selection and movement lock"
```

---

### Task 5: Enforce Strict Pencil Modes and Complete Checkpoint A

**Files:**
- Modify: `tests/mindmap-browser-harness.html`
- Modify: `decoded/mindmap.html`
- Modify: `content/mindmap-info.html`
- Modify: `HANDOFF.md`
- Regenerate: `tools/mindmap.html`

**Interfaces:**
- Consumes: existing `PencilModeController`, Touch controller, Node/Floating Text/Area/Note/Find editable fields.
- Produces: `isStrictPencilEnvironment()`, `setStrictPencilTestOverride(value)`, `applyPencilEditability()`, `pencilEditableRegistry`, `window.__lastPointerDiagnostic`.

- [ ] **Step 1: Add failing strict-mode tests**

Force the iPad path in the iframe:

```javascript
win.setStrictPencilTestOverride(true);
win.setPencilMode('control', {persist:false,toast:false});
const editableInControl = win.eval(`Array.from(document.querySelectorAll('input,textarea,[contenteditable]')).filter(el=>!el.closest('#mm-ui') && (el.isContentEditable || (!el.readOnly && !el.disabled))).length`);
assertion(report, 'strict Control exposes no Pencil-writable MindMap field', editableInControl === 0, String(editableInControl));
```

Then switch to Writing and assert supported fields restore their original editable/readonly state, Pencil structure gestures do nothing, finger Node control still works, and Pointer diagnostics record `pen` and `touch` without entering graph state.

- [ ] **Step 2: Run the harness and verify strict locking fails**

Expected: Control leaves contenteditable Node fields writable.

- [ ] **Step 3: Implement environment detection and editability registry**

```javascript
let strictPencilTestOverride = false;
const pencilEditableRegistry = new Map();
function isStrictPencilEnvironment() {
  return strictPencilTestOverride || (/iPad|iPhone|iPod/.test(navigator.userAgent)) || (navigator.platform === 'MacIntel' && navigator.maxTouchPoints > 1);
}
window.setStrictPencilTestOverride = value => { strictPencilTestOverride = Boolean(value); applyPencilEditability(); };
```

`applyPencilEditability()` captures each field's original `contenteditable` and `readonly` state once. In strict `🧭`, set contenteditable fields to `false` and text inputs/areas to `readOnly = true`; in `✏️`, restore the captured state. Mutation-created fields must be registered before they are shown.

- [ ] **Step 4: Route Pencil Control and Writing explicitly**

In `🧭`, blank Pen drag uses Board Pan; Objects use select-before-drag and structural controls; fields cannot focus. In `✏️`, Pen on structure is suppressed for the entire pointer lifetime while Touch continues through the Touch controller. Mode change cancels Touch inertia, flushes editors, and clears transient Pen state.

- [ ] **Step 5: Build and run Checkpoint A automated verification**

Run build, all three inline-script parses, `git diff --check`, and the complete browser harness.

Expected: PASS, 1,000/975, zero failures/fallbacks/throttles.

- [ ] **Step 6: Update Help and HANDOFF as physically unverified**

Document Freeform Touch, `🧭` strict read-only, `✏️` writing-only, and the Checkpoint A iPad test list. Mark the behavior `Pending physical iPad verification`.

- [ ] **Step 7: Stop for the user's physical iPad Checkpoint A**

Ask the user to test Finger Pan/inertia, long-press marquee, Pinch over blank/Object, select-before-drag, additive selection, 45-degree lock, no Scribble in `🧭`, Pencil structure controls in `🧭`, and finger controls in `✏️`.

Do not begin Task 6 until the user reports Checkpoint A passed or requested fixes are implemented and retested.

- [ ] **Step 8: Record the physical result and commit Checkpoint A**

```powershell
git add -- HANDOFF.md content/mindmap-info.html decoded/mindmap.html tests/mindmap-browser-harness.html tools/mindmap.html
git commit -m "Add MindMap V4.04 Freeform touch controls"
```

Do not push yet.

---

### Task 6: Add Scribble Target Arming and the Transparent Board Proxy

**Files:**
- Modify: `tests/mindmap-browser-harness.html`
- Modify: `decoded/mindmap.html`
- Regenerate: `tools/mindmap.html`

**Interfaces:**
- Consumes: strict Writing mode, Touch controller, real editable fields, History save boundaries.
- Produces: `scribbleSurfaceController`, `armScribbleTarget(target, event)`, `closeScribbleTarget(options)`, `syncScribbleProxyInput()`, `scribbleTargetLabel(target)`.

- [ ] **Step 1: Add failing lifecycle and plain-text routing tests**

```javascript
win.setPencilMode('write', {persist:false,toast:false});
const note = win.document.getElementById('node-note-input');
win.armScribbleTarget(note, null);
const armed = win.__scribbleSurfaceController;
assertion(report, 'Writing arms one target and creates one Board-wide proxy',
  armed.target === note && armed.surface && armed.surface.isConnected);
armed.surface.textContent = 'ข้อความจากพื้นที่เขียน';
armed.surface.dispatchEvent(new InputEvent('input',{bubbles:true,inputType:'insertText',data:'ข้อความจากพื้นที่เขียน'}));
assertion(report, 'proxy input synchronizes to the armed textarea only',
  note.value.includes('ข้อความจากพื้นที่เขียน'));
```

Also assert the proxy and target IDs are absent from `JSON.stringify(currentMindmapState())` except for the resulting real project text.

- [ ] **Step 2: Run the harness and verify the controller is missing**

Expected: FAIL because `armScribbleTarget` and `__scribbleSurfaceController` do not exist.

- [ ] **Step 3: Add proxy CSS and controller state**

```javascript
const scribbleSurfaceController = {
  target:null, surface:null, label:null, beforeText:'', lastProxyText:'',
  targetHistoryStart:null, activePointerId:null
};
window.__scribbleSurfaceController = scribbleSurfaceController;
```

Create one fixed/Board-aligned transparent `contenteditable="true"` proxy with `touch-action:none`, transparent text/caret, an accessible label naming the target, and a compact visible status label. Do not use `display:none`, `visibility:hidden`, or `pointer-events:none`, because Safari must hit-test it as editable for Scribble.

- [ ] **Step 4: Implement target arming and safe closure**

`armScribbleTarget` verifies that the target is connected, supported, and currently allowed in `✏️`; closes any prior target; captures plain text and History start; highlights the target; creates the proxy; and focuses it without scrolling. `closeScribbleTarget({flush:true,keepMode:true})` synchronizes once, removes highlight/proxy/label, clears references, and never switches mode unless explicitly requested.

- [ ] **Step 5: Synchronize inputs and textareas**

For `INPUT` and `TEXTAREA`, set `target.value` to the proxy text, dispatch one bubbling `input` event per proxy input, and use the existing blur/change path when the session closes. Find and other transient system fields must not call `doSaveState()`.

- [ ] **Step 6: Run build and harness, then commit the proxy foundation**

```powershell
git add -- decoded/mindmap.html tests/mindmap-browser-harness.html tools/mindmap.html
git commit -m "Add Board-wide Scribble target surface"
```

---

### Task 7: Preserve Rich Text, Route Finger Gestures Through the Proxy, and Group History

**Files:**
- Modify: `tests/mindmap-browser-harness.html`
- Modify: `decoded/mindmap.html`
- Regenerate: `tools/mindmap.html`

**Interfaces:**
- Consumes: Scribble surface controller, Touch controller, Node/Area metadata synchronization, existing `doSaveState()` and Note activity boundaries.
- Produces: `singleTextDiff(before, after)`, `applyTextDiffToRichTarget(target, diff)`, `surfaceUnderlyingTarget(x, y)`, `finishScribbleHistoryActivity()`.

- [ ] **Step 1: Add failing Rich Text and finger-passthrough tests**

Create a Node title containing `<b>เดิม</b><span style="color:red">ข้อความ</span>`, arm it, insert plain Scribble text in the middle, and assert both unaffected elements remain. While the proxy is active, dispatch Touch Pan and Object selection through its element, asserting view/selection change once and the proxy remains active until a blank Touch tap closes it.

Add Undo assertions:

```javascript
const beforeStep = win.eval('curStep');
// dispatch three proxy input events in one armed session
win.closeScribbleTarget({flush:true,keepMode:true});
const afterStep = win.eval('curStep');
assertion(report, 'one project-backed Scribble session creates one History activity', afterStep === beforeStep + 1);
win.doUndo();
assertion(report, 'one Undo restores the complete pre-Scribble Rich Text', title.innerHTML === originalHtml);
```

- [ ] **Step 2: Run harness and verify formatting/passthrough fails**

Expected: direct plain-value synchronization strips formatting or Surface Touch does not reach the Touch controller.

- [ ] **Step 3: Implement a single contiguous text diff**

```javascript
function singleTextDiff(before, after) {
  let start = 0;
  while(start < before.length && start < after.length && before[start] === after[start]) start++;
  let beforeEnd = before.length, afterEnd = after.length;
  while(beforeEnd > start && afterEnd > start && before[beforeEnd-1] === after[afterEnd-1]) { beforeEnd--; afterEnd--; }
  return {start, deleteCount:beforeEnd-start, insertText:after.slice(start, afterEnd)};
}
```

Map text offsets to DOM Ranges, delete only the changed range, insert one Text node, normalize adjacent Text nodes, and dispatch the target's existing `input` path. Preserve unaffected element wrappers and inline styles.

- [ ] **Step 4: Route Surface Touch without synthetic browser events**

```javascript
function surfaceUnderlyingTarget(x, y) {
  const surface = scribbleSurfaceController.surface;
  const previous = surface.style.pointerEvents;
  surface.style.pointerEvents = 'none';
  const target = document.elementFromPoint(x, y);
  surface.style.pointerEvents = previous;
  return target;
}
```

Pass the underlying target into `touchGestureDown(event, target)` from capture; do not redispatch a synthetic PointerEvent. Pencil remains owned by the proxy. A finger blank tap calls `closeScribbleTarget({flush:true,keepMode:true})`; other finger gestures leave it active.

- [ ] **Step 5: Group project-backed writing into one History activity**

Capture the pre-session MindMap state when arming a project-backed field. Reuse the existing Note metadata activity pattern so repeated proxy inputs update realtime without pushing steps. On close, push one final state only if project data changed. Find/search inputs never change `curStep`.

- [ ] **Step 6: Harden cancellation and disconnected targets**

Close safely on target removal, Undo/Redo state load, import, modal close, mode change, `pointercancel`, window blur, and page visibility loss. Assert no `.scribble-surface`, status label, target highlight, active Pen pointer, timer, or pending History activity remains.

- [ ] **Step 7: Run full harness and commit Checkpoint B implementation**

Expected: all V4.03, V4.04A, and V4.04B checks pass with zero correctness failures/fallbacks/throttles.

```powershell
git add -- decoded/mindmap.html tests/mindmap-browser-harness.html tools/mindmap.html
git commit -m "Complete MindMap Board-wide Scribble routing"
```

Do not push yet.

---

### Task 8: Complete V4.04 Help, Compatibility Verification, and Physical Release Gate

**Files:**
- Modify: `content/mindmap-info.html`
- Modify: `decoded/mindmap.html`
- Modify: `tests/mindmap-browser-harness.html`
- Modify: `HANDOFF.md`
- Regenerate: `tools/mindmap.html`

**Interfaces:**
- Consumes: completed Checkpoints A and B.
- Produces: displayed V4.04, final Help, durable verification record, release commit, and optional push after user approval.

- [ ] **Step 1: Add final compatibility assertions**

Assert the reported app version is `4.04`, current project state still reports `formatVersion: 1`, controller/proxy keys are absent from exported state, and an old fixture with no V4.04 fields imports with the same 1,000/975 counts.

- [ ] **Step 2: Update version and Help**

Change the visible title, About title, standalone export app version, and manifest app version to `4.04` without changing `formatVersion`. Update Help Basic/Intermediate/Advanced sections with:

- one-finger Pan and 400 ms hold-to-marquee;
- select-before-drag;
- two-finger Pinch and additive selection;
- helper-finger 45-degree lock;
- strict `🧭` and `✏️` behavior;
- Board-wide Scribble target, status label, and blank-finger dismissal;
- the limitation that a stylus reported as Touch cannot be distinguished from a finger.

- [ ] **Step 3: Run all static and browser verification**

Run:

```powershell
node build-tools.js
node -e "const fs=require('fs'),vm=require('vm');for(const file of ['decoded/mindmap.html','tools/mindmap.html','tests/mindmap-browser-harness.html']){const html=fs.readFileSync(file,'utf8');const re=new RegExp('<script(?:\\s[^>]*)?>([\\s\\S]*?)<\\/script>','gi');[...html.matchAll(re)].forEach((m,i)=>new vm.Script(m[1],{filename:file+':inline-'+(i+1)}));console.log('INLINE_JS_OK',file)}"
git diff --check
```

Run the localhost browser harness.

Expected: `PASS`, V4.04, 1,000 regular Nodes, 975 connectors, zero correctness failures, zero paint fallbacks, and zero throttled paints.

- [ ] **Step 4: Stop for physical iPad Checkpoint B**

Provide the LAN URL and ask the user to test Thai Scribble far from the armed target, target switching, Node/Description/Floating Text/Area/Find/Node Note/Area Note, finger Pan/Pinch and Object control while Surface is active, blank-finger dismissal, Rich Text preservation, Undo/Redo, reload, ZIP export, and ZIP import.

If the transparent proxy does not receive Scribble reliably, record the exact device/Safari/Pointer type result, retain Checkpoint A, and write a separate fallback-pad design instead of silently widening this plan.

- [ ] **Step 5: Record user verification in HANDOFF**

Record the physical device, Safari/iPadOS if known, Goojodoq Pointer type, passed interactions, failed interactions, and whether the transparent Surface is accepted or rejected.

- [ ] **Step 6: Commit the verified V4.04 release**

```powershell
git add -- HANDOFF.md content/mindmap-info.html decoded/mindmap.html tests/mindmap-browser-harness.html tools/mindmap.html
git diff --cached --stat
git commit -m "Release MindMap V4.04 iPad Freeform controls"
git show --name-only --format=oneline HEAD
```

Expected: only the five MindMap source/help/harness/generated/history files are committed.

- [ ] **Step 7: Push only after the user confirms release approval**

Before pushing:

```powershell
git status --short
git log --oneline origin/main..HEAD
```

Confirm no unrelated module changes or machine-local AI files are staged/tracked. After explicit approval:

```powershell
git push origin main
```
