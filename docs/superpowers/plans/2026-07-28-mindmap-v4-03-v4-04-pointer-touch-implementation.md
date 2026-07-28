# MindMap V4.03–V4.04 Pointer and iPad Touch Implementation Plan

> Implements
> `../specs/2026-07-28-mindmap-unified-pointer-touch-design.md`.
>
> The `writing-plans` skill is not installed in this session, so this document
> is the equivalent repository-local implementation plan.

## 1. Establish the V4.02 Baseline

1. Confirm the working tree contains only the approved design/plan work and
   that `decoded/mindmap.html` and `tools/mindmap.html` still represent V4.02.
2. Run `node build-tools.js`, inline JavaScript parsing, `git diff --check`,
   and the complete 1,000-Node browser harness before input changes.
3. Record the exact baseline harness result so later Pointer regressions can be
   distinguished from existing behavior.

## 2. Add Pointer Test Infrastructure

1. Extend `tests/mindmap-browser-harness.html` with helpers that dispatch
   `PointerEvent` sequences carrying explicit `pointerId`, `pointerType`,
   button, coordinate, and modifier data.
2. Add test helpers for:
   - pointer tap and double-tap;
   - pointer drag;
   - pointer cancellation;
   - simultaneous pointer groups;
   - synthetic pen input.
3. Add regression assertions that one touch sequence does not also perform a
   compatibility mouse action.
4. Keep all generated test maps and exports untracked; continue using the
   deterministic 1,000-Node fixture.

## 3. Implement the Shared Pointer Controller

1. In `decoded/mindmap.html`, add one transient controller responsible for:
   - active pointers keyed by `pointerId`;
   - high-level gesture state;
   - touch slop and tap timing;
   - pointer capture and safe release;
   - pre-gesture geometry/selection snapshots;
   - commit, rollback, and reset.
2. Centralize target classification so the controller can distinguish:
   Board, editable content, toolbar/system UI, Node, image, connector,
   Timeline Line, Floating Text, Area, and object controls.
3. Add shared normalized pointer-coordinate helpers rather than creating
   synthetic Mouse Events.
4. Add a safe `pointercancel` path that can either commit the latest valid
   single-pointer drag or roll it back when a multitouch transition owns the
   cancellation.
5. Keep all controller state out of history, backup, and project serialization.

## 4. Migrate the Desktop Entry Points

1. Replace the global Canvas `mousedown`, `mousemove`, and `mouseup` entry
   points with Pointer Event equivalents while preserving:
   - left-button marquee;
   - Shift-additive marquee;
   - Alt-marquee Timeline Line inclusion;
   - middle/right-button pan;
   - selection clearing;
   - Area-mode creation;
   - mouse cursor state.
2. Convert Node and image drag/resize entry points to Pointer Events and bind
   move/up/cancel listeners to the initiating `pointerId`.
3. Convert Timeline Line, Floating Text, and Area move/resize/copy/selection
   entry points without changing Shift/Alt/Ctrl mouse semantics.
4. Convert connector hit lines, route labels, junction tools, and Node `+`
   branch gestures to the same pointer lifecycle.
5. Retain wheel zoom, context-menu suppression, keyboard hotkeys, and mouse
   double-click behavior.
6. Run the complete desktop harness before enabling Touch-specific branches.

## 5. Implement V4.03 One-Pointer Touch and Pen

1. Route `pointerType === "touch"` through the approved one-finger behavior:
   tap/select, blank-tap clear, object drag, normal marquee, Area-mode Area
   creation, resize, Node/connector creation, and object controls.
2. Route `pointerType === "pen"` through the precise primary-pointer behavior
   without pressure, tilt, or barrel-button features.
3. Use a starting touch slop of 10 CSS pixels with no long-press delay.
4. Add explicit touch double-tap recognition for:
   - blank-board Node creation;
   - image detail;
   - Floating Text editing;
   - connector route-label editing.
   Keep desktop `dblclick` behavior unchanged.
5. Prevent Touch compatibility mouse events from re-running completed actions.
6. Apply `touch-action`, WebKit callout, and selection suppression only to the
   Board's non-editing interaction surface. Preserve native editing in Node
   fields, Note, Find, modal, and form controls.
7. Make the top toolbar fixed and horizontally scrollable; distinguish a
   horizontal toolbar drag from a button tap.
8. Keep visible controls and hit areas at the current V4.02 sizes.

## 6. Verify and Deliver V4.03

1. Add focused harness coverage for every one-pointer Mouse/Touch/Pen path,
   Area-mode exception, editing boundary, double-tap, pointer capture, cancel,
   compatibility-event suppression, and toolbar scrolling behavior.
2. Confirm every successful movement is one history activity and canceled
   non-movements add no history.
3. Update visible version and Project ZIP app version to V4.03 without changing
   project `formatVersion`.
4. Update `content/mindmap-info.html` only with the V4.03 one-pointer behavior
   that users can already exercise.
5. Regenerate `tools/mindmap.html`; run source/generated/harness inline-script
   parsing, `git diff --check`, and the complete harness.
6. Update `HANDOFF.md` with automated results and give the user separate
   desktop and iPad-landscape one-pointer checklists.
7. After user verification, commit and push V4.03 before starting V4.04.

### 6A. Apply Physical-iPad Refinements Before Closing V4.03

1. Add one shared active-state helper and appearance for `🕶️ Shader`, `🎨`,
   `▦ Grid`, and `🌄 ภาพ`; synchronize both visual state and `aria-pressed`,
   including the initially visible image layer.
2. Intercept `pointerType === "pen"` on an unfocused Node title or Description
   before native Scribble begins:
   - route movement through the existing Node drag;
   - focus the exact field after a no-movement release;
   - preserve native Scribble when that field is already focused;
   - leave finger editing unchanged.
3. Force all eight connector navigation arrows to Unicode text presentation
   and a shared text-symbol font stack.
4. Extend the V4.03 harness for toggle-state synchronization, pen-first drag
   versus focused editing, and text-presentation arrow output.
5. Rebuild and rerun source/generated/harness syntax checks, `git diff --check`,
   desktop regression checks, and physical iPad testing before committing
   V4.03.

## 7. Implement V4.04 Multitouch Navigation

1. Extend the controller to track two or three simultaneous Touch pointers.
2. On a second touch:
   - cancel an uncommitted tap/marquee;
   - restore any moved Object and mixed selection to their pre-gesture
     geometry;
   - avoid adding history;
   - enter multitouch navigation.
3. Pan from midpoint translation and zoom from distance change in the same
   gesture, anchored to the initial midpoint and clamped to 10%–300%.
4. Permit two-finger navigation to start over empty Board space or any Object.
5. Implement Goodnotes-style history gestures:
   - two-finger double-tap = one Undo activity;
   - three-finger double-tap = one Redo activity;
   - movement beyond touch slop rejects multitap and allows navigation;
   - Toolbar, Note, Find, modal, and editable targets are excluded.
6. Complete `pointercancel` recovery for browser/system interruption and always
   reset pointer capture, cursor, selection box, temporary geometry, and
   controller state.

## 8. Verify and Deliver V4.04

1. Add focused harness coverage for:
   - two-finger pan;
   - midpoint-anchored pinch zoom;
   - simultaneous pan and zoom;
   - starting over an Object;
   - one-pointer drag rollback when the second touch arrives;
   - cancellation without stale state;
   - repeated two-finger Undo and three-finger Redo;
   - multitap rejection after movement;
   - edit/UI exclusion boundaries.
2. Confirm synthetic Pointer tests do not replace the physical-device gate.
3. Update visible version and Project ZIP app version to V4.04 without changing
   project `formatVersion`.
4. Add the approved Touch Gestures section to
   `content/mindmap-info.html`.
5. Regenerate, parse inline JavaScript, run `git diff --check`, and run the
   complete 1,000-Node harness.
6. Update `HANDOFF.md` and give the user the complete physical iPad Safari
   landscape checklist from the design.
7. After physical iPad verification, commit and push V4.04. Propose a stable
   GitHub tag/release separately; do not create it without authorization.

## 9. Out-of-Scope Guardrails

- Do not add a PC/Mobile mode switch.
- Do not add user-agent or viewport-width input detection.
- Do not add enlarged invisible Touch targets unless physical testing proves
  they are needed.
- Do not add Touch Shift/Alt substitutes, phone responsive layout, Android
  certification, Pencil pressure/tilt, or new project fields.
- Do not overwrite external project ZIP/HTML files.
- Do not add exported projects, screenshots, or generated test assets to Git.
