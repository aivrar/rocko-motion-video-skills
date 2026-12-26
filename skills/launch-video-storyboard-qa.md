---
name: launch-video-storyboard-qa
description: "Audit promo video storyboards and rendered exports using FFprobe stream checks, keyframe sampling, and pacing reviews."
---

# Launch Video Storyboard QA

Perform a repeatable pre-export and post-render audit to catch broken streams, unreadable cards, clipping audio, and pacing regressions before shipping.

## Procedure

1. **Validate the storyboard table**: Confirm every scene lists an explicit start time, duration, visual focal point, on-screen copy, audio cue, and transition motivation. Verify total duration matches target bounds.
2. **Inspect container and stream metadata**: Run FFprobe on the rendered video to verify codec, resolution, frame rate, pixel format (prefer `yuv420p` for broad playback compatibility), audio sample rate, and stream duration alignment.
3. **Check fast-start and bitrate hygiene**: Confirm progressive web playback headers are present and bitrate stays balanced without blocky compression banding on dark gradients.
4. **Sample representative keyframes**: Extract frames at the start hook, each major transition midpoint, densest text card, and final call to action. Inspect every sampled image for clipping, low contrast, misalignments, or placeholder assets.
5. **Audit motion continuity**: Review consecutive frames around transitions to confirm zero single-frame black flashes, missing layers, abrupt scale pops, or lingering frozen frames.
6. **Verify loudness and silence**: Measure integrated loudness and true peak, ensure narration stays clear over music, and confirm there are no accidental mute gaps or harsh cutoffs at the tail.
7. **Record pass or fix notes**: List exact timestamped defects with severity and re-verify only the repaired segment plus adjacent transitions after re-rendering.

## Verification Checklist

- FFprobe confirms expected resolution, frame rate, `yuv420p`, and synced audio duration.
- Sampled frames show crisp typography inside safe margins with zero visual glitches.
- Transitions contain zero stray black frames or missing graphic layers.
- Final tail ends cleanly with intentional hold and smooth audio fade-out.
