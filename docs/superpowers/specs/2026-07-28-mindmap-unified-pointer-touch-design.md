# MindMap V4.03–V4.04 Unified Pointer and iPad Touch Design

Date: 2026-07-28
Status: Approved design, pending implementation plan

## Purpose

Extend the existing desktop MindMap interaction model to iPad Safari without
creating separate PC and mobile implementations. The first supported touch
layout is iPad in landscape orientation. Phone-specific responsive layout,
touch equivalents for Shift/Alt, and enlarged touch targets are deferred until
real use shows that they are needed.

The design changes only transient input handling. It does not change project
data and must remain compatible with `mindmap-project` `formatVersion: 1`.

## Agreed Input Model

- One finger behaves like the left mouse button.
- One-finger drag on empty board space creates a marquee selection.
- Two-finger drag pans the board.
- Two-finger pinch zooms and pans around the midpoint between the touches.
- Apple Pencil behaves like a precise single left pointer.
- Mouse behavior remains the same as V4.02, including middle/right-button pan.
- Input behavior is selected per gesture from `pointerType`; there is no
  PC/mobile mode switch and no user-agent or viewport-width detection.
- A hybrid device may alternate among mouse, touch, and pen in one session.

## Chosen Architecture

Implement one logical `Pointer Interaction Controller` inside
`decoded/mindmap.html`. Keeping the controller inside the source page preserves
the generated MindMap as a self-contained HTML file that can still run through
`file://`.

The controller receives:

- `pointerdown`
- `pointermove`
- `pointerup`
- `pointercancel`

It tracks active inputs by `pointerId`, reads `pointerType`, classifies the
gesture, and calls the existing MindMap domain actions for selection, movement,
resizing, creation, editing, panning, zooming, and history. Gesture state is
transient and is never serialized.

The alternatives were rejected:

1. Synthesizing mouse events from Touch Events is quick but risks duplicate
   events and does not model multitouch, pen, or cancellation reliably.
2. Separate mouse and touch controllers would isolate initial work but would
   duplicate behavior and drift as new MindMap objects and interactions are
   added.

## Controller States

The controller has the following mutually exclusive high-level states:

- `idle`
- `tap-candidate`
- `object-drag`
- `marquee`
- `multitouch-transform`
- `multitap-candidate`
- `editing`

Every gesture records the transient geometry and selection required to either
commit or roll back the action. Pointer capture keeps an active single-pointer
drag coherent when the pointer leaves the original DOM target.

### State transitions

- A pointer down begins as `tap-candidate`.
- Movement beyond touch slop changes a single pointer on an object to
  `object-drag`.
- Movement beyond touch slop on empty board space changes a single touch to
  `marquee`.
- A second touch cancels an uncommitted tap or marquee and starts
  `multitouch-transform`.
- If an object has already moved when the second touch arrives, the controller
  restores the pre-gesture snapshot without adding history, then begins
  `multitouch-transform`.
- A two- or three-finger group that remains within tap slop may enter
  `multitap-candidate`.
- An input field, Note, Find, or modal enters the normal browser editing path
  rather than board gesture handling.

## One-Finger and Pen Gestures

- Tap a Node, image, Timeline Line, Floating Text, or Area in Area mode to
  select it as a left click would.
- Tap empty board space to clear selection.
- Tap editable text to place the caret and show the on-screen keyboard.
- Tap `+`, `×`, `📝`, connector labels, line controls, and toolbar buttons to
  invoke their current actions.
- Drag an object to move or manipulate it as on desktop.
- Drag empty board space to create the current marquee selection.
- While Area mode is active, preserve the desktop exception: dragging empty
  board space creates an Area rather than a marquee, and tapping an existing
  Area selects it.
- Double-tap empty board space to create a Node.
- Double-tap an image to open the large image/details view.
- Double-tap Floating Text or a connector route label to edit it.
- Image, Timeline Line, Floating Text, Area, connector-point, and Node `+`
  resize/creation gestures retain their desktop semantics.

Touch movement begins immediately after crossing a small movement threshold;
there is no long-press delay. The starting touch slop is 10 CSS pixels. It is a
tunable interaction constant rather than persisted project data.

The visible sizes and hit areas of buttons and resize handles initially remain
the same as desktop V4.02. Invisible larger touch targets are not part of these
releases and will be considered only if physical iPad testing shows a real
problem.

## Two-Finger Pan and Pinch

- Two touches beginning anywhere inside the board, including over an object,
  enter board navigation.
- Translation of their midpoint pans the board.
- Change in distance between them zooms the board.
- Pan and zoom may happen together in one gesture.
- Zoom remains clamped to the existing 10%–300% range.
- The content point beneath the initial touch midpoint remains the zoom anchor.
- A second touch arriving during a one-finger object drag rolls the object and
  the rest of the selected group back to their pre-drag geometry before board
  navigation begins.
- The rollback does not create an Undo activity.

## Goodnotes-Style Undo and Redo

- Double-tap with two fingers on the board performs one Undo activity.
- Double-tap with three fingers on the board performs one Redo activity.
- Repeating the gesture repeatedly walks history one activity at a time.
- A tap group is rejected when any participating pointer moves beyond touch
  slop; movement then belongs to pan/pinch rather than history.
- These gestures do not run when they begin on the toolbar, Note, Find,
  modals, or editable fields.
- Existing Undo and Redo buttons remain available when iPadOS accessibility or
  browser behavior intercepts a gesture.

Initial recognition constants are a maximum 10 CSS pixel movement, a short
contact duration, and a double-tap interval comparable to native double-tap
behavior. Exact timing may be tuned during physical iPad testing without
changing the gesture contract.

This mapping follows the Goodnotes convention:

- <https://support.goodnotes.com/hc/en-us/articles/14069931315983-Quick-gestures-for-Undo-and-Redo>

## Pointer Cancellation and History

`pointercancel` means that the browser or operating system ended a pointer
stream, for example because another gesture took ownership, the user changed
applications, or the system interrupted input.

- If a normal object drag has a valid latest position and no multitouch
  transition is in progress, cancellation places the object at that position.
- If cancellation is part of reclassification to two-finger navigation, the
  one-finger action is rolled back first.
- If no persistent change occurred, no history entry is created.
- Each successful pointer gesture creates no more than one Undo activity.
- An unrecognized or internally inconsistent gesture restores safe transient
  state and returns to `idle` without modifying project data.

## Browser Behavior and CSS Boundaries

Board gesture handling uses Pointer Events and an appropriate declarative
`touch-action` boundary. Browser pan, zoom, callout, and accidental text
selection are suppressed only on board regions where MindMap owns the gesture.
This follows the Pointer Events specification:

- <https://www.w3.org/TR/pointerevents/>

Normal browser editing remains enabled for:

- Node title and Description fields
- Node and Area Note dialogs
- Find
- system modals
- other form controls and editable content

Touch callouts, Select All, and browser text selection are suppressed on
non-editing board objects. Entering text editing temporarily restores the
expected iPadOS selection and keyboard behavior.

The toolbar remains fixed at the top. It becomes a horizontal scroll
container:

- A tap activates a button.
- A horizontal one-finger drag scrolls the toolbar.
- Dragging the toolbar never starts a board gesture.
- Gestures beginning outside the board retain normal Safari behavior.

## PC Compatibility

- Existing desktop mouse interaction is a release gate.
- Compatibility mouse events produced after touch input must not execute the
  same action a second time.
- Mouse left, middle, and right behavior remains the same as V4.02.
- Hover remains a desktop enhancement; touch users reveal Node controls by
  selecting the Node first.
- Pen is treated as a precise primary pointer. Pressure, tilt, barrel buttons,
  and pen-specific commands are outside scope.

## V4.03 Physical-Test Refinements

Physical iPad testing approved three refinements before V4.03 is closed.

### Visible Toggle State

The `🕶️ Shader`, `🎨`, `▦ Grid`, and `🌄 ภาพ` buttons expose their current
boolean state with the same active appearance and `aria-pressed` value.

- Shader is active only while the Shader overlay is enabled.
- `🎨` is active only while the Highlight palette family is selected.
- Grid is active only while the Canvas grid is visible.
- `🌄 ภาพ` is active while the image layer is visible, including its initial
  visible state.
- Base Sepia RGB values do not change. The active Shader indicator prevents a
  Shader-over-Sepia view from being mistaken for a changed Sepia theme.

### Pen-first Node Interaction

When a Pointer Event reports `pointerType === "pen"` and begins on a Node title
or Description:

1. If that exact editable field is already focused, native editing remains in
   control so iPadOS Scribble can write into it.
2. Otherwise, the first pen contact is treated as the Node's primary
   select/drag gesture and native Scribble is suppressed for that gesture.
3. If the pen moves beyond Touch slop, the Node drag completes normally and
   the editable field is not focused.
4. If the pen is released without a drag, the Node remains selected and that
   exact title or Description field is focused. A subsequent pen contact can
   therefore use Scribble.
5. A finger can still focus the field directly. Once focused, a pen can use
   Scribble immediately.

This is a safe first iteration for Apple Pencil-compatible Pointer Events.
Third-party styluses that Safari reports as `touch` retain normal one-finger
behavior; physical testing determines whether a later explicit Pencil mode is
needed. Pressure, tilt, and stylus buttons remain outside scope.

### Text-style Direction Arrows

All eight connector navigation directions use Unicode text presentation rather
than platform-default Emoji presentation. The arrow glyphs share one text font
stack so diagonal arrows such as `↗︎`, `↘︎`, `↙︎`, and `↖︎` visually match the
horizontal and vertical arrows on iPad and desktop.

## Release Decomposition

### V4.03 — Unified Pointer Foundation

- Add the Pointer Interaction Controller.
- Migrate existing mouse entry points to Pointer Events.
- Preserve all V4.02 mouse behavior.
- Add one-finger and Apple Pencil tap, drag, marquee, resize, creation,
  double-tap, and editing behavior.
- Apply board-specific callout and selection suppression.
- Make the fixed toolbar horizontally scrollable.

### V4.04 — Multitouch Navigation

- Add two-finger pan and midpoint-anchored pinch zoom.
- Add rollback when a one-finger gesture becomes multitouch.
- Add two-finger double-tap Undo and three-finger double-tap Redo.
- Complete `pointercancel` recovery.
- Document Touch Gestures in the `i` help dialog.

Each version is completed, tested, and user-verified before the next version is
closed.

## Automated Verification

For each version:

- Run `node build-tools.js`.
- Run the inline JavaScript syntax check.
- Run `git diff --check`.
- Run the existing browser harness with the 1,000-Node test map.
- Re-run mouse selection, drag, marquee, pan, wheel zoom, resize, double-click,
  connector, annotation, Area, text, and image interaction tests.
- Add synthetic Pointer Event coverage for `mouse`, `touch`, and `pen`.
- Verify one touch does not also execute a compatibility mouse action.
- Verify one completed gesture creates one history activity.
- Verify multitouch rollback leaves no moved object or history entry.
- Verify project Import/Export from a copy and retain
  `mindmap-project formatVersion: 1`.

Synthetic browser input cannot replace physical Safari touch behavior.

## Physical iPad Acceptance Test

Use iPad Safari in landscape orientation and a copy of a real project:

1. Import a project ZIP.
2. Tap, select, clear selection, edit text, and activate each control type.
3. Drag Nodes, images, Timeline Lines, Floating Text, and Areas.
4. Draw marquee selections through a populated part of the board.
5. Enter Area mode, draw a new Area, select an Area, and then leave Area mode.
6. Double-tap to create/edit/open the applicable object types.
7. Pan and pinch from empty board space and over a Node.
8. Begin dragging an object, add a second finger, and confirm rollback.
9. Repeatedly Undo and Redo with the two- and three-finger double taps.
10. Scroll the toolbar horizontally and activate buttons near both ends.
11. Export a ZIP and import it again to verify retained data.

Actual Apple Pencil testing is desirable when hardware is available but does
not block V4.03 when synthetic pen tests pass. iPhone, Android, portrait-phone
layout, large touch targets, and touch substitutes for Shift/Alt are explicitly
outside this design.

## Data Safety and Delivery

- Never overwrite an external user ZIP or HTML file.
- Use only workspace or temporary copies for testing.
- Edit `decoded/mindmap.html`, update `content/mindmap-info.html` when V4.04
  adds help content, and regenerate `tools/mindmap.html`.
- Update `HANDOFF.md` after each user-verified release.
- Do not add generated test projects or exports to Git.

## Success Criteria

- V4.02 desktop workflows behave the same under the new controller.
- iPad landscape supports the agreed one-finger, two-finger, three-finger, and
  Pencil interactions.
- No touch gesture executes twice.
- Gesture reclassification does not leave accidental movement or history.
- The toolbar remains usable without changing its current button organization.
- Existing project files import and export without migration or data loss.
