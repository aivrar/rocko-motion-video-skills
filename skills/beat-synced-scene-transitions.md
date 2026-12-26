---
name: beat-synced-scene-transitions
description: "Align visual cuts, reveals, and camera accents to musical downbeats using damped beat-reactor envelopes and cooldown restraint."
---

# Beat-Synced Scene Transitions

## Procedure

1. **Lock the audio reference and timeline clock.** Use an authorized music stem or mix at 48 kHz. Keep the source start, trim offset, and timeline start separately. Set the exact delivery frame rate before adding markers. For an audio cue at source sample `s`, compute `t = timeline start + (s − trim start) ÷ sample rate`. Store `t` with the original sample position and quantize only the visual event with `round(t × fps)`. At 30 fps the nearest-frame error is at most 16.7 ms. Keep audio edits at sample resolution where the editor supports it. After a slip edit, rewrite the marker positions from the new source offset.

2. **Build a beat map from audible evidence.** At constant tempo, beat period is `60 ÷ BPM` seconds. At 120 BPM in four-four, each quarter-note beat is 0.5 s and each full bar is 2 s. Begin at a confirmed bar downbeat rather than the first loud sample. Compare predicted grid points to visible waveform transients and count bars while listening. Check early, middle, and late anchors. An offbeat drum fill or an intro pickup can fool a peak detector. For live tempo, meter changes, and edited stems, add measured bar anchors and map subdivisions inside each verified span. Mark phrase changes, breath gaps, and strong transients on separate tracks. Tag pickup beats so the next bar still starts at the right count.

3. **Allocate markers by editorial weight.** Put the sequence hook, proof reveal, and major location or layout change on confirmed phrase or bar boundaries when they support the spoken idea. Keep inserts and local accents on subdivisions. At 120 BPM, an eight-beat proof window gives 4 s for the UI action and its result. Advance the setup shot to the prior beat if the viewer needs context before the reveal. Let the caption and sentence finish when a marker falls inside a reading hold. Choose one recurring transition family, such as a directional match cut. Align the outgoing subject vector with the incoming vector and match their apparent sizes where the cut is meant to feel continuous. Review the two adjacent frames at the cut for a reversed direction or a one-frame reveal of the backing layer.

4. **Shape a local beat response.** On approved accent markers, use the envelope `e(u) = A × [exp(−u ÷ 0.12) − exp(−u ÷ 0.025)]` for elapsed seconds `u ≥ 0`, with zero before the cue. Its smooth rise peaks about 50 ms after the trigger, at about `0.52 × A`. Divide by the peak coefficient when `A` should specify peak excursion. A 1.5 percent scale lift and a 4 px position offset are reasonable starting ceilings at 1080p. Apply the response to one focal layer about its visual center. Leave the text plate and layout anchors fixed. For a visible peak on a marker, trigger the response about 50 ms earlier and quantize that onset independently. Keep a hard-cut boundary itself on the marker. Evaluate the envelope from absolute time so different preview refresh rates produce the same excursion.

5. **Gate triggers and protect the voice.** Start with a 350 ms cooldown for scale or shake accents. During the cooldown, drop low-priority triggers. A higher-priority cue can take over only from the current value with a continuous ramp. Cap summed excursion if two approved layers react simultaneously. Disable accents on caption entrances and reserve the largest one for the central payoff. During narration use a reduced music bed, starting 8 to 14 dB below its unducked level, and check that accents remain audible without added impact effects on consonants. If an impact competes with the line, mute it or move it to a gap. Compare at the same monitor level to avoid judging the louder pass as the clearer one.

6. **Recheck cadence after the render.** Decode the first frame of each new shot and compare it with the intended frame, using presentation timestamps for encoded video. Compare the spent visual time with the beat map at a late anchor. With a 0.5 s beat, a 23.976 fps timeline advances nearly 12 frames per beat. Adding 12 frames repeatedly gives around 60 ms of drift after 120 beats. Round each absolute marker from the source clock to avoid this error. If the mismatch grows through the sequence, check exact frame rate and audio conform settings. If every cue is shifted by the same amount, check the starting trim, mux offset, and playback latency with a local reference render.

## Verification Checklist

- Confirm the source offset and three bar anchors against the waveform and listening pass.
- Check that every designated hard cut is within one output frame of its chosen cue and that any intentionally early accent is documented.
- Inspect the tightest pair of triggers frame by frame for stacked excursions, a snap at takeover, or text motion during the reading hold.
- Watch the proof sequence at normal speed with audio and on mute. Confirm that the cuts still lead the eye to the result and that music recovery leaves the next consonant clear.
