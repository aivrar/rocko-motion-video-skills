---
name: kinetic-typography-and-pacing
description: "Animate crisp headline reveals and timed captions with balanced reading dwell, typographic hierarchy, and safe margins."
---

# Kinetic Typography and Pacing

Choreograph on-screen text so viewers absorb key messages at natural reading speed without frantic flashing or cramped layouts.

## Procedure

1. **Restrict the type system**: Use at most two font families—one expressive display face for short headlines and one clean sans-serif for supporting lines and numeric labels.
2. **Enforce concise copy**: Cap headlines at 5 to 7 words per card and supporting lines at 12 words. Split longer thoughts across sequential beats rather than shrinking font size.
3. **Compute reading dwell time**: Hold each complete line for at least 0.3 seconds per word plus a 0.5 second settle buffer. Never clear a title card before the eye can finish reading it twice at a glance.
4. **Stagger entrances purposefully**: Reveal lines sequentially from top to bottom with 60 to 110 ms offsets. Pair slight vertical translation (12 to 24 px) with opacity fade so motion feels grounded.
5. **Preserve typographic contrast**: Maintain a clear size ratio between headline, subhead, and micro-label—at least 1.5x between display and body tiers. Use font weight and muted secondary tone instead of extra colors.
6. **Protect safe margins**: Anchor text blocks inside 10 percent horizontal and 10 percent vertical safe zones. Add a subtle scrim behind light text whenever bright highlights pass underneath.
7. **Eliminate distracting micro-effects**: Avoid continuous bounce, random glitch loops, or rainbow color cycling on informational captions. Motion should guide entry and exit, then rest cleanly.

## Verification Checklist

- Every card stays readable at normal playback speed without pausing.
- Text maintains at least 4.5 to 1 contrast against every background frame.
- Baseline alignment and line height remain consistent across matching cards.
- No glyphs clip at frame edges or collide with player chrome overlays.
