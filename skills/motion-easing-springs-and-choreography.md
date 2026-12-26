---
name: motion-easing-springs-and-choreography
description: "Select exact cubic-bezier curves, damped spring stiffness and damping ratios, anticipation, and follow-through for fluid motion."
---

# Motion Easing, Springs, and Choreography

## Procedure

1. **Define endpoints and what must settle.** Record the property, start and end values, timing, and permitted overshoot. For an entering UI card at 1080p, try 24 px of travel over 240 ms, with final displacement within 0.5 px by the first reading frame. At 30 fps, reserve 8 frames for the move if 240 ms is a minimum. Keep final anchors and reading time separate from the animation. Establish a master timeline so the same absolute time produces identical poses during scrub, playback, and frame capture.

2. **Use a cubic-bezier for bounded timing.** Choose `cubic-bezier(0.22, 1, 0.36, 1)` for a quick entrance with a long settle, `cubic-bezier(0.4, 0, 1, 1)` for an exit that gathers speed, and `cubic-bezier(0.42, 0, 0.58, 1)` for a move that starts and ends at rest. Normalize elapsed time with `u = clamp(elapsed ÷ duration, 0, 1)`. For custom animation, solve the curve's x coordinate for its parameter at `u`, then evaluate y at that parameter. Bisection is a stable fallback when a derivative is nearly flat. Interpolate property values using that y result. Verify the first and last sampled frames, then measure displacement per frame near the splice. When joining two segments without a hold, match their signed property velocities. A zero-velocity join can be visible as a pause if both segments were meant to be one continuous move.

3. **Size a spring for the settle and the overshoot.** For mass `m`, stiffness `k` and viscous damping `c`, let `ωn = sqrt(k ÷ m)` and `ζ = c ÷ (2 × sqrt(k × m))`. Use `ζ = 1` as a starting point for a monotonic zero-velocity settle. A spring with `ζ = 0.75` yields roughly 2.8 percent first overshoot on a zero-velocity step. For underdamped motion, the typical 2 percent settling estimate `4 ÷ (ζ × ωn)` gives about 0.33 s at `m = 1`, `k = 256`, `c = 24`. Treat this as a starting estimate, then sample the actual displacement and velocity near settle. For a 30 px travel, that first overshoot is roughly 0.85 px. Reduce travel or raise damping if it clips a neighbor. Opacity should use a bounded curve, and text baselines should settle before reading.

4. **Evaluate a spring in real time units.** For constant target, displacement `e` is value minus target and `v0` is the starting property velocity. With `0 < ζ < 1`, set `a = ζ × ωn`, `b = ωn × sqrt(1 − ζ²)`, and evaluate `e(t) = exp(−a × t) × [e0 × cos(b × t) + (v0 + a × e0) ÷ b × sin(b × t)]`. At critical damping use `e(t) = exp(−ωn × t) × [e0 + (v0 + ωn × e0) × t]`. Return target plus displacement. Time is in seconds. Prefer the engine's stable solver for other damping regimes. For an interactive retarget, carry forward current value and velocity at the new trigger. If using a numerical integrator, bound the substep size and compare the same timestamp at 30 and 60 fps. For an export, decide where to snap to target only once residual error and velocity are both small enough. Inspect the snap at the output frame rate.

5. **Choreograph anticipation and follow-through.** On a hero entrance, reserve 50 to 90 ms for a small reverse shift, starting at 5 percent of travel. Follow with the main move and allow a related detail to lag 60 to 120 ms. Use the lag to direct the eye, such as moving a card before introducing its callout. Avoid combining a velocity discontinuity with a large change in direction. Keep anticipation inside the available safe area at the widest excursion. Test the move on a flat background before adding depth, and check that combined parent and child transforms do not amplify the settle. Limit any resting overshoot to accents that can cross their endpoints safely. A reduced-motion version can retain the same event timings with a short crossfade and limited translation.

6. **Resolve interruptions and repeated cues.** At each edit point, inspect the object state through the boundary frame. A cut may end an ongoing move if the viewer's attention transfers cleanly. For continuous actions, seed a new segment from the sampled position and velocity. On repeated prompts, stop starting additional accents once the next reading hold would be affected. If elapsed time is limited, shorten travel first and keep the settle profile recognizable. Compare moving and reduced-motion versions against the same storyboard so each preserves the proof order.

## Verification Checklist

- Confirm each settled position, signed velocity at continuous splices, and maximum overshoot from actual frame samples.
- Compare sampled poses at shared absolute times for previews and export rates, including an interrupted move.
- Inspect one frame before and after each handoff for jumps in the combined hierarchy.
- Read the final UI card at normal speed. It must begin its reading hold after the last intentional motion settles.
