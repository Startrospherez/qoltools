# MindMap V4.00–V4.02 Micro-release Design

## Goal

Extend the user-verified V3.99 MindMap in three token-safe, reversible
micro-releases. V4.00 improves large-map selection. V4.01 adds grouped geometry
editing. V4.02 improves Area context after navigation, new Floating Text
defaults, and two-way Node metadata editing from the Note dialog.

The releases do not implement Area insert-space behavior and do not create a
structural relationship between Areas and Timeline Lines. Both remain
independent annotation objects. Existing `mindmap-project formatVersion: 1`
files remain compatible.

## V4.00: Directional selection

### Directional selection

The most recent valid pointer position on the Canvas becomes the boundary of a
screen-spanning selection half-plane:

- `Alt+;` selects every eligible object above the pointer.
- `Alt+,` selects every eligible object to the left of the pointer.
- `Alt+.` selects every eligible object below the pointer.
- `Alt+/` selects every eligible object to the right of the pointer.
- Adding Shift, for example `Shift+Alt+/`, preserves the current Selection
  Registry and adds the matching objects. Without Shift, the result replaces
  the current selection.

Eligible objects are Nodes, images, and Floating Text. Timeline Lines and Areas
are not included. An object qualifies when its visible Canvas bounds overlap
the selected half-plane, matching ordinary marquee's overlap semantics.

The nearest newly matched object to the pointer becomes primary when replacing
the selection. When adding, the current primary remains if it still exists;
otherwise the nearest new match becomes primary.

Directional shortcuts do nothing while focus is in an editable field,
contenteditable element, search control, or modal. They use the last valid
Canvas pointer coordinate and show a short informational toast if no such
coordinate is available yet.

### Palette shortcut adjustment

`Alt+;` no longer applies border color 15 because it is reassigned to upward
selection. `Alt+'` cycles border colors 15 and 16:

- If the primary object's current border is color 15, apply color 16.
- If it is color 16, apply color 15.
- Otherwise begin with color 15.

The selected Normal/Highlight palette family still determines the exact color
token. All selected compatible objects receive the chosen border color through
the existing color application path and one existing history activity.

### Marquee behavior

- Ordinary left-drag marquee selects Nodes, images, and Floating Text.
- Shift+marquee adds those results to the current selection.
- Alt+left-drag beginning on empty Canvas selects Nodes, images, Floating Text,
  and Timeline Lines.
- Shift+Alt+marquee adds those results to the current selection.
- Alt+drag beginning directly on an object retains the existing duplicate-drag
  behavior and does not start a marquee.
- Area mode retains its existing empty-space Area creation gesture. Exit Area
  mode before using empty-space Alt+marquee.

Timeline Lines qualify when their visible segment intersects the marquee
rectangle. Nodes, images, and Floating Text retain rectangle-overlap matching.
Areas remain selectable through Area mode and are never accidentally captured
by marquee.

The ordinary and Alt marquee paths share one candidate collector so later
changes cannot make their Node/image/Text overlap behavior diverge.

## V4.01: Grouped geometry

### Group resize for Timeline Lines

Only the primary Timeline Line displays endpoint handles. When more than one
Line is selected and either endpoint handle is dragged:

- The corresponding stored endpoint (`start` or `end`) of every selected Line
  receives the same Canvas `dx` and `dy` as the primary endpoint.
- This rule applies even when selected Lines have different orientations.
- Snap is calculated from the primary endpoint and the resulting common delta
  is applied to all selected Lines.
- The shared delta is limited by the most restrictive selected Line so no Line
  becomes shorter than the existing minimum length.
- Selected objects of other kinds remain selected but are not resized.
- One pointer gesture creates one Undo/Redo activity.

Canceling through Escape or window blur restores the complete pre-gesture
geometry snapshot.

### Group resize for Areas

Only the primary Area displays resize handles. When multiple Areas are selected
and a handle is dragged:

- Every selected Area moves the same named edge or corner by one shared Canvas
  delta.
- Each Area's opposite edge or corner remains anchored.
- Snap is calculated from the primary Area's active edge or corner.
- The common delta is constrained by the most restrictive selected Area so all
  Areas keep the existing minimum width and height.
- Selected objects of other kinds remain selected but are not resized.
- One pointer gesture creates one Undo/Redo activity.

### Shift-axis Area movement

Area movement gains the same dominant-axis lock used by Nodes and Floating
Text:

- Once movement exceeds the drag threshold, horizontal-dominant movement locks
  `dy` to zero and vertical-dominant movement locks `dx` to zero.
- If the dragged Area belongs to a mixed selection, every selected object moves
  by the same locked delta.
- Snap remains anchored to the dragged primary Area.

Shift-click must retain its current Area selection toggle. Therefore Area
pointer handling stays pending until the movement threshold is known:

- Release without crossing the threshold performs Shift-toggle.
- Crossing the threshold starts axis-locked movement. An unselected Area is
  added to the selection and becomes primary before movement; a selected Area
  remains selected.

One completed movement creates one Undo/Redo activity. Escape or window blur
restores the full selection geometry snapshot.

## V4.02: Navigation context and editable metadata

### Area context after Node navigation

The existing framed blue Area-context toast is replaced with borderless
screen-space text:

- Each distinct non-empty overlapping Area name renders on its own line.
- Each line uses that Area's stored color and a subtle text shadow for
  readability across Sepia, Dark, and Sepia with Dark Canvas.
- The text has no icon, background, border, or pill container.
- Font size is 28 CSS pixels and does not scale with Canvas zoom.
- The stack is horizontally centered and placed dynamically halfway between
  the navigated Node's lower screen edge and the top of the bottom navigation
  toast. Its position is clamped so it does not overlap either element or leave
  the usable viewport.
- If a navigation path such as Global Find does not show the bottom navigation
  toast, the lower edge of the usable viewport minus the existing bottom-control
  safe zone is used as the lower positioning anchor.
- The stack fades out after 4 seconds. A later navigation replaces the content,
  position, colors, and timer.
- If the Node overlaps no named Area, any prior Area context is hidden.

Duplicate names are displayed once. If duplicate-named Areas overlap the same
Node, the first matching Area in annotation order supplies that displayed
name's color.

All existing call sites that intentionally reveal Area context after
programmatic Node navigation continue to use the shared renderer, including
connector-route navigation and Node results from Global Find.

### Floating Text defaults

New Floating Text objects use only:

- Title: `หัวข้อ`
- Description: `คำอธิบาย...`

Existing Floating Text content is unchanged. No persisted schema changes are
required.

### Two-way Node title and Description editing

The Node Note dialog replaces the read-only Node heading with editable Rich
Text fields for title and Description:

- Opening a Node Note initializes both fields from the Node's current
  `innerHTML`, preserving colors, emphasis, line breaks, and other supported
  inline formatting.
- Editing either field synchronizes its `innerHTML` to the Node immediately.
- Targeted Node geometry and connected-line updates run through
  `requestAnimationFrame` so connectors follow any reflow without rebuilding
  the full map on every keystroke.
- Editing the title or Description directly on the Node remains unchanged.
  Reopening the Note dialog always reads the latest Node values.
- Note text remains a multiline plain-text field with its existing internal
  Find behavior.

Title, Description, and Note input use the existing 500 ms edit debounce.
Continuous input within one debounce window creates one history activity.
Blur, dialog close, switching to another Note, and Escape flush pending edits
before closing. Global Find and every export path see the synchronized values.

The dialog's editable title and Description use the same safe interaction
boundaries as the existing Note textarea: MindMap hotkeys, Delete, directional
selection, and Canvas gestures are suppressed while those fields have focus.

## Data, history, and compatibility

- No new persisted fields are required in either release.
- Selection state, last pointer position, pending gestures, and color-cycle
  state remain transient.
- Node Rich Text continues to use the existing `txt` and `desc` HTML fields.
- Existing optional annotation and connector fields continue to normalize at
  load boundaries.
- JSON, Project ZIP, standalone HTML, PNG, IndexedDB backup, activity History,
  and structural History retain their V3.99 formats and behavior.
- `mindmap-project formatVersion` remains `1`; no one-way migration is added.
- User files outside the workspace remain read-only.

## Interface documentation

V4.00 updates the Info dialog's Advanced and Hotkeys sections with:

- The four directional selection shortcuts and their Shift-add variants.
- Ordinary marquee versus Alt+marquee behavior.
- `Alt+'` color 15/16 cycling.

V4.01 adds Group Line/Area resize and Shift-axis Area movement to the Advanced
section. V4.02 updates the Node Note and navigation explanations without removing
existing credits or `© 2026 Chetphanu Sutadharo`.

## Implementation sequence

1. Implement and verify V4.00 against the V3.99 baseline.
2. Ask the user to test directional/marquee selection and color shortcuts
   on the local `file://` page.
3. Update `HANDOFF.md`, commit, and push the verified V4.00 release.
4. Implement and verify V4.01 grouped geometry on that baseline, then ask the
   user to test it before updating `HANDOFF.md`, committing, and pushing.
5. Implement and verify V4.02 on the verified V4.01 baseline.
6. Ask the user to test navigation context, Floating Text creation, two-way
   Node metadata editing, Find, and Undo/Redo before final commit and push.

## Verification

Every release must:

- Edit `decoded/mindmap.html` and, where needed,
  `content/mindmap-info.html`; never edit generated `tools/mindmap.html`
  directly.
- Run `node build-tools.js`.
- Parse every inline JavaScript block in source and generated pages.
- Run `git diff --check`.
- Run the localhost browser harness with the exact 1,000-Node fixture and
  existing regression suite.
- Preserve performance and paint-throttle expectations from V3.99.

V4.00 automated checks cover:

- Replace and Shift-add directional selection from all four directions.
- Focus guards and unavailable-pointer behavior.
- Ordinary, Shift, Alt, and Shift+Alt marquee variants.
- Direct Alt-drag duplicate regression.
- Palette 15/16 cycling.

V4.01 automated checks cover:

- Parallel and mixed-orientation Line group resize, Snap, minimum length,
  cancel, and single-activity Undo/Redo.
- Area edge/corner group resize, minimum size, Snap, cancel, and
  single-activity Undo/Redo.
- Shift-click Area toggle versus Shift-drag axis lock with mixed selections.

V4.01 automated checks cover:

- One, multiple, duplicate-named, and unnamed overlapping Areas.
- Per-line Area colors, dynamic placement, replacement, and 4-second fade.
- Area context through connector navigation and Global Find.
- New Floating Text defaults without migration of existing text.
- Rich Text round-trip between Node and Note dialog.
- Live connector geometry after Node metadata reflow.
- Debounced history, close/Escape flush, Find, and all export paths.
