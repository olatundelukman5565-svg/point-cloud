# Potree Measurement Tool — Freehand / Horizontal / Vertical

This is a drop-in replacement for the existing `viewer_template.html` in the
buyer's Potree project (`resources/page_template/viewer_template.html` in
the PotreeConverter distribution). Nothing else in the project changes:
copy this file over the existing one — the `./libs/...` paths, the
`<!-- INCLUDE POINTCLOUD -->` placeholder, and every other file stay exactly
where they are.

## What changed

The single `Measure` button now opens a small mode picker (styled to match
the existing bottom toolbar) with three measurement modes:

| Mode | Color | Constraint |
|---|---|---|
| Freehand | red | none — identical to the original 2-point measurement |
| Horizontal | blue | endpoint Z is locked to the start point's Z (X/Y free) |
| Vertical | green | endpoint X/Y are locked to the start point's X/Y (Z free) |

Clicking a mode starts a normal Potree measurement insertion
(`viewer.measuringTool.startInsertion(...)`, `maxMarkers:2`, same as
before). The workflow is unchanged: click the start point, move the mouse,
click the end point.

## How the 3D constraint works

This does **not** reimplement Potree's measurement/dragging logic, and does
**not** just draw a line that looks horizontal or vertical. It hooks into
Potree's own mechanism:

- Potree's `Measure.addMarker()` already wires a `drag` listener on every
  marker's sphere that sets the marker's position to the raw point-cloud
  intersection under the mouse (`measure.setPosition(index, intersection)`).
- For Horizontal/Vertical mode, an **additional** `drag` listener is
  attached to the second marker's sphere (via the `marker_added` event).
  Because event listeners fire in registration order, this listener always
  runs immediately after Potree's own one, so it reads the just-set raw
  position and overwrites it — through the same public `measure.setPosition()`
  API Potree itself uses — with the constrained coordinate:
  - Horizontal: `endpoint.z = startPoint.z` (X/Y untouched)
  - Vertical: `endpoint.x = startPoint.x; endpoint.y = startPoint.y` (Z untouched)

The stored measurement point — and therefore the distance calculation and
the exported/serialized measurement — always contains the constrained
coordinates. There is no separate "visual only" line.

The start point (first click) is never constrained in any mode: it's the
freely chosen reference the second point is measured against.

## Visual guide while dragging

The constraint above is applied to the real coordinates the whole time, but
without any on-screen reference there was no way to *see* where "level" or
"straight up" actually was while moving the mouse — the endpoint would
always end up correct, but it felt like guesswork getting there. Once the
start point is placed, Horizontal and Vertical modes now also draw a light
dotted guide from it:

- **Horizontal:** a dotted ring lying flat at the start point's elevation,
  centered on it — aim the cursor at the ring instead of guessing where
  level is.
- **Vertical:** a dotted line running straight up and down through the
  start point.

The guide is built from plain sphere "dots" (reusing the same Mesh/geometry
Potree already creates for real marker spheres, via an existing sphere's own
`.constructor`) rather than lines, so it doesn't need any three.js classes
that Potree's bundle doesn't actually export. It's removed as soon as the
measurement finishes or is cancelled (e.g. switching to Section Box
mid-drag), and never shows for Freehand mode.

## Per-item delete ("x") buttons

Every measurement and every Section Box now has a small floating "×"
button that follows it on screen (positioned just above the distance
label for a measurement, or above the box). Clicking it removes just
that one item via Potree's own `viewer.scene.removeMeasurement()` /
`removeVolume()` - no "clear all" button, no page refresh needed. This
also covers stray/abandoned items (e.g. a measurement left over from
switching tools mid-placement), since it's wired to the scene's own
`measurement_added` / `volume_added` events and also sweeps whatever
already exists in the scene at page load.

The buttons are plain HTML elements (not part of the 3D scene) whose
screen position is recomputed every frame from the object's 3D anchor;
they hide automatically when that anchor is behind the camera or
off-screen.

## Coloring

Potree re-applies `measure.color` to every sphere/edge material on every
render frame (`Measure.update()`), so setting `measure.color` once per mode
is enough for the geometry to stay the correct color for the life of the
measurement. Existing measurement/label rendering, the distance-unit system,
and the Section Box tool are untouched.

## Other fixes made in scope

- `refreshMeasurementLabels()` checked `viewer.measuringTool.measurements`,
  which does not exist on `MeasuringTool` (the real array is
  `viewer.scene.measurements`). This silently no-oped the custom
  meters/inches label formatting for *all* measurements, old and new.
  Fixed to reference `viewer.scene.measurements`, restoring the
  `formatMeasurementDistance()` / `setMeasurementUnit()` behavior described
  in the project brief.
- The Measure button's `active` class was being added *before*
  `startInsertion()`, which internally re-dispatches `cancel_insertions`
  and immediately strips that class again. Reordered so `active` is applied
  after insertion actually starts, and a `drop` listener on the final
  marker now clears it again once the measurement is completed (previously
  nothing ever cleared it for a 2-point measurement, since Potree does not
  dispatch `insertion_finished` in this build).
- **The Horizontal/Vertical constraint only applied to the second marker.**
  `startInsertion()` creates marker 0 and fires its `marker_added` event
  *synchronously, before returning* - i.e. before the code wiring the
  constraint even runs. Listening for `marker_added` alone therefore always
  missed marker 0, so only the second point ever got constrained; dragging
  the first point back afterward moved it completely freely and could break
  an already-correct measurement. Fixed by wiring marker 0's already-created
  sphere directly, and using `marker_added` only for every marker after
  that. The constraint is now genuinely bidirectional: whichever marker you
  drag - during initial placement or when re-editing a finished measurement
  later - is constrained against whichever other marker you're *not*
  currently dragging, using its current position as the anchor.
- **Measurement markers became unclickable once a Section Box existed.**
  This is a pre-existing bug in Potree itself, not something introduced by
  this change: `BoxVolume.raycast()` always tests against its own solid box
  mesh, even when that mesh is invisible - which it always is once the
  Section Box is in clip mode (`this.box.visible = false`). An invisible,
  active Section Box was therefore still intercepting clicks/drags aimed at
  anything inside or behind it, including measurement spheres.

  The first fix attempt made `BoxVolume.raycast()` skip itself entirely
  while invisible - too broad: the box can only ever be *selected* (which
  is what makes its scale/move handles from `TransformationTool` appear) by
  first being successfully hit by a raycast, so that also made the box
  impossible to select or scale once in clip mode, i.e. always. That
  regression was reported back and is fixed here.

  The actual fix instead patches `InputHandler.getHoveredElements()` (used
  for hover and for the click/drag target immediately after) to reorder its
  results: if the same click hits both a measurement-tool object (a marker
  sphere or an aiming-guide dot) and a `BoxVolume`, the measurement object
  is moved to the front so it wins. Every other click - including directly
  on the box body when nothing else is there - is unaffected, so
  selecting/dragging/scaling the box works exactly as before; only a click
  that would otherwise hit *both* now prefers the measurement marker.

- **Second marker didn't follow the mouse after the first click - had to
  click-and-hold directly on the dot to move it.** This is also a
  pre-existing Potree bug, reproducible by calling `startInsertion()`
  directly with no customization at all. `MeasuringTool`'s internal
  `insertionCallback` (which adds the next marker and starts dragging it)
  is registered on the render canvas with `useCapture: true`, while
  `InputHandler.onMouseUp` (which unconditionally clears the active drag)
  is registered on the *same element* without capture. Capture-flagged
  listeners fire before non-capture ones even on the exact same target, so
  on every click, `onMouseUp` fires *after* `insertionCallback` and wipes
  out the drag state it just set up, in that same click - the new marker
  is left not actually following anything. Fixed by re-asserting the drag
  one macrotask later (`setTimeout(..., 0)`), which runs only once the
  entire synchronous mouseup dispatch - capture and bubble listeners alike -
  has finished, so it's the last write and it sticks. Now: click the start
  point, move the mouse with no button held, click the end point - no
  re-grabbing the dot needed, for all three modes.

These fixes are local to the measurement/label code path and two runtime
patches scoped specifically to the invisible-box raycast bug and the
drag-clearing race; nothing about Section Box's own behavior, navigation,
point-cloud loading, or settings was otherwise touched.

## Testing performed

No LAS/point-cloud data was provided in this task, so full raycasting
end-to-end could not be exercised. What was verified, using the actual
`potree.js` bundle from the supplied `PotreeConverter.zip` in a headless
browser:

- Page loads with no console errors; viewer, `measuringTool`, and
  `volumeTool` all initialize.
- Measure button opens/closes the mode menu; clicking outside closes it.
- Section Box still starts and sets `ClipTask.SHOW_INSIDE`.
- Settings panel, point budget/size sliders, background, camera mode
  (perspective/orthographic), and EN/FR language toggle all still work.
- Freehand: an unconstrained raw point round-trips unchanged.
- Horizontal: using the brief's own worked example,
  `P1=(10.25, 20.50, 5.75)` with raw `(18.40, 27.20, 9.10)` produces
  `P2=(18.40, 27.20, 5.75)` — Z pinned to P1, X/Y free — confirmed live
  across multiple simulated mouse positions.
- Vertical: `P1=(10.25, 20.50, 5.75)` with raw `(18.40, 27.20, 12.30)`
  produces `P2=(10.25, 20.50, 12.30)` — X/Y pinned to P1, Z free.
- Sphere/edge/`measure.color` all report the correct mode color
  (`#ff3232` / `#2f6fff` / `#22b14c`).
- The Measure button activates on insertion start and deactivates when the
  second marker is dropped.
- Distance label reads correctly through the existing
  `formatMeasurementDistance()` (e.g. `5.000 m` for a 3-4-5 triangle).
