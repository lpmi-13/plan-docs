# Angle Drag — Static Web App Plan

## 1. Product idea

Angle Drag is a small, single-screen geometry playground. It opens on a regular, filled triangle. A count in the upper-left reads **3 points**, and the three interior angles read **60°**. The learner can drag any vertex and see every affected angle change immediately. **Add point** turns the shape into a regular square through a visible transition; **Remove point** takes it back toward a regular triangle. The same pattern works for larger polygons.

The app should feel like Addblocks and Percent Wheel: one focused visual, generous whitespace, restrained controls, a light pastel palette, and no account or setup step. The page itself is the activity, rather than a menu leading to one.

## 2. Scope and decisions

| Question | MVP decision |
| --- | --- |
| Starting state | A regular, upright triangle with 3 points and 60° at each corner on every fresh visit. |
| Point range | 3–10 points. Disable Remove at 3 and Add at 10. This keeps handles and labels usable on phones. |
| Meaning of “back to equal angles” | Move toward a **regular polygon**, with equal sides as well as equal interior angles. This makes the four-point result a square rather than an arbitrary rectangle. |
| Dragged shapes | Keep polygons strictly convex in the MVP. A vertex stops before it crosses another side, folds a corner inward, or makes the fill self-intersect. All shown angles therefore stay between 0° and 180°. |
| Add location | Insert the new vertex on the longest current edge, breaking ties by stable edge order. The initial triangle's chosen edge should be consistent across visits. |
| Remove location | Remove the selected vertex; if none is selected, remove the most recently added vertex. The initial vertices have a stable fallback order. |
| Persistence | Start fresh on reload. Only optional presentation preferences, such as reduced motion, may be saved locally. |
| Hosting | A static Vite build deployable to Netlify or any static host; no backend or runtime API. |

Convexity is a deliberate interaction rule: it gives the user room to reshape every corner while keeping the angle labels easy to understand and the interior a single unambiguous region. If later user testing calls for concave shapes, that should be a separate mode with reflex-angle labels and a different drag validator.

## 3. First-screen layout

```text
┌──────────────────────────────────────────────────────┐
│  3 points                              Angle Drag     │
│  Drag a point to change the angles.                  │
│                                                      │
│                  60°                                 │
│                   ●                                  │
│                  /  \                                │
│                 /    \                               │
│            60° ●──────● 60°                          │
│                                                      │
│          [ − Remove point ] [ + Add point ]           │
│               [ Reset to triangle ]                  │
└──────────────────────────────────────────────────────┘
```

- The count is a compact, prominent readout anchored in the upper-left. It updates when the polygon's point count actually changes.
- The SVG shape occupies the visual center and scales to the available viewport. Its fill is translucent pastel blue or lavender, with a darker outline. Draw the closed outline, vertex handles, and angle labels in separate SVG layers so the fill never obscures text or handles.
- Place each angle close to its vertex, inside the shape along the angle bisector when there is room. Use a small backing chip or halo for legibility. Keep labels upright. When the shape becomes crowded, use short leader lines or a compact numbered angle list beneath the shape; never silently omit a value.
- The selected handle receives a distinct ring. A brief hint explains that handles can be dragged; it should not consume space after the first interaction.
- The controls remain visible below the drawing on phones and desktop. A short landscape layout may place controls alongside the drawing.
- Reset restores the initial triangle through the same regularizing motion, unless reduced motion is enabled.

## 4. Interaction details

### Drag a point

1. Pointer down on a vertex's generous invisible hit target selects that vertex, captures the pointer, and prevents page scrolling for that gesture. Mouse, touch, and pen use Pointer Events.
2. Convert pointer coordinates with the SVG's inverse screen transformation matrix. The stored polygon uses viewBox coordinates, so resizing the element does not change the geometry.
3. Each pointer update proposes a vertex position. Keep the vertex within the padded drawing area and pass the proposal through the geometry constraints in section 5.
4. Draw the last valid position and recalculate all angle labels during the drag, at most once per animation frame. The handle stays exactly under the pointer while the position is valid; at a boundary it visibly stops at the minimum clearance.
5. Releasing the pointer leaves the polygon as dragged. `pointercancel`, lost capture, and a hidden tab end the gesture cleanly at the last valid shape. A second pointer cannot take over an active drag.

Do not ease or spring the active vertex after pointer movement: the direct-manipulation response should be immediate. A subtle boundary highlight may explain why a handle has stopped, without shaking the shape.

### Add a point

Insert a stable-ID vertex at the midpoint of the chosen edge. At the instant of insertion, the visible boundary is unchanged and the new vertex's angle is 180°. Update the count, then animate all vertices to a regular polygon with `n + 1` points. This makes triangle → square continuous instead of replacing one SVG shape with another. The new point becomes selectable once the transition finishes.

### Remove a point

Animate the selected vertex into the midpoint of its two neighbors, with its handle fading as the corner becomes flat. Remove the now-collinear vertex, update the count, and animate the remaining vertices to the regular `n - 1` point shape. This avoids an instant cut across the old corner. Return keyboard focus to a surviving neighboring handle or the Remove button.

During a count transition, temporarily disable count buttons and handle input for its short duration. This makes a single transition deterministic; input can resume immediately at completion. Reset cancels a running transition and starts from the currently drawn frame.

### Keyboard and non-drag access

- Make each vertex a focusable control with a name such as “Point 2, interior angle 74.3 degrees.” Arrow keys nudge the focused point by 1 screen pixel; Shift + Arrow nudges by 10. Both routes use the same geometry constraints as pointer dragging.
- Enter or Space selects a point for Remove. Add, Remove, and Reset are ordinary buttons with visible focus states.
- A visually available angle list, collapsible only on roomy screens, provides a precise readout independent of label placement. A polite live region announces the settled point count and focused point's angle after a drag or keyboard pause; it must not speak every animation frame.

## 5. Geometry and constraints

Represent the polygon as an ordered array of `{ id, x, y }` vertices with a consistent winding. Derive the path, count, angles, and accessible descriptions from this one source of truth. Keep animation positions separate from the committed polygon while a transition is in progress.

### Interior angles

At vertex `B`, form the vectors `A − B` and `C − B` toward the previous and next vertices. Compute the interior angle in degrees with `atan2(abs(cross), dot) × 180 / π`. Use full precision internally and round only for display: whole degrees for exact regular shapes, tenths of a degree while distorted. For example, a regular triangle shows three `60°` labels; a regular square shows four `90°` labels. The unrounded angles should sum to `(n − 2) × 180°` within floating-point tolerance.

### Valid drag position

Use a pure `isValidPolygon(vertices, boardScale)` function with these checks:

1. Every vertex stays inside a padded drawing region.
2. Neighboring vertices remain far enough apart for distinct handles, initially about 28 CSS pixels on screen.
3. Every local turn retains the original winding and at least about 8 CSS pixels of perpendicular distance from its neighbors' connecting line. This gives even a triangle a visible stop before its vertex reaches the opposite edge, and prevents a corner becoming flat or reflex during a drag.
4. No nonadjacent edges intersect or come closer than about 8 CSS pixels. This is the minimum visible buffer before a point or edge can pass through the opposite side. Convert CSS pixel thresholds to viewBox units at the current SVG scale.
5. The signed polygon area keeps its original sign and remains above a small threshold, so it cannot collapse into a line.

When the pointer jumps across an invalid zone between events, walk from the last accepted position toward the proposed position in steps of no more than about 4 screen pixels. At the first invalid step, bisect between the last valid and first invalid positions and draw the furthest valid point. Checking only the final position would allow a fast pointer movement to teleport through a forbidden region. If the pointer moves back toward valid space, normal movement resumes.

The chosen clearances are initial tuning values, not arbitrary SVG constants; test them on a small phone and a desktop display. Geometry checks should be robust to nearly collinear points and floating-point error.

## 6. Regularization and motion

For a shape with `n` vertices, compute the target around its current centroid, with `n` equal angular steps of `2π/n`. Choose a radius near the current average vertex distance, clamped so every target vertex stays in the drawing region. Choose the rotation that minimizes total travel for the existing IDs while retaining their cyclic order. The starting triangle has an explicit upright orientation.

Use one `requestAnimationFrame` timeline to update vertex coordinates, the filled path, handles, and angle labels together. Apply a CSS-style cubic Bézier easing curve such as `cubic-bezier(0.65, 0, 0.35, 1)` to normalized time; implement its x-to-y evaluation in TypeScript as Percent Wheel does for its SVG sweep. Target roughly 600 ms for an add or regularization, with about 120 ms of the remove sequence spent flattening the old corner. Tune by watching the first triangle → square transition on phone and desktop.

For the equal-count morph, interpolate each vertex's radius and **unwrapped polar angle** around a common center inside the shape, rather than blindly interpolating x/y. The initial convex polygon and regular target then maintain the same cyclic order and a continuous filled boundary. Sample the proposed frames against a simple-polygon and clearance validator during development; if a chosen target would violate it, reduce the target radius or use a safe intermediate regular polygon before completing the motion. The one-frame, collinear insertion/removal seam is intentional and has no visual jump.

Angle readouts are calculated from the coordinates currently drawn, including transitional frames. When a transition is interrupted by Reset, begin the replacement motion from those drawn coordinates. Honor `prefers-reduced-motion`: update the shape and labels without the morph, while preserving the final geometry and focus behavior.

## 7. Visual direction

Carry over the quiet, light design of the references without copying their exact composition.

| Token | Starting value | Purpose |
| --- | --- | --- |
| Canvas | `#F7F9FA` | Off-white page |
| Surface | `#EEF3F5` | Readout and button surfaces |
| Shape fill | `#B9DDEA` at about 70% opacity | Pastel polygon interior |
| Shape outline | `#4E91B2` | Clear boundary |
| Handle fill | `#FFFFFF` | Point centers |
| Handle ring / focus | `#1F6F95` | Selected vertex and keyboard focus |
| Accent | `#D9C9EA` | Gentle secondary emphasis |
| Text | `#17242B` | Primary text and angle values |
| Muted text | `#52656F` | Hints and secondary labels |

Use system sans-serif text and tabular numerals. Keep color contrast on text, outlines, and focus indicators strong even though the fill is pale. The fill should remain visible if transparency or backdrop effects are unavailable. Avoid color as the sole indicator of selection or validity. Respect increased-contrast settings and 200% browser zoom.

## 8. Suggested implementation

Follow the small Vite + TypeScript + SVG pattern in `/home/adam/projects/percentwheel` and `/home/adam/projects/addblocks`:

```text
src/
  main.ts                 mount the one-screen app
  styles.css              responsive layout, palette, focus and motion rules
  core/geometry.ts        angles, orientation, intersection, clearance, validity
  core/regularPolygon.ts  regular targets and vertex insertion/removal choices
  core/easing.ts          cubic Bézier time easing
  ui/app.ts               controls, count, focus, announcements
  ui/polygon.ts           SVG layers, pointer and keyboard input, frame drawing
```

Keep `core` functions DOM-free so their results are easy to test. SVG `viewBox` coordinates provide a stable drawing model; `getScreenCTM()` handles pointer conversion and screen-pixel clearances. CSS handles layout and decoration, while TypeScript owns geometry and the vertex animation. Build output is static HTML, CSS, and JavaScript. A `netlify.toml` can publish `dist` after `npm run build`, matching the reference apps, but deployment does not require Netlify.

## 9. Verification and acceptance

### Geometry tests

- A regular 3-point shape gives three 60° angles; a regular 4-point shape gives four 90° angles; regular `n`-point shapes satisfy `(n − 2) × 180°` across the supported range.
- Distorting one vertex updates the relevant angles without changing vertex order or point count.
- A slow or fast drag toward the opposite edge stops with the configured gap; no valid pointer path permits a crossed edge, collapsed area, or reversed winding.
- The validator handles near-collinear corners, short edges, narrow viewport scaling, and positions immediately on either side of each boundary.
- Add and Remove preserve cyclic IDs for surviving vertices, and their transition frames retain one continuous interior fill.

### Interaction and accessibility checks

- First load shows a centered triangle, `3 points`, and three `60°` labels.
- One Add produces a visibly animated square with `4 points` and four `90°` labels; one Remove returns to the triangle. Repeated presses respect the 3–10 limits.
- Dragging any point with touch, mouse, or pen updates the drawing and angle values in real time. Pointer cancellation leaves a valid shape.
- Keyboard nudges obey exactly the same boundaries; controls remain operable and focus remains visible after Add, Remove, and Reset.
- On a phone, at 200% zoom, and at ten points, every angle remains available in the drawing or the angle list without overlapping controls.
- Reduced-motion mode reaches the same final polygon without a moving morph. A screen reader hears useful settled changes rather than a stream of frame updates.
- `npm run build` passes, and the result works without a network connection after its static files have loaded.

Check the first implementation in current Chrome, Firefox, Safari, and a touch browser. The highest-risk review is a real touch drag near the forbidden boundary: the stop should feel firm and predictable rather than sticky.

## 10. Build sequence

1. Build the one-screen layout and draw the fixed triangle with count, handles, and angle labels.
2. Implement the pure angle and polygon-validity functions, with focused tests for geometry boundaries.
3. Add pointer and keyboard dragging, including screen-coordinate conversion, pointer capture, and boundary clipping.
4. Add stable point IDs and continuous insertion, removal, and regular-polygon targets.
5. Add the cubic Bézier animation, real-time labels, reduced-motion behavior, and transition interruption rules.
6. Tune label placement, phone layout, focus, live announcements, contrast, and the drag buffer on real devices.

The first shippable milestone is the triangle → dragged triangle → animated square → animated triangle loop. The rest of the supported point range follows from the same geometry and animation model.
