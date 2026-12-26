---
name: isometric-system-diagrams
description: "Construct clean layered isometric architecture diagrams with readable motion paths, progressive callouts, and uncluttered spacing."
---

# Isometric System Diagrams

## Procedure

1. **Convert the explanation to a graph.** Inventory the source, processing steps, outputs, and directed edges. Assign each node a short label, unique ID, and a screen position in each delivery crop. Record the verb on each edge independently of the node name so callouts can say what moved and where it went. Lay out a single input-to-output route first. Introduce a branch only where the narration explains its decision or result. Three to five visible nodes per explanatory beat is a practical starting budget for 1080p graphics. Collapse repeated replicas into a stack with a count when they share a role.

2. **Use one orthographic projection.** In a 2D canvas with positive screen Y downward, let positive model Z point up. Use axis vectors `X = (0.866g, 0.5g)`, `Y = (−0.866g, 0.5g)`, and `Z = (0, −g)`, where `g` is the projected axis length. For a grid point with coordinates `x, y, z`, place it at `origin + x × X + y × Y + z × Z`. Start with `g = 48 px` on a 1920 by 1080 frame and snap footprints and ports to half-unit increments. In an orthographic 3D renderer, start with an azimuth of 45 degrees and elevation of about 35.264 degrees. Match axis directions to the screen diagram before placing callouts. Keep projection and scale locked across progressive reveals so the viewer can track the system.

3. **Reserve routes and label space early.** Group structure into a base, processing plane, and visible output plane. Position boxes using projected silhouette bounds, since world-space separation can project into an overlap. Start with at least 24 px of screen gap between box silhouettes and 12 px between routes at 1080p. Route in axis-aligned segments on the plane and use vertical segments at explicit ports. Prefer two bends or fewer. Where two routes must cross, space the intersection from the next elbow and use an overpass gap on the rear edge. Add a node dot only where flows join. Anchor horizontal callouts to visible face centers or ports. Use a short leader with a clear gap before the label and keep leaders out of the main travel lane. Reserve a label gutter of roughly 20 percent of frame width when the layout permits it.

4. **Stage the explanatory beats.** Hold the base for about 0.4 s before highlighting its first functional layer. Reveal the next layer over 200 to 300 ms, then expose the route and its endpoint. Use the same order at each step so the eye learns where to look. Dim inactive fills toward 35 to 50 percent of their original opacity as a starting point, then raise any outline or required text until it remains readable. Use shape, an arrowhead, or a static start and end marker to convey direction when watched on mute or in grayscale. A single accent color can indicate active flow. For a fault state, pair the alert color with an explicit icon and label so the distinction survives compression and reduced color perception.

5. **Animate the path by screen distance.** Measure each projected segment length and accumulate it across the path. Move a tracer by `distance = clamp(speed × elapsed, 0, total length)`. At 240 px per second, a 300 px route takes 1.25 s. Locate the segment containing the current distance and interpolate within that segment. This keeps apparent speed consistent across bends and across axes. Keep a compact arrow or pulse about 25 to 40 px long at 1080p, with an underlying edge visible throughout the move. At arrival, hold the destination highlight for 250 ms before its callout and leave enough static dwell for reading. With multiple flows, show one primary route per sentence. Freeze persistent states at the end frame for clean reuse in a still.

6. **Review projected spacing during animation.** Render a quiet opening frame, the frame with maximum label density, and the final state. At 1080p start with 3 px connector strokes and 26 px label type, then inspect at the intended device size and after encoding. A half-size preview should still show arrow tips and separator gaps. Scrub the tracer at intersections and check layer order where a taller box hides a route. Repair hidden traffic by moving ports, rerouting, or adjusting layer depth. In a vertical crop, build a new arrangement within the narrower safe area and recompute the screen distances, timing, leader anchors, and font treatment.

## Verification Checklist

- Confirm that every narrated node appears by the time it is named and each directed path terminates at its assigned port.
- Inspect the densest state at delivery size for clipped labels, ambiguous junctions, strokes erased by compression, and route crossings under text.
- Sample the opening and final states in both aspect ratios and read the source-to-sink sequence on mute.
- Scrub each bend and arrival at output frame rate. Confirm constant tracer speed, a clean endpoint stop, and enough time to read the callout before the next change.
