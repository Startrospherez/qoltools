# MindMap V4.03 Pencil Modes Design

Date: 2026-07-28  
Status: Approved interaction design; implementation pending

## Purpose

Physical iPad testing showed two related problems:

1. Dragging from a Node `+` control with a stylus can create the intended Node
   while iPadOS Scribble also writes into a nearby Node field. The problem is
   easiest to reproduce with the top and bottom controls and while a Node field
   is already focused.
2. Automatic focus-aware Pencil behavior is difficult to use for handwriting.
   A Scribble stroke that crosses a Node edge or Canvas control can start moving
   the Node or activating the control.

The solution is an explicit, device-local Pencil mode with strict separation
between structural control and handwriting. Mouse and finger behavior must
remain unchanged.

## Pencil Mode Control

Add one persistent floating mode button at the bottom-left of the viewport,
directly above the Zoom percentage.

- `🧭` means Pencil Control mode.
- `✏️` means Pencil Writing mode.
- One activation cycles between the two modes.
- The button has an accessible name and tooltip that describe the current mode
  and the mode that will be selected next.
- The button remains visible when the main toolbar, Tools, Hub, and their
  flyouts are hidden.
- The Zoom percentage remains an independent control and continues to reset
  Zoom to 100%.

The last mode is stored in browser-local storage. It is a device preference,
not MindMap project data, and must not appear in History, Backup, IndexedDB
graph data, JSON, ZIP, standalone HTML, or PNG. If storage is unavailable or
contains an invalid value, the default is Pencil Control mode.

## Input Scope

Pencil mode affects only Pointer Events whose `pointerType` is `pen`.

- Mouse behavior is unchanged.
- One-finger selection, dragging, and Canvas controls are unchanged.
- Two-finger Pan/Pinch behavior remains in its existing implementation phase.
- The floating mode button and top toolbar controls remain usable with Pencil
  in both modes.

Third-party styluses that Safari reports as `touch` cannot be distinguished
from fingers by web content and therefore retain finger behavior. Physical
testing with the user's Goojodoq GQ 13 Pro determines whether Safari exposes it
as `pen`.

## Pencil Control Mode (`🧭`)

Pencil is a structural Navigate/Create/Edit-control tool and cannot write.

- Pencil can select, drag, create, delete, resize, and otherwise operate
  Canvas objects using the current primary-pointer paths.
- Starting on a Node title or Description selects or drags the Node instead of
  focusing the text field.
- Starting on any other editable field does not focus it and cannot invoke
  Scribble.
- Switching into Control mode blurs the currently focused editable field so
  native Scribble is closed immediately.
- Node `+` controls and all equivalent branch controls suppress native input
  at the start of the gesture. Dragging creates only the intended Node or
  connector.
- The `+` protection is applied uniformly to top, bottom, left, right, and
  junction/branch creation controls, including when an editable field was
  focused before the gesture.

## Pencil Writing Mode (`✏️`)

Pencil is a handwriting-only tool and cannot manipulate the Canvas.

- Pencil input is accepted only when the gesture begins directly on an
  `input`, `textarea`, or currently editable `contenteditable` field.
- The rule covers Node title and Description, Floating Text while editing,
  Find fields, Node and Area Note fields, and other real text-entry fields.
- Writing mode does not automatically focus a field. The user must tap the
  intended field directly.
- A writing gesture that begins inside an editable field remains a writing
  gesture until Pencil up/cancel, even if the stroke later crosses the field
  boundary.
- A Pencil gesture that begins outside an editable field is suppressed for its
  complete lifetime. It cannot become a writing or Canvas gesture midway.
- Pencil cannot select or move a Node, Pan the Board, create or delete objects,
  or activate Canvas controls such as `+`, `×`, and `📝`.
- Canvas dialogs or edit states that are opened from Canvas controls must first
  be opened with a finger. Pencil can then write inside their text fields.
- Switching into Writing mode does not focus any field automatically.

## Gesture State and Cancellation

The existing Pointer Interaction Controller records the Pencil mode and the
decision made at pointer-down for the lifetime of that Pencil gesture.

- Changing mode during an active Pencil gesture cancels its transient Canvas
  action and clears Pencil gesture state.
- `pointercancel`, loss of the pointer, and window blur clear transient Pencil
  state without leaving a temporary connector, selection box, disabled field,
  or pending Node creation.
- Mode changes do not create Undo/Redo activities.
- No new persisted project fields or `formatVersion` change are introduced.

## Connector Creation Guard

The connector creation guard is a permanent safety rule, not merely a visual
mode effect.

When a Node or branch `+` control begins a permitted creation gesture:

1. Cancel native text/Scribble handling at pointer-down.
2. Stop the gesture from reaching an editable Node field or generic Canvas
   handler.
3. Temporarily end text focus when required.
4. Run only the existing connector/Node creation path.
5. Clean up the guard on pointer-up, pointer-cancel, blur, or aborted creation.

In Writing mode, Pencil is not a permitted creation input, so the same control
is inert for Pencil while remaining usable by finger and mouse.

## Visual and Accessibility Behavior

- The floating button is positioned above `#zoom-status` and has a separate hit
  target.
- It displays only `🧭` or `✏️`; no permanent text label is added to the Canvas.
- Its title and accessible label explain the active mode.
- A mode change may show a short toast confirming either Pencil Control or
  Pencil Writing mode.
- The button participates in the existing theme styling but is excluded from
  toolbar-hide logic.

## Automated Verification

Extend the existing browser harness without changing the 1,000-Node fixture.

1. Control mode prevents Pencil focus/input in every editable field category.
2. Control mode routes Pencil movement from Node text into the Node drag path.
3. Top, bottom, left, and right Node `+` controls create without text mutation.
4. The `+` tests run with no focused field and with a Node field already
   focused.
5. Writing mode permits Pencil only when pointer-down begins on an editable
   field.
6. A permitted writing gesture remains permitted after moving outside its
   initial field.
7. Writing mode rejects Pencil Canvas objects and Canvas controls.
8. Finger and mouse paths remain functional in both Pencil modes.
9. The floating mode button remains visible after hiding the toolbar.
10. Mode survives reload through local storage and falls back to `🧭` for
    missing, invalid, or unavailable storage.
11. Mode changes do not change MindMap state or History position.
12. The complete browser benchmark still passes with 1,000 regular Nodes and
    975 connectors.

## Physical iPad Verification

1. In `🧭`, drag from all four Node `+` controls with the stylus. Each gesture
   creates only the expected Node/connector and never changes text.
2. Repeat while a Node title or Description is focused.
3. In `🧭`, tap and drag over Node text. The Node is selected/moved and
   Scribble does not begin.
4. In `✏️`, handwrite in Node, Floating Text, Find, Node Note, and Area Note
   fields.
5. In `✏️`, stylus contact on Nodes and Canvas controls does nothing.
6. In `✏️`, use a finger to manipulate Nodes and `+` controls normally.
7. Hide the toolbar and confirm the `🧭`/`✏️` button remains above Zoom.
8. Reload the page and confirm the last Pencil mode is restored.

## Release Boundary

This work completes the physical Pencil refinements of V4.03. It does not
start the broader V4.04 two-/three-finger controller, Goodnotes-style
Undo/Redo gestures, Pencil pressure/tilt support, or stylus-button support.
V4.03 remains uncommitted as implementation until automated verification and
the physical iPad gate both pass.
