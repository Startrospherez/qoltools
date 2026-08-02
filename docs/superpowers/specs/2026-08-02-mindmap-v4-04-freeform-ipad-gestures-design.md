# MindMap V4.04 Freeform-Style iPad Gestures and Board-Wide Scribble Design

Date: 2026-08-02  
Status: Approved design sections; awaiting written-spec review

## Purpose

Physical iPad testing of V4.03 showed that event-level Pencil interception is
not sufficient to stop iPadOS Scribble reliably. Pencil contact can be claimed
by an editable web field before the current Pointer handler prevents it. The
same testing also showed that the intended two-finger Board navigation was not
actually implemented: the second Touch was suppressed instead of becoming a
Pan/Pinch gesture.

V4.04 replaces the partial mobile interaction layer with a Freeform-style
gesture controller and strict Pencil modes:

- Touch navigates, selects, and manipulates the Board without competing
  gesture paths.
- `🧭` makes Pencil a structural Select/Scroll/Create tool with no Scribble.
- `✏️` makes Pencil a writing-only tool and provides an experimental
  Board-wide Scribble surface after a text target is chosen.
- Mouse and keyboard behavior on PC remains unchanged.

## Apple Interaction Basis

The design adapts the following documented Freeform behavior rather than
copying the whole application:

- One-finger drag navigates an infinite Board and Pinch changes Zoom.
- Touch-and-hold on blank Canvas followed by a drag performs marquee
  selection.
- Holding one selected item while tapping other items with another finger
  extends a selection.
- A second finger held while an item is moving constrains its direction.
- Apple Pencil can switch between writing and Select and Scroll behavior.
- Text editing and diagram connectors remain explicit operations.

References:

- <https://support.apple.com/en-nz/guide/ipad/ipade453ddaa/ipados>
- <https://support.apple.com/en-il/guide/ipad/ipad0b4f22b0/ipados>
- <https://support.apple.com/en-in/guide/ipad/ipad5a22ec43/ipados>
- <https://support.apple.com/en-ie/guide/ipad/ipad06d8aa1d/ipados>
- <https://support.apple.com/en-lamr/guide/ipad/ipad355ab2a7/ipados>

## Scope

V4.04 includes:

1. A single Touch gesture state machine.
2. One-finger Board Pan with cancellable inertia.
3. Touch-and-hold marquee selection.
4. Two-finger Pan/Pinch.
5. Two-finger additive selection.
6. Horizontal, vertical, and 45-degree Object movement constraints.
7. Strict `🧭` and `✏️` Pencil modes on iPad-class devices.
8. An experimental transparent Board-wide Scribble surface.
9. Browser-harness simulation and physical iPad checkpoints.

Alignment guides, Object locking, permanent Object groups, freehand drawings,
Pencil pressure/tilt, and stylus-button support are deferred. Existing Grid,
Snap, Align, Dist, Selection Registry, connector, Note, Find, History, import,
and export behavior remains in scope only where the new input paths invoke it.

## Platform Boundary

The Freeform-style Touch layer applies to touch-capable browsers. Strict
editable-field locking and Board-wide Scribble are enabled for iPad/iPhone
class Safari environments or after a real Pen pointer is observed. A test-only
override lets the browser harness exercise these paths on desktop Chromium.

Mouse and keyboard behavior remains unchanged. In particular, PC users can
continue clicking directly into Node text even when the browser-local Pencil
mode is `🧭`.

Third-party styluses can be treated as Pencil only when Safari reports their
Pointer type as `pen`. If a stylus is reported as `touch`, web content cannot
reliably distinguish it from a finger. The controller records the latest
Pointer type in transient diagnostic state so the physical test can identify
the Goojodoq GQ 13 Pro behavior without adding visible production UI or project
data.

## Touch Gesture Controller

Introduce one transient `TouchGestureController`. It owns all active Touch
pointers and exposes exactly one gesture state at a time:

- `idle`
- `tap-candidate`
- `board-pan`
- `inertial-pan`
- `marquee-pending`
- `marquee`
- `object-drag`
- `object-multiselect`
- `axis-lock`
- `pinch-pan`
- `await-all-up`

No downstream legacy handler may independently promote the same Touch stream
to a second gesture.

### Blank Board

- Touch down starts a tap candidate and a 400 ms long-press timer.
- Movement beyond the existing 10 CSS-pixel Touch slop before the timer fires
  becomes Board Pan.
- Remaining within slop until the timer fires becomes marquee-pending; later
  movement displays and updates the marquee rectangle.
- Touch up without movement or long press clears the current selection.
- Normal marquee selection includes Node, image, and Floating Text, but not
  Timeline Line. This preserves the current selection policy.

### Objects and Selection

- The first tap on an unselected Object selects it without moving it.
- A later drag beginning on an already selected Object moves the entire
  selection by the same delta and preserves existing Snap and History rules.
- Holding an Object without crossing drag slop allows a second finger to tap
  other Objects to add or remove them from the Selection Registry.
- Handles, delete controls, Node `+`, Note controls, connector labels, and Area
  controls retain their explicit actions and do not become generic Object
  drags.
- Area selection continues to follow Area mode restrictions.

### Pan, Pinch, and Inertia

- Two Touch pointers that do not begin during an Object drag enter
  `pinch-pan`, regardless of whether either pointer began over an Object.
- The midpoint controls Pan while the distance ratio controls Zoom. The Canvas
  coordinate under the midpoint remains anchored during the transform.
- Pinch uses the existing Zoom limits.
- After a Pinch pointer is lifted, the controller enters `await-all-up` and
  ignores manipulation until every participating pointer is released. This
  prevents the remaining finger from moving an Object or starting marquee.
- Board Pan computes recent velocity. On release it may continue for at most
  650 ms with decaying velocity and stops below the movement threshold.
- Any new pointer, mode change, dialog, undo/redo, import, or view reset cancels
  inertia immediately.
- Navigation and inertia never create History activities.

### Straight and Diagonal Movement

When a selected Object is already being dragged, a second finger touching and
holding the Board changes the gesture to `axis-lock` instead of Pinch. Movement
is constrained to the nearest multiple of 45 degrees: horizontal, vertical, or
diagonal. Releasing the helper finger returns to unconstrained movement without
starting a new History activity. One completed Object drag remains one Undo
activity.

## Pencil Mode Controller

The existing browser-local `PencilModeController` remains the authority for
`🧭` and `✏️`. Its mode is stored in local storage, not in project data.

### Control Mode (`🧭`)

On the strict iPad/Pencil path, all Canvas and dialog text inputs are made
non-editable before Pencil contact can begin. This is a persistent mode state,
not a pointer-down reaction, so Safari has no Scribble target to claim.

- Pencil drag on blank Board pans with the same inertia as Touch.
- Pencil tap selects an Object.
- Pencil can move an already selected Object and use structural controls such
  as Node `+`, delete, resize, Note, connectors, Line, Text, and Area controls.
- Pencil cannot focus, edit, or Scribble into any text field.
- Switching to `🧭` flushes and closes the active writing target, blurs editors,
  removes the Scribble surface, and restores structural interaction.

### Writing Mode (`✏️`)

- Pencil contact on a non-editable Canvas location is inert until a target is
  armed.
- A single Pencil or finger tap on a supported text field arms that exact
  field as the writing target.
- Pencil cannot select, move, create, resize, or delete Canvas Objects while
  `✏️` is active.
- Finger behavior remains fully available: fingers can Pan, Pinch, select,
  move, use controls, and open dialogs according to the Touch rules.
- A finger tap on blank Board closes the writing target and Scribble surface
  but leaves the mode at `✏️`. Pencil remains inert until another target is
  armed.
- Switching to another text field closes the previous writing activity and
  arms the new field.
- All text-entry locations, including Node/Area Note, Find, and dialog fields,
  require `✏️` on the strict iPad/Pencil path.

## Board-Wide Scribble Surface

After a writing target is armed, create one transparent, editable proxy over
the usable Board. Apple documents that Scribble can extend beyond a text
field's edges, but beginning handwriting anywhere on the Board requires this
custom proxy.

### Layering and Routing

- The proxy is transient and never serialized.
- Actual editable targets and system controls remain above the proxy so the
  target can be changed and dialogs can still be operated.
- Pencil input anywhere else on the usable Board is received by the proxy and
  routed to the armed target.
- Touch events received by the proxy are delegated to the central Touch
  controller using an underlying-target hit test. The proxy must not create a
  second synthetic browser gesture or permit a legacy handler to act again.
- A thin highlight identifies the armed field. A compact status label names
  the target, for example `✏️ พระอานนท์ · Description`.
- The target remains fixed for the lifetime of each Pen pointer, even if the
  stroke crosses another Node or control.

### Text Synchronization

- Plain inputs and textareas synchronize their string values directly.
- Rich text targets use a before/after text diff and apply only the changed
  range to the real target so unaffected formatting remains intact.
- Target input/change events continue to drive the existing Node geometry,
  connector rendering, Note synchronization, Find, backup, and save paths.
- One armed-target session for project-backed text becomes one History
  activity. Transient system fields such as Find never create project History.
  Changing target, tapping blank Board, switching mode, closing a dialog,
  window blur, or pointer cancellation flushes the latest input and closes any
  applicable activity.
- If a target is deleted, disconnected, or replaced by Undo/Redo, the proxy
  closes safely without applying text to another Object.

### Experimental Boundary and Fallback

Transparent editable hit areas can behave differently between Safari versions
and third-party styluses. Checkpoint B therefore remains an explicit physical
experiment. If Safari or Goojodoq does not deliver Scribble input reliably, the
gesture and strict-mode work remains valid and the proxy can be replaced in a
later patch by a large visible writing pad without changing project data or
the Touch controller.

## Cancellation and Error Handling

- `pointercancel`, lost pointers, window blur, mode change, modal closure, and
  project reload clear all timers, pointer ownership, marquee UI, temporary
  connector previews, axis locks, inertia frames, and Scribble proxy state.
- A second Touch promotes or changes the current Touch gesture only through
  the state machine. It never causes the first legacy action to commit
  accidentally.
- An incomplete Object drag rolls back to its last valid position unless the
  existing interaction contract explicitly commits on cancellation.
- Failed proxy activation leaves the selected text target editable in `✏️`
  but never enables structure manipulation by Pencil.
- Mode and target changes do not themselves create History entries.

## Data Compatibility

- Displayed application version becomes V4.04 when the user-visible behavior
  is delivered.
- `mindmap-project` remains `formatVersion: 1`.
- Gesture state, Pencil mode, armed target, inertia, pointer diagnostics, and
  Scribble proxy content are never written to graph state, History snapshots,
  backup graph data, IndexedDB project records, JSON, ZIP, standalone HTML, or
  PNG.
- Existing projects and optional connector/annotation fields remain compatible.

## Delivery Checkpoints

### Checkpoint A — Freeform Navigation and Strict Modes

Deliver and physically test:

- one-finger Pan and inertial release;
- long-press marquee;
- select-before-drag;
- two-finger additive selection;
- Pan/Pinch and all-pointers-up reset;
- 45-degree movement constraints;
- strict `🧭` read-only behavior;
- `✏️` structural blocking while finger control remains available.

At this checkpoint, writing can still begin in the actual selected field. The
user performs a physical iPad test before Checkpoint B starts.

### Checkpoint B — Board-Wide Scribble

Deliver and physically test target arming, transparent proxy input, writing
from any Board location, target switching, finger passthrough, blank-Touch
dismissal, Rich Text preservation, Undo grouping, and reload persistence of
the resulting project text.

## Automated Verification

Extend the existing 1,000-Node/975-connector browser harness with a forced iPad
test path:

1. Mouse and keyboard behavior remains unchanged.
2. One Touch stream owns only one gesture state.
3. Blank drag pans; blank hold-and-drag selects.
4. First Object tap selects without movement; later drag moves the selection.
5. A held Object plus second-finger taps adds/removes selection entries.
6. Two-finger Pan/Pinch keeps the midpoint Canvas coordinate anchored.
7. Lifting one Pinch finger enters `await-all-up`.
8. Inertia decays, is cancellable, and creates no History activity.
9. A helper finger constrains movement to the nearest 45-degree axis.
10. `🧭` exposes no Pencil-editable target on the strict path.
11. `✏️` blocks Pencil structure operations while finger controls still work.
12. Proxy input routes only to the armed target.
13. Finger blank tap closes the proxy without changing `✏️`.
14. Rich Text outside the changed range is preserved.
15. One armed-target session creates one Undo activity.
16. Cancellation leaves no proxy, timer, inertia, drag, or pointer residue.
17. Graph state and `formatVersion: 1` remain compatible.
18. The complete benchmark retains zero correctness failures, paint fallbacks,
    and throttled paints.

## Physical iPad Verification

Checkpoint A verifies Safari and Goojodoq interaction quality:

1. Finger Pan, inertia, long-press marquee, selection, and Object drag.
2. Pinch from blank Board and over Objects without moving Objects.
3. Additive selection and 45-degree lock with a helper finger.
4. No Scribble anywhere in `🧭`, including focused-looking Node text and all
   four Node `+` controls.
5. Pencil structural editing in `🧭` and finger structural editing in `✏️`.
6. Pointer-type diagnostic for the Goojodoq stylus.

Checkpoint B verifies:

1. Target arming with Pencil and finger.
2. Thai Scribble started from blank areas far from the target.
3. Realtime synchronization to Node, Description, Floating Text, Area, Find,
   Node Note, and Area Note.
4. Finger navigation and Object control while the proxy is active.
5. Blank finger tap closes the target but remains in `✏️`.
6. Target switching, Rich Text preservation, Undo/Redo, save, reload, ZIP
   export, and ZIP import.

## Release Gate

V4.04 is not committed as a completed feature or pushed until both automated
verification and the corresponding physical iPad checkpoint pass. Checkpoint
commits may be used as recoverable development milestones, but Help and
`HANDOFF.md` must clearly mark unverified behavior until the user confirms it.
