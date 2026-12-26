---
name: launch-video-storyboard-qa
description: "Audit 30 to 160 second launch and tutorial storyboards for hook retention, visual variety, zero dead air, and frame-verified exports."
---

# Launch Video Storyboard QA

## Procedure

1. **Turn the storyboard into a frame ledger.** For each scene, record the inclusive start frame, exclusive end frame, spoken line, visible action, settled text dwell, and audio cue. Set `expected frames = round(requested seconds × exact fps)` and require the first frame index to be zero, every new start to equal the previous end, and the final end to equal the expected count. At 30 fps a 45 s video contains 1350 frames, indexed from 0 through 1349. For an intentional dissolve, write a separate overlap span and preserve the overall program duration. Add the expected final frame content and intentional audio tail to the ledger so an extra hold is detectable.

2. **Audit promises and payoffs on the animatic.** Within 2 s, the viewer should recognize the subject and have evidence of what the video will deliver. After the hook, map each claim to a visible example or result. For a short launch, use context only as needed to understand the first proof. In a 90 to 160 s tutorial, mark prerequisite setup, input, action, result, and a return point after each advanced step. Keep cursor positions and UI states consistent across cuts. Flag any repeated setup or pause where neither the explanation nor the picture progresses. Retain time budgeted for reading, following an interaction, or verifying a result. Review picture on mute for action clarity and listen with the screen hidden to catch jumpy edits or references such as “this button” with no useful spoken context.

3. **Choose shots that follow the proof.** Log the framing and focal region for each beat. At a change from wide context to detail, center the new composition on the area the person was already following. Use locked framing for a sequence of related UI steps and change scale for a new reading task. For each text-heavy shot, time reading from when the full card settles to when it starts exiting. At 30 fps, a seven-word title at 200 words per minute plus 0.5 s needs 78 settled frames. During voice playback, check that a key result holds through the referenced clause. Mark every deliberate pause and planned silence in the ledger for comparison to the render.

4. **Audit the finished container and streams.** Run `ffprobe -v error -count_frames -show_streams -show_format -of json delivery.mp4`. Compare the actual codec, frame dimensions, sample aspect ratio, color tags, pixel format, frame count, and audio sample rate with the delivery spec. Check for the expected number of video, audio, and subtitle streams. Use counted decoded video frames from `nb_read_frames` when metadata frame counts are missing. If frame rate or duration is suspect, inspect frame presentation timestamps using `-select_streams v:0 -show_frames`; use timestamp deltas with the track time base to check constant cadence. Compare the first and last audible markers with the intended picture. Inspect AAC leading and trailing timing with decoded audio because priming and padding can make packet boundaries differ from program boundaries.

5. **Decode representative frames and boundary runs.** Save frame 0, the hook payoff, the densest card, the visible UI result, and the final frame. Inspect every transition from two frames before its start through two frames after its end. For a constant-rate example, extract frames 148 through 152 with `ffmpeg -n -v error -i delivery.mp4 -vf 'select=between(n\,148\,152)' -fps_mode passthrough -start_number 148 frame-%03d.png`. This decodes from the start and numbers the contiguous selections with their original indices. For variable-rate sources, log each selected frame's presentation timestamp as well. Scan for stray black frames, missing fonts, exposed slivers between layers, duplicated frames on a visible move, or an end card that begins too late. Play the render in the target viewer to check streaming startup, caption placement, and phone-sized legibility.

6. **Measure the audio, then review the repaired export.** Use FFmpeg `ebur128=peak=true` or a conforming loudness meter for integrated loudness and true peak. A silence detection pass with `silencedetect=noise=-50dB:d=0.25` can flag unexpected low-level spans. Listen to each flag and compare it with the storyboard. Inspect early and late sync cues during playback. Log a defect with output name, frame range or timestamp, expected result, and observed result. After repair, review the entire affected beat and its neighboring transitions, then repeat stream and audio measurements on the complete final candidate. Compare the final tail against the exclusive end frame in the ledger.

## Verification Checklist

- Confirm the hook, proof, and next action are clear at normal speed in the target player.
- Reconcile frame counts, stream specs, caption timing, and intended pause durations against the ledger.
- Inspect decoded boundary runs and save the exact indices for all reported failures and their repair checks.
- Confirm that the reviewed deliverable is the file intended for handoff. Record its byte size and checksum in the QA log.
