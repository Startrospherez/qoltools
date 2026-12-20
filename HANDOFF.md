# MindMap Handoff

Updated: 2026-12-20 (Asia/Bangkok)

## Current Baseline

- Repository: `Startrospherez/qoltools`
- Current MindMap build: **V4.11** (V4.08 Minimap `Alt+N`, V4.09 Note
  Internal Links `[[id|title]]` & live Backlinks, V4.10 Force-Directed Graph
  View `Alt+G`, and V4.11 Auto-Hide Google Sheets-style Multi-Tab Workspace
  `Alt+T`, with bottom-left corner tools beside zoom %), built from
  `decoded/mindmap.html` and automated-verified on 2026-12-20 (**212/212**
  checks passed across 22 suites on the 1,000-Node fixture) and user-verified
  on 2026-12-21. Preceded by user-verified **V4.07**
  (Spotlight / Focus Mode `Alt+Q`, commit `72b5bc7`), user-verified **V4.06**
  (Boundary Snap + `Shift` new-Area insertion, commit `f47b357`), user-verified
  **V4.05** (True Insert Space, commit `7065286`), user-verified **V4.04**
  (Portal Link, `Alt+C`, `Alt+Backspace`), user-verified **V4.03** (batch
  connector redraw + Node Note connection count), and tagged savepoint
  **`mindmap-v4.02`**.
- See the bottom of this file (`## V4.03`–`## V4.11`, and `## Later Roadmap`)
  for exact details.
- MindMap source of truth: `decoded/mindmap.html`; run `node build-tools.js` to
  regenerate `tools/mindmap.html` after source edits.
- `D:\202607162107.zip` is the user's current largest regular test map. It
  contains no images and is a suitable future baseline for graph stress tests.
- `test-fixtures/mindmap-ai-stress-1000.zip` is the deterministic, image-free
  1,000-node synthetic stress fixture. It is generated locally by
  `generate-mindmap-stress-fixture.py`, intentionally ignored by Git, and must
  not be mistaken for study data.

## Completed Recently

## V3.96: Background Areas and Floating Text Axis Lock (Automated and User Verified)

- `🟨 Area` creates faint, borderless rectangular Canvas annotations behind
  connectors, Lines, Floating Text, images, and Nodes. Outside Area mode they
  are pointer-transparent, so normal Node work, marquee, pan, and Canvas
  gestures continue through them.
- Area mode supports drag-create, selection, movement, edge/corner resize,
  palette colour, Grid Snap, Delete, Escape cancellation, Undo/Redo, Zoom to
  fit, local backup, JSON/Project ZIP, standalone HTML, and PNG output.
- `annotations.areas` is optional and normalized alongside Lines and Floating
  Text while `mindmap-project formatVersion` remains 1.
- Floating Text now supports `Shift` axis-lock during ordinary drag and
  `Alt+Shift` copy, including Grid Snap and one-step Undo/Redo.
- The user completed the requested local `file://` interaction checks and
  reported all V3.96 behavior working correctly.
- The regenerated V3.96 page passed inline JavaScript syntax validation,
  `git diff --check`, and the full localhost browser harness on 2026-07-24:
  1,000 regular Nodes, 975 connectors, all legacy checks, Area interaction and
  persistence, Floating Text axis-lock, and one-step history checks passed.

## V3.95: Scaled Labels, Line Hit Areas, and Alt-drag Copy (Automated and User Verified)

- Connector route labels now use normal Canvas units. At 100% they retain the
  prior appearance, while at every other zoom they scale together with their
  Nodes and retain Canvas-relative automatic docking gaps.
- Timeline Lines keep their 4px visual stroke but render a separate invisible
  20px non-scaling hit stroke, making selection and dragging easier without
  changing exports, persistence, or the visible divider.
- `Alt`+drag copies Node/image groups, Lines, and Floating Text. A copied
  Node/image group retains relative positions, reuses image assets, and
  recreates only connectors wholly within the copied group, including arrow
  modes and route labels. Each completed copy is one Undo/Redo activity.
- The direct-copy refinement permits `Alt`+drag on an unselected single Node,
  image, Line, or Text without a preparatory click. When a Node/image group is
  already selected, `Alt`+dragging an unselected Node or image adds it to the
  copied group. An `Alt`+click without a drag leaves data, history, and
  selection unchanged; Escape/blur restores the original selection.
- The `i` dialog documents both the direct `Alt`+drag shortcut and the
  Node/image group behavior.
- The localhost 1,000-Node browser harness passed all existing checks plus
  direct copy of each object type, expanded Node/image group copy, one-step
  Undo/Redo, and the no-drag safety case. The user verified all requested
  direct-copy cases on the local `file://` MindMap page successfully.

## V3.94: Mixed Node/Image Selection (Automated Verification Passed)

- Image selection now lives in the transient `selectedImageIds` set instead of
  only visible image DOM classes, so it remains correct when viewport culling
  removes and recreates image elements.
- `Shift`+click toggles an individual Node or image. A normal click on an
  unselected Object replaces the selection; normal click on an already
  selected Object preserves the whole mixed selection for dragging.
- Empty-canvas marquee now selects images and Nodes together; `Shift`+marquee
  adds to the existing mixed selection.
- Dragging a selected Node or selected image moves all selected Nodes and
  images by one shared Canvas-space delta. With Snap on, only the drag anchor
  is snapped, preserving all relative spacing. Connectors attached to moved
  Nodes still redraw incrementally.
- Image resize remains single-image only. The existing Shift/Ctrl resize
  modifiers are unchanged. Selection is not saved in JSON, ZIP, HTML,
  history, backups, or `formatVersion: 1` project data.
- One mixed move and one mixed Delete each form one Undo/Redo activity. Image
  deletion removes its transient selected ID.
- The localhost browser harness passed on the 1,000-Node fixture. It covered
  Shift+click, normal selection replacement/preservation, marquee and
  Shift+marquee, image culling/recreation, Node-anchor and image-anchor group
  drag, Snap geometry, connector redraw, group Undo/Redo, and mixed
  Node/image Delete Undo/Redo. Its displayed app version and new Project ZIP
  manifest version are `3.94`.
- **User verification passed (2026-07-18):** real-image mixed selection,
  group movement from both Object types, Snap, individual resize, and
  one-step Undo/Redo for mixed Delete all worked as intended.

- V3.72: center-based Grid Snap, 50% opacity while snapping drag, per-node
  plain-text Notes stored in history/backup/JSON/standalone HTML.
- V3.73: zoom percentage control; clicking the percentage resets to 100%, and
  `Alt+R` toggles Fit graph / exact restore; reorganized About dialog with
  help, hotkeys, credits, and copyright.

## V3.74: Image Project Foundation

- Added the locally vendored JSZip 3.10.1 dependency for offline `file://`
  ZIP support.
- `📤 Export` now creates one `.mindmap.zip` Project package. A no-image map
  contains only `manifest.json` and `mindmap.json`; legacy current images are
  stored once as original assets inside `images/original/` and rehydrated on
  import.
- `📥 Import` accepts both legacy JSON and Project ZIP and detects ZIP from its
  bytes plus `manifest.json`, not filename alone. It validates/reads the whole
  package before replacing the active map.
- **Phase 2 verified by the user:** originals and thumbnails are now
  stored outside history in IndexedDB. Canvas rendering is viewport-aware and
  only creates DOM thumbnail elements near the view. `🌄 ภาพ` suppresses that
  rendering without deleting data. `🖼️ IMG` inserts one or more files; drop
  insertion remains available. Image moves support Snap; resize supports
  Shift, Ctrl, and Shift+Ctrl; double-click opens full image with editable
  caption, source, and Note. `💾 HTML` embeds thumbnails while `📤 Export`
  preserves originals and thumbnails in the Project ZIP.
- Legacy JSON/HTML image data remains readable. It is migrated to managed
  assets when the first managed image is inserted or a Project ZIP is made.
- Find now searches title, description, and per-node Note in its `all` scope.
  Title/description hits receive temporary text highlighting. A Note hit
  instead reveals and highlights the node's `📝` button without leaking Note
  text onto the Canvas. The one shared `🔎` Note-search bar is permanently
  visible at the top-right of the Note dialog. Opening from global Find seeds
  it with the global query; it selects the first match and provides previous/
  next controls for additional matches. This UI is not duplicated per node.
- Browser automation cannot open the local `file://` page under current tool
  policy; static checks passed and the user verified interaction behavior.

## V3.75: Line Annotations (Verified)

- The final Shape slot now has `│`, which creates a vertical free Canvas
  divider at the visible center in blue (`C9`).
- The line is independent of node connectors. Drag its body to move it; drag
  either endpoint for free-angle resizing. Hold `Shift` to lock to horizontal
  or vertical, and turn on `🧲 Snap` to place positions on the 40px grid.
- Selecting a Line exposes endpoints and an `×` delete control. The colour
  palettes recolour the selected line; `Delete` removes it.
- Lines are part of Undo/Redo, local backup, imported JSON/Project ZIP,
  standalone HTML, PNG output, and Zoom to fit. The user tested this feature.

## V3.76: Floating Text (Verified)

- `T` creates a free timeline heading with a title and a smaller Description
  beneath it. It is independent of nodes and Lines while sharing annotation
  persistence.
- The Text can be moved with Snap, recoloured, font-sized with A+/A-, deleted,
  and re-entered for editing by clicking it twice quickly.
- It is included in Undo/Redo, backup, ZIP, HTML, PNG, and Zoom to fit. The
  user tested the feature successfully.

## V3.77: Directed Connectors (Verified)

- Node-to-node connectors now start and end at the bounding-box edge of each
  Node, so large Nodes no longer hide part of a connector. The existing `+`
  branch control is centred on the exposed connector segment.
- The compact control beside that `+` cycles each connector through no arrow,
  forward, reverse, and two-headed arrows. Existing maps remain plain lines.
- Arrow mode is preserved by history, autosave, JSON/ZIP, and standalone HTML;
  splits create plain replacement segments rather than copying arrow meaning.
- The user tested geometry, all arrow modes, and the existing interaction;
  everything passed.

## V3.78: Long-Connector Navigation (Superseded)

- Hover or select a visible Node with a connector whose opposite Node is fully
  outside the usable viewport. A compact direction button appears near the
  visible Node edge, pointing toward the remote Node.
- Clicking the button keeps the zoom percentage and centres the target Node.
  Partly visible targets and connections with both endpoints outside the view
  intentionally receive no button.
- The controls are temporary, grouped with perpendicular offsets for
  same-direction connectors, and are not persisted or exported.

## V3.79: Connector Route Labels (Implemented; refined and verified later)

- Replaces V3.78's circular jump controls with two persistent, horizontal
  route labels per connector: one label for each Node endpoint.
- Hover or select a Node to see every attached label. An empty endpoint shows
  `→ +`; click it to enter a relationship word or phrase. A populated label
  navigates to the opposite Node, double-click edits it, and drag repositions
  it along the edge-to-edge connector.
- Labels normally have no frame. A light interaction treatment appears only on
  hover, edit, or drag. Labels persist in history, backup, JSON/ZIP, HTML,
  and PNG; old connectors receive empty defaults.

## V3.80: Route Label Interaction Fix (Verified)

- Prevents redraws from destroying an active label editor, so text entry stays
  focused after mouse release.
- Empty and populated labels now share one interaction model: single-click
  navigates, double-click edits, and drag moves the normalized position.
- The label glyph now follows the physical connector direction from its owning
  Node, using all eight cardinal/diagonal arrow glyphs.

## V3.81: Adaptive Route Label Placement (Verified)

- New route labels are initially placed about 30 screen pixels from the edge
  of their owning Node instead of at a fixed percentage along the connector.
- On very short connectors, untouched labels render with opposite small
  perpendicular offsets, keeping their click targets distinct. Dragging either
  label removes this automatic offset and preserves the user's chosen
  normalized position.
- Existing saved labels retain their prior positions. The `autoPlacement`
  marker is included wherever connector route-label data is already preserved.

## V3.82: Connector-Control Clearance (Verified)

- Untouched automatic labels now begin 24px from a regular Node and 10px from
  a small junction Node. Automatic labels that used the previous revision are
  migrated once; manually positioned labels do not move.
- A regular-Node label receives a small perpendicular offset only when needed
  to clear that Node's `+` branch control.
- A middle `+` whose invisible hit halo would overlap a nearby Node `+` keeps
  its position and behavior, but uses a smaller halo so the Node `+` remains
  the easier click target.

## V3.83: Route Label Docking (Verified)

- Automatic route labels now resolve their near-Node position every time their
  connector is redrawn. Creating a short link and later dragging a Node far
  away therefore never leaves its labels in the middle of the connector.
- The regular-Node clearance and near-junction treatment remain in force while
  automatic; dragging a label still makes it manual and preserves its position.

## V3.84: Directional Labels and Junction Mini Tools (Verified)

- An automatic route label docked to a regular Node uses a directional anchor:
  a right-side label expands to the right, while a left-side label expands to
  the left. Its arrow stays nearest the Node, preventing newly typed text from
  covering the Node. Vertically connected labels choose stable opposite sides.
  A manually dragged label retains its existing centered, free placement.
- A junction now has no permanent delete control. Select its dark dot to show
  one compact mini toolbar in the least-occupied cardinal direction: green
  `+` is dragged to create a new branch (or clicked to create a Node); red `×`
  removes the junction using the existing reconnect-when-two-branches
  behavior. The toolbar is transient and excluded from exports.

## V3.85: Route-Label Proximity (Superseded by V3.86)

- Automatic labels at a regular Node now dock 14 screen pixels from its edge,
  instead of 24px. Junction-dot labels remain at 10px and manually moved
  labels retain their positions.

## V3.86: Centred Automatic Route Labels (Verified)

- Automatic route labels are now centred directly on their connector, matching
  the placement used after the user drags a label. The old perpendicular
  offsets for short links and nearby Node `+` controls are removed.
- Their centre moves along the connector by the label's measured size, keeping
  a visible 14px gap from a regular Node and 10px gap from a junction dot.
  Text that grows while editing is remeasured and moves farther along the
  connector as needed.
- The separate crowded hit-area protection for the middle `+` remains intact.

## V3.90: Direct Connector Gesture (Verified)

- The selected-point dot and its mini toolbar are superseded by one direct
  connector gesture: click/release creates the same default right-hand Node
  as a Node `+`; press/drag creates the Node at the release location.
- Both actions split the original connector with a real `n.j` junction, so
  new and existing junction dots share precisely the same 16px visual.
- `Alt + click` now cycles the selected connector's arrow mode. Arrow state
  survives a split across its two replacement segments; a new branch begins
  without an arrow. The Help and Hotkeys sections document this gesture.
- Cleanup removed all unreachable V3.87–V3.89 selected-point/mini-toolbar
  code. V3.90 retains only the direct gesture and no temporary connector UI.

## V3.91: Performance Foundation (Automated and User Verification Passed)

- The 1,000-Node synthetic fixture established the pre-change baseline on the
  user's machine: about eight seconds before a short Node drag became visible,
  and about three seconds for movement/text Undo or Redo. Direct connector
  branching and Find were immediate.
- Node drag now collects the connectors attached to the dragged selection once
  at pointer-down, batches pointer movement through `requestAnimationFrame`,
  and redraws only those connectors and route labels. A pending frame is
  flushed before history is saved on pointer-up.
- Undo/Redo retains the existing full snapshots, but topology-compatible states
  patch only changed Nodes and connector metadata in place. Structural changes
  automatically use the prior full rebuild path.
- Project ZIP/JSON fields and image storage remain compatible. New Project ZIP
  manifests now correctly report app version `3.91`; `formatVersion` remains 1.
- The background browser harness below now exercises the generated page over a
  loopback-only server, avoiding the automated browser restriction on local
  `file://` pages. Subjective feel during real work still belongs to the user.

## Background Browser Harness (Implemented and Verified)

- `tests/mindmap-test-server.js` is a read-only Node standard-library server.
  It binds only to `127.0.0.1`, defaults to port `8765`, rejects write methods,
  traversal, directories, and missing files, and sends `Cache-Control: no-store`.
- `tests/mindmap-browser-harness.html` loads the generated MindMap in a
  same-origin iframe and imports only
  `test-fixtures/mindmap-ai-stress-1000.zip`. It never imports the user's real
  `D:\202607162107.zip` automatically.
- Manual start command:
  `node tests/mindmap-test-server.js --port 8765`, then open
  `http://127.0.0.1:8765/tests/mindmap-browser-harness.html`. Add `?autorun=1`
  for an unattended run. Stop the terminal process with `Ctrl+C` afterward.
- The harness checks the exact 1,000 regular Nodes and 975 connectors, five
  drags plus attached connector redraws, movement/text Undo and Redo, a
  connector branch, and structural Undo and Redo. It keeps reports in the page
  only; it does not write benchmark results into the repository.
- First background run on 2026-07-17 passed all correctness assertions. Main
  timings: import 1376.8 ms, drag-visible median 15.9 ms, drag-commit median
  35.9 ms, movement Undo/Redo 29.2/33.2 ms, text Undo/Redo 34.9/31.7 ms,
  structural branch 32.2 ms, and structural Undo/Redo 1484.4/1416.5 ms.
  Structural history remains the known full-rebuild path and is the clearest
  remaining performance target.
- A later deeply hidden iframe run also passed every correctness assertion and
  correctly reported overall `PARTIAL`: rendered drag timing was unavailable
  because Chromium throttled the iframe. In that mode the harness skips waiting
  on hidden animation frames, reports handler timings separately, and never
  presents throttled values as normal foreground performance. It also dispatches
  the existing contenteditable blur event when a hidden iframe cannot receive
  programmatic focus, keeping the text history test on the real save path.
- The browser-control layer emitted one `MutationObserver.observe` console
  error while instrumenting the reloaded iframe. No `MutationObserver` exists
  in the MindMap or harness source, and all application assertions passed; this
  is recorded as browser-instrumentation noise rather than an application error.

## V3.92: Structural History Reconciliation (Automated Verification Passed)

- Undo/Redo continues to save complete `formatVersion: 1` snapshots, but a
  valid Node/Junction/connector topology change is now reconciled by stable IDs
  instead of rebuilding the whole Canvas. Unrelated Node and connector DOM
  objects remain intact.
- The reconciler removes obsolete graph elements, patches retained elements,
  creates only missing elements, restores exact connector IDs, and preserves
  arrow modes and both endpoint route labels. Image or annotation topology
  changes, imports, startup backup restoration, and unexpected reconciliation
  errors deliberately retain the safe full-rebuild path.
- History targets are validated before application. Duplicate or missing IDs,
  connector/Node ID collisions, and missing connector endpoints are rejected
  without advancing the history cursor.
- Node and connector construction now share helpers used by live creation,
  full rebuild, and structural reconciliation, reducing behavior drift between
  normal editing and history restoration.
- The background harness now also checks exact created IDs, arrow/route-label
  preservation, structural Undo/Redo identity retention, regular Node deletion,
  junction deletion, and their Undo/Redo cycles.
- Automated foreground-iframe run on 2026-07-18 passed every correctness check
  with 1,000 regular Nodes and 975 persisted connectors. Structural Undo/Redo
  measured 16.1/19.0 ms; deleted-Node Undo/Redo 17.5/11.9 ms; deleted-junction
  Undo/Redo 14.3/14.9 ms. Import was 1258.4 ms and remains a deliberate full
  rebuild. The known browser-instrumentation `MutationObserver.observe` noise
  appeared again; there is still no such observer in MindMap or harness code.
- Displayed version and Project ZIP manifest app version are now `3.92`;
  Project ZIP `formatVersion` remains 1. The user's local interaction test
  confirmed that structural Undo/Redo was fast, while revealing that one
  multi-selection Delete still produced one history step per Object; V3.93
  corrects that separate history-unit defect.

## V3.93: Activity-Based Batch Delete History (Automated and User Verified)

- One `Delete` keypress now creates one history entry for the complete selected
  Node/image activity. One Undo restores all affected Objects and connectors;
  one Redo removes the same result again.
- Separate Node, junction, or image `×` actions remain separate history
  activities. Connector cleanup and existing junction-healing order are
  unchanged.
- Node and image deletion now use internal mutation primitives. Public
  single-object deletion commits immediately, while the keyboard batch captures
  selected IDs first, performs every mutation, and commits once at the end.
- The new regression first reproduced the V3.92 failure: three selected regular
  Nodes were removed by one keypress, but the first Undo left the graph in the
  deleted state because intermediate and duplicate snapshots existed.
- After the fix, the complete browser suite passed all correctness checks for
  1,000 regular Nodes and 975 persisted connectors. It verified multi-regular
  deletion, regular-plus-junction deletion, exact one-step Undo/Redo, unrelated
  DOM identity, and two separate deletions remaining two separate activities.
- The final unattended run reported `PARTIAL` only because Chromium throttled
  background rendering; correctness remained fully passed. Raw batch
  Undo/Redo measured 18.7/7.7 ms in that run and is not treated as a universal
  performance limit.
- Visible and Project ZIP manifest app version are `3.93`; project
  `formatVersion` remains 1. The user verified the multi-Node batch on the local
  `file://` page and found it correct. Mixed Node/image selection could not be
  tested because the current UI does not yet support selecting multiple images;
  that is a separate future capability, not a V3.93 failure.

## V3.89: Direct-Drag Connector Point Tools (Superseded by V3.90)

- A selected connector point now separates a click from a drag: click/release
  opens the `+`, `—`, `×` toolbar; drag begins the pre-existing exact-point
  branch workflow and receives the first moved position immediately.
- Junction toolbar cleanup is scoped to junctions, so its normal refresh on
  mouse release no longer removes connector controls. Connector hit targets
  and their point now use a hand/drag cursor.

## V3.88: Two-Stage Anywhere Connector Tools (Superseded by V3.89)

- V3.87 confirmed that connector clicks create a temporary dark point, but
  exposed that the point was not acting as the familiar junction control.
- V3.88 makes the interaction explicitly two-stage: click a connector to
  place its dark point, then click that point to open `+`, `—`, and `×`.
  The dash cycles the connector arrow mode; the other commands retain the
  existing exact-point branch and connector-only delete behaviours.
- The selected point and its open/closed menu state remain temporary UI:
  clicking elsewhere, loading history, or deleting the connector clears both.

## V3.87: Anywhere Connector Tools (Superseded by V3.88)

- The old persistent middle `+` is replaced with an invisible wide connector
  hit target. Clicking anywhere on a connector shows a temporary dark point at
  that position and a mini toolbar.
- The toolbar's `+` splits/branches from that exact point, its arrow button
  cycles `— / → / ← / ↔`, and `×` removes only the selected connector. These
  temporary controls never enter saved/exported graph data.
- The former middle-control crowded hit halo is superseded by the new selected
  point and its mini toolbar; Node and junction controls keep their own
  existing interaction behaviour.

## User-Test Feedback: V3.73 Revision (Implemented and Verified)

### View control

1. Change `Alt+R` to a two-step toggle only:
   - first press: Zoom to Fit;
   - second press: restore the exact view from before Zoom to Fit.
   Manual pan or wheel zoom clears the stored view and starts a new Fit cycle.
2. At the lower-left, show only the zoom percentage as visually unstyled text
   (no visible button chrome).
3. That percentage remains clickable, but clicking it always resets zoom to
   **100% only**. It must not Fit or Restore.

### Alignment hotkeys

Apply only when the relevant node count is selected, matching current toolbar
behavior. These replace the old Alt+M Shader shortcut; Shader remains available
through its toolbar button.

| Shortcut | Action |
|---|---|
| Alt+U | Top Align |
| Alt+J | Center (horizontal row) Align |
| Alt+M | Bottom Align |
| Alt+I | Left Align |
| Alt+O | Center (vertical column) Align |
| Alt+P | Right Align |
| Alt+K | Horizontal Dist |
| Alt+L | Vertical Dist |

Update all toolbar tooltips and the Help/Hotkeys content to match.

### About / Info dialog

1. Retain the bottom-right `i` entry point; do not create a separate Hotkeys
   button.
2. Convert every content section to a collapsed `<details>`/`<summary>` toggle;
   every section starts closed.
3. Use emoji in every section heading and use button emoji/names consistently
   in the explanatory text. Make the information easy to scan.
4. Replace wording `ล้อเมาส์` with `เมาส์กลาง`.
5. Use this information architecture and friendly Thai copy:
   - `📖 วิธีใช้งาน` — introductory section placed before all others.
   - `🧩 ใช้งานยังไง?` — creating/editing/selecting/dragging/connecting nodes.
   - `🧭 ทำยังไง?` — navigation, zoom, `▦ Grid`, `🧲 Snap`, and alignment.
   - `✨ นอกจาก node ที่เห็นแล้วมีอะไรอีก?` — explain that images can be
     dropped onto the canvas and that each node has a `📝` note space.
   - `⌨️ Hotkeys` — complete current list, including the revised keys above.
   - `🤝 การแบ่งปัน (เครดิต)` — existing credits and external links, restyled
     to match the other sections (no special blue name treatment).
6. Keep `© 2026 Chetphanu Sutadharo` in the Info dialog.

### Editable Info content

The editable source is now `content/mindmap-info.html`. `build-tools.js`
injects it at a stable marker while generating `tools/mindmap.html`; the
generated page and saved standalone HTML therefore stay self-contained.

## View / Canvas Refinements (Implemented and Verified)

1. The former `Sepia` and `Dark` controls are now one `Theme` button. Each
   press cycles: **Sepia → Dark → Sepia with Dark Canvas → Sepia**.
   - `Dark` retains the original full dark theme.
   - `Sepia with Dark Canvas` keeps the normal Sepia UI, nodes, and dialogs,
     while making only the working canvas black. This state does not persist
     when a map is newly opened.
2. The node `📝` button now uses its light accent colour normally and changes
   to blue on hover.
3. `Alt+R` keeps the original exact return when the view has not moved after
   Fit. If the user pans after Fit, the next `Alt+R` restores the pre-Fit zoom
   percentage around the current mouse position instead. Wheel zoom still
   starts a fresh Fit/return cycle.

## V3.74 Image Workflow (Completed)

- `🖼️ IMG` is beside `🔎 Find`; it opens an image-only picker and inserts at
  the visible canvas center. Drag-and-drop remains supported.
- Resize handle modifiers are complete: none = free resize; `Shift` = preserve
  aspect ratio; `Ctrl` = retain original image center; `Shift` + `Ctrl` = both.

## Later Roadmap (Not Implemented)

1. GitHub release practice: repository currently has only tag `v0.9`. When a
   MindMap release is ready to publish, propose a tag such as
   `mindmap-v3.73` and a GitHub Release; do not create/push one without user
   authorization.

## Verification Expectations

- Run inline JavaScript syntax check and `node build-tools.js`.
- Run `git diff --check`.
- Local `file://` page navigation was previously blocked by automated browser
  policy, so ask the user to refresh and perform final interaction checks.

## V3.97–V3.99 Implementation (Automated and User Verified)

- V3.97 replaces the separate selection paths with one transient Selection
  Registry for Node, image, Timeline Line, Floating Text, and Area. Marquee,
  Shift-toggle, mixed drag/Snap, Align/Dist, batch Delete, Undo/Redo, primary
  handles, and Alt-drag Area copy now use that shared selection state.
- V3.98 adds optional `name`, `description`, `note`, and `fontSize` fields to
  Area without changing `mindmap-project formatVersion: 1`. Area labels and
  `📝` render at the lower-left; the shared Note dialog and Global Find support
  Area metadata. Area Find centers the lower-left label/Note corner, and Node
  navigation reports every overlapping named Area.
- V3.99 adds connector `solid`, `dotted`, and `dashed` styles. Alt+left-click
  still cycles arrow direction; Alt+middle-click cycles line style while plain
  middle drag remains Canvas pan. Split/copy/history/import/export normalize
  and preserve both arrow and style, with missing style treated as `solid`.
- Board colors now persist as explicit Normal or Highlight palette families;
  pressing `🎨` changes only the family used for the next color operation.
  Legacy `var(--cN)` values migrate to the same-numbered Normal family.
- A+/A− works across selected Node, Floating Text, and Area labels. A press
  changes one level; after 400 ms it repeats every 100 ms, and the whole hold
  is one history activity.
- Toolbar Shape rows, complete toolbar hiding, Sepia with Dark Canvas outer
  viewport, and the six-section default-closed Info/Hotkeys content were
  updated as approved. Credits and `© 2026 Chetphanu Sutadharo` remain.
- Automated verification on 2026-07-24 passed with MindMap V3.99 using the
  browser harness fixture of exactly 1,000 regular Nodes and 975 connectors.
  It covered all V3.97–V3.99 paths plus the existing regression suite, with no
  paint fallbacks or throttled paints. The generated `tools/mindmap.html`,
  source page, and harness also pass inline JavaScript parsing and
  `git diff --check`.
- User interaction verification on the local `file://` page passed on
  2026-07-24 for the complete approved V3.97–V3.99 plan.

## Approved V4.00–V4.02 Micro-release Design

- The approved design is recorded in
  `docs/superpowers/specs/2026-07-24-mindmap-v4-00-v4-02-design.md`.
- V4.00 adds four mouse-relative directional selection shortcuts, removes
  Timeline Lines from ordinary marquee while retaining them in Alt+marquee,
  and cycles border colors 15/16 with `Alt+'`.
- V4.01 resizes selected Lines or Areas as groups and adds Shift-axis Area
  movement.
- V4.02 replaces the framed Area navigation toast with 40 px borderless,
  per-Area colored lines that fade after 4 seconds; changes new Floating Text
  defaults to `หัวข้อ` / `คำอธิบาย...`; and makes Node title and Description
  editable as synchronized Rich Text inside the Node Note dialog.
- Area insert-space behavior and structural Area/Timeline-Line coupling are
  intentionally deferred. Areas and Timeline Lines remain independent objects.
- Implement and user-verify each micro-release before starting the next. Preserve
  `mindmap-project formatVersion: 1`.

## V4.00 Directional Selection (Automated and User Verified)

- `Alt+;`, `Alt+,`, `Alt+.`, and `Alt+/` select Node/image/Floating Text above,
  left, below, or right of the most recent Canvas pointer. Adding Shift keeps
  the prior selection.
- Ordinary marquee no longer captures Timeline Lines. Alt+marquee from empty
  Canvas includes intersecting Timeline Lines; direct Alt-drag on an Object
  still duplicates it.
- `Alt+'` now cycles border colors 15 and 16. Color 15 remains available by
  clicking its palette control.
- MindMap now displays V4.00 and Project ZIP manifests report app version
  `4.00`; project `formatVersion` remains 1.
- Source/generated/harness inline JavaScript parsing and `git diff --check`
  pass. The full localhost harness passed every correctness check with exactly
  1,000 regular Nodes and 975 connectors, including all V4.00 keyboard and
  marquee paths. One background paint was throttled, so its timing status was
  `PARTIAL`; no correctness check failed.
- User interaction verification on the local page passed on 2026-07-26.

## V4.01 Group Geometry (Automated and User Verified)

- Dragging either endpoint of the primary selected Timeline Line applies the
  same endpoint delta to every selected Timeline Line. Snap follows the primary
  endpoint, mixed-orientation Lines are supported, and the shared delta is
  constrained so no Line becomes shorter than 24 Canvas pixels.
- Dragging an edge or corner handle of the primary selected Area applies the
  same named-edge delta to every selected Area. Snap follows the primary Area,
  opposite edges stay anchored, and the common delta preserves the existing
  40 px minimum width and height for every Area.
- Shift+dragging an Area locks movement to the dominant axis and moves the
  complete mixed selection by one shared delta. A Shift press released before
  the drag threshold remains a selection toggle.
- Each completed group resize or Area move is one Undo/Redo activity. Escape
  and window blur restore the complete pre-gesture geometry.
- MindMap now displays V4.01 and Project ZIP manifests report app version
  `4.01`; project `formatVersion` remains 1.
- Source/generated/harness inline JavaScript parsing and `git diff --check`
  pass. The full localhost harness passed every correctness check with exactly
  1,000 regular Nodes and 975 connectors, including mixed-orientation Line
  group resize, Area group resize, Shift-toggle threshold, Shift-axis mixed
  movement, and one-activity Undo/Redo. The run reported `PASS` with zero
  paint fallbacks and zero throttled paints.
- User interaction verification on the local page passed on 2026-07-26.

## V4.02 Navigation Context and Editable Metadata (Automated and User Verified)

- Node navigation replaces the framed Area pill with one borderless 40 px line
  per distinct overlapping Area name without a text shadow. It is placed
  between the target Node and the lower navigation toast when space permits,
  and fades after 4 seconds.
- Newly created Floating Text now starts with `หัวข้อ` and `คำอธิบาย...`;
  existing Floating Text remains unchanged.
- The Node Note dialog exposes Rich Text title and Description fields. Input is
  synchronized immediately to the Node, connected geometry is updated through
  a targeted animation frame, and title/Description/Note edits share the
  existing 500 ms history debounce.
- MindMap hotkeys and Canvas actions remain suppressed while a Node or Area
  Note dialog is open. No persisted fields or project migration are added.
- MindMap now displays V4.02 and Project ZIP manifests report app version
  `4.02`; project `formatVersion` remains 1.
- Source/generated/harness inline JavaScript parsing and `git diff --check`
  pass. The full localhost harness completed with exactly 1,000 regular Nodes
  and 975 connectors and no correctness failures. V4.02 checks cover distinct
  colored Area lines, dynamic placement, four-second fade, Floating Text
  defaults, immediate Rich Text synchronization, targeted connector updates,
  shared debounced history, hotkey suppression, blur flush, reopen, Undo/Redo,
  and Help content.
- After user review, Area context text was increased from 28 px to 40 px and
  its text shadow was removed. Line height and collision spacing were tightened
  so two Area-name lines still fit between the navigated Node and navigation
  toast at the standard test viewport.
- The final automated run reported `PASS` with zero correctness failures, zero
  paint fallbacks, and zero throttled paints.
- User interaction verification on the local page passed on 2026-07-26 after
  the final 40 px/no-shadow Area context adjustment.

## V4.03 Batch Connector Redraw and Node Connection Count (Automated and User Verified)

- Eliminated layout thrashing in bulk connector redraws (`updateLinesBatched`)
  by caching endpoint bounds once before SVG/DOM writes. Full 1,000-Node import
  dropped from ~2,800 ms to ~231–354 ms.
- Evaluated physical box Hub Scaling (God-Node balloon expansion) on the user's
  real fixed-position Timeline map and confirmed it collides with densely placed
  neighbors (~150–220 px spacing). Per user decision, removed canvas box scaling
  and kept the connection count cleanly inside the Node Note (`📝`) dialog as
  `🔗 เชื่อมโยง N Node` (counting unique connected regular Nodes through any
  chain of junctions).
- User verification passed on the real map (`25691020_2317_เพิ่มสตอรี่จูฬปันถกะ.zip`).
  Noted for future consideration: when a single Node summarizes a group (or a
  junction links to a summary Node rather than individual Nodes), the count
  naturally reflects graph Node count rather than semantic people inside text.
- Deferred a separate Obsidian-style force-directed Graph View overlay to the
  later roadmap so the main fixed-position Canvas stays uncluttered.
- No new persisted fields or migrations are added; `formatVersion` remains 1,
  displayed app version and Project ZIP manifest app version are `4.03`.
- Source/generated/harness inline JavaScript parsing and `git diff --check`
  pass. The full 14-suite localhost browser harness passed all **172 / 172**
  correctness checks (`0 FAIL`, `0 paintFallbacks`; background tab throttling
  only affected rendered timing status `PARTIAL`).
- Next planned micro-releases: **V4.04 Portal Link (ประตูมิติ + Connect by
  Search)** and **V4.05 True Insert Space**.

## V4.04 Portal Link, Connect by Search, and Jump Back (Automated and User Verified)

- Added a fourth connector style `portal` (`solid → dotted → dashed → portal`
  via `Alt` + middle-click on a connector or portal stub/circle).
- A Portal Link hides the long cross-canvas SVG line and renders a minimal short
  stub line ending in a bare 20 px hollow circle (`○`) at both endpoint Nodes
  (no static text clutter and no hover delete button that could interfere with
  jumping).
- Hovering or selecting either endpoint Node (or hovering `○`) reveals the
  existing floating directional route label (`↖ ชื่อความสัมพันธ์` / `→ +`) on
  the short stub, with full single-click jump, double-click edit, and drag
  repositioning.
- Dragging `○` repositions it freely around its Node (persisted as optional
  Node-relative `portalOffsets: { n1, n2 }` on the connector while preserving
  `mindmap-project formatVersion: 1`; dragging the parent Node moves its portal
  circle with it).
- Right-clicking `○` (or its stub) opens a minimal two-item context menu:
  `— เปลี่ยนเป็นเส้นปกติ` (convert back to `solid`) and `× ลบประตูมิติ`
  (delete connector from both ends), each as one Undo/Redo activity.
- Added **`Alt+C`** Connect by Search modal (`#portal-connect-ui`) when one
  regular Node is selected: searches all other regular Nodes by title,
  description, or overlapping Area name, and either creates a new Portal Link or
  converts an existing connector between the two Nodes to `portal`.
- Added silent **`Alt+Backspace`** Jump Back navigation (`navJumpHistory`, max
  30 views) to restore pre-jump camera positions after hopping across portals,
  route labels, or Find results.
- Displayed app version and Project ZIP manifest app version are `4.04`;
  `formatVersion` remains `1`.
- Source/generated/harness inline JavaScript parsing and `git diff --check`
  pass. The full 15-suite localhost browser harness passed **181 / 181** checks
  (`0 FAIL`, `0 paintFallbacks`).

## V4.05 True Insert Space (Automated and User Verified)

- Added **True Insert Space** mode (`↔️ แหวกพื้นที่` button in Align block row 3
  and hotkey `Alt+X`), mutually exclusive with Area mode (`🟨 Area`) while
  preserving middle/right-click pan and wheel zoom.
- Left-dragging anywhere on Canvas auto-detects horizontal (`↔`) or vertical
  (`↕`) axis dynamically from pointer delta, showing live dashed split/leading
  guide lines, a shaded insert/collapse band (blue for insert, red for
  collapse), and a floating pixel delta badge.
- Applies exact flush-column boundary rules across all 5 object types from an
  immutable pre-drag snapshot (zero drift on axis switch or cancel):
  - **Areas:** straddling Areas (`x < splitX < x + w` or `y < splitY < y + h`)
    stretch/shrink cleanly (clamped to `>= 40 px`), past-split Areas shift,
    and anchored Areas stay fixed so adjacent era columns remain 100% flush.
  - **Timeline Lines:** endpoints on or past the split line shift by the shared
    clamped delta; straddling Lines stretch/shrink without inversion (clamped
    to `>= 24 px` length).
  - **Nodes, Images, and Floating Texts:** items with `left >= splitX` (or
    `top >= splitY`) shift by the shared delta; attached connectors and
    Node-relative Portal Links redraw in a single `updateLinesBatched` pass.
- Supports 40 px `🧲 Snap`, `Escape` / window-blur drag cancel (zero history),
  second `Escape` to exit Insert Space mode, and **one Undo/Redo activity**
  across all 5 object types.
- Fixed a pre-existing `Escape` key handler bug where CSS-hidden modals
  (`#about-ui`, `#portal-context-menu`, `#portal-connect-ui`) had empty inline
  `style.display` and swallowed the first `Escape` keypress before reaching
  Area/Insert Space mode exit.
- Displayed app version and Project ZIP manifest app version are `4.05`;
  `formatVersion` remains `1`.
- Verification on 2026-12-20: inline JavaScript parsing and `git diff --check`
  pass; full 16-suite localhost browser harness passed **189 / 189**
  correctness checks (`0 FAIL`, `0 paintFallbacks`, 0 console errors; headless
  background tab throttling only affected rendered timing status `PARTIAL`).

## V4.06 Insert Space Area Boundary Snap and Shift New-Area Insertion (Automated and User Verified)

- Added **Area Boundary Snap** inside `↔️ แหวกพื้นที่` (`Alt+X`) mode:
  hovering within 12 screen pixels of any Area edge or flush seam between two
  adjacent Areas highlights the exact boundary line in amber and shows a live
  tooltip (`┃ รอยต่อ Area • ลาก=เปิดช่อง • Shift+ลาก=แทรก Area ใหม่`).
- **Plain drag from a snapped boundary** locks `splitX` / `splitY` to the exact
  edge (`0.5 px` tolerance) and opens a clean blank gap between adjacent Areas
  without stretching either neighbor.
- **`Shift` + positive drag (`>= 40 px`) from a snapped boundary** (or pressing/
  releasing `Shift` mid-drag) shows a live dashed preview rectangle of the new
  Area plus dashed preview of any duplicated seam divider line. On release:
  - Inserts a flush new Area spanning the exact opened gap and inheriting the
    reference Area's perpendicular span (`y, h` for columns or `x, w` for rows)
    and opacity/font size, with a distinct non-clashing color from the active
    Normal/Highlight palette family.
  - Automatically duplicates any aligned Timeline Line (`│ Line`) sitting on
    that seam so both sides of the newly inserted Area have matching dividers.
  - Works between any two adjacent Areas as well as on outer edges (e.g.,
    appending after the last column even when no existing objects shift).
  - Commits the entire shift + new Area + duplicate divider Line as **one
    Undo/Redo activity**.
- Displayed app version and Project ZIP manifest app version are `4.06`;
  `formatVersion` remains `1`.
- Verification on 2026-12-20: inline JavaScript parsing and `git diff --check`
  pass; full 17-suite localhost browser harness passed **196 / 196**
  correctness checks (`0 FAIL`, `0 paintFallbacks`, 0 console errors; headless
  background tab throttling only affected rendered timing status `PARTIAL`).

## V4.07 Spotlight / Focus Mode (Automated and User Verified)

- Added **Spotlight / Focus Mode** (`🔦 Focus` button beside `🕶️ Shader` in
  Block 3 and hotkey `Alt+Q`) with zero extra toolbar width and zero schema
  changes (`formatVersion` remains `1`).
- Computes the lit subgraph using a 0-1 BFS through `.j` junction chains (with
  dangling boundary-junction pruning), supporting three depths via a compact
  glassmorphic floating bar (`#focus-mode-bar`): **`1 ขั้น`** (default),
  **`2 ขั้น`**, and **`ทั้งสาย`** (full connected component), displaying live
  regular-Node count (`🔦 โหมดโฟกัส (N Node)`).
- Dims unrelated Nodes, connectors, Portal Links, images, Floating Texts, and
  Timeline Lines while keeping focused Nodes, connectors, and Portal Link
  stubs/circles vivid (and preserving soft Area context labels).
- Dynamically shifts the spotlight whenever another Node is clicked/selected;
  retains anchor on empty-canvas click; refreshes automatically on Undo/Redo or
  edits; exits cleanly via `Esc`, `Alt+Q`, or `× ออก`, and is stripped from
  standalone HTML exports.
- Displayed app version and Project ZIP manifest app version are `4.07`.
- Verification on 2026-12-20: inline JavaScript parsing and `git diff --check`
  pass; full 18-suite localhost browser harness passed **201 / 201**
  correctness checks (`0 FAIL`, `0 paintFallbacks`, 0 console errors; headless
  background tab throttling only affected rendered timing status `PARTIAL`).

## V4.08–V4.11 Minimap, Note Links/Backlinks, Graph View, and Auto-Hide Multi-Tab (Automated and User Verified)

- **V4.08 — Minimap (`Alt+N` / bottom-left `🗺️` beside zoom %):**
  - Starts hidden by default to keep the Canvas completely uncluttered.
  - Renders a rAF-coalesced overview canvas showing colored Area blocks,
    Timeline Lines, non-portal connectors, Nodes, and the live blue Viewport
    frame; adapts live to Sepia, Dark, and Sepia-with-Dark-Canvas themes.
  - Clicking or dragging anywhere on the Minimap pans the Canvas smoothly.
- **V4.09 — Internal Links & Backlinks in Node Note (`📝`):**
  - Added `🔗 ลิงก์ไป Node` button inside the Node Note header (keeping
    `#node-note-meta` exact connection count text untouched) and `[[` typing
    trigger to open an inline searchable Node picker.
  - Inserts human-readable plain-text tokens `[[nodeId|title]]` inside the
    existing `node.dataset.note` field (`formatVersion` stays `1`).
  - Displays an auto-hiding footer panel (`#node-note-links-panel`) with
    clickable **Outgoing Links** and live **Backlinks** (`↩️ ถูกอ้างถึงโดย (N)`).
    Clicking any chip saves/closes the Note, pushes `navJumpHistory` (so
    `Alt+Backspace` jumps back), centers the target Node, and shows its Area
    context.
- **V4.10 — Force-Directed Graph View Overlay (`Alt+G` / bottom-left `🕸️`):**
  - Fullscreen read-only overlay rendering every regular Node (sized by true
    junction-collapsed connection degree to spotlight God Nodes) and edges
    (with toggleable Portal Link inclusion, dashed styling).
  - Uses sampled Coulomb repulsion when `N > 320` so 1,000+ Node maps remain
    responsive, with pan/zoom, individual node drag (read-only), search filter,
    hover neighbor highlight + tooltip, and click-to-jump directly to the
    Node's exact pinned Canvas coordinates without moving anything on the real
    map.
- **V4.11 — Auto-Hide Multi-Tab Workspace (`Alt+T` / bottom-left `📑`):**
  - Upgraded IndexedDB `projectStore` from v1 to v2 adding a `'sheets'` store
    (preserving `'projects'`, `'graphs'`, `'assets'`, `'thumbnails'`, and
    `mm_workspace_backup` compatibility).
  - **Auto-hide design:** `#tab-bar` stays completely hidden (`display: none`)
    when only 1 tab exists; adding a 2nd tab reveals a Google Sheets-style
    bottom tab bar (shifting bottom-left/right floating controls up cleanly),
    supporting tab switching (preserving per-tab camera & Undo history),
    double-click rename, and close — and **auto-hides `#tab-bar` again** as
    soon as tabs return to 1.
  - Restores multi-tab workspaces automatically on pristine app startup while
    leaving exported standalone `.html` files untouched.
- Displayed app version and Project ZIP manifest app version are `4.11`;
  `formatVersion` remains `1`.
- Verification on 2026-12-20: inline JavaScript parsing and `git diff --check`
  pass; full 22-suite localhost browser harness passed **212 / 212**
  correctness checks (`0 FAIL`, `0 paintFallbacks`, 0 console errors; headless
  background tab throttling only affected rendered timing status `PARTIAL`).

## Later Roadmap

1. Optional **Offline `html2canvas`** vendor bundle (`assets/vendor/`) so PNG
   capture works 100% offline without CDN.
2. Optional **Markdown / Outline Import & Export** and **Presentation / Tour
   Mode** (`← / →` frame walkthrough).
3. Optional semantic/group counting refinements for the `📝` Note connection
   count if needed later.
