---
name: cinematic-product-promo-shots
description: "Direct smooth dolly, orbit, crane, push-in, and rack-focus product promo shots with clear focal hierarchy and viewer pacing."
---

# Cinematic Product Promo Shots

## Procedure

1. **Assign one job to each shot.** For a 30 s promo, budget 0 to 2 s for recognizable product motion and the value hook, 2 to 6 s for context, 6 to 25 s for proof, and 25 to 30 s for the call to action. Use half-open ranges so the first frame of a shot is also the previous shot's exclusive end. Record the product state, the detail viewers should notice, camera start and end, lens, focus target, and the point where the eye exits the frame. For product proof, include a visible before state, a legible action, and a held after state. At 30 fps start with 24 frames of clear result hold and extend it for any copy that needs reading.

2. **Build the composition around the detail.** Mark the product silhouette and primary detail on a contact sheet at the opening, midpoint, and close of the shot. Stage a soft foreground edge for depth and keep the background quiet behind the screen, finish, or interaction being demonstrated. Place the strongest local contrast at the focal detail. Put the key and reflection cards where highlights describe edges without masking a label. Start with a key about 45 degrees to the side and adjust it while scrubbing the move, since a glossy product can aim a bright reflection at the camera mid-orbit. Separate foreground from product with value, scale, or actual depth. Keep the callout and the detail it labels in the same gaze area. Give a vertical composition its own target position and camera path if the subject and label cannot both fit the narrower frame.

3. **Pick a move with a measurable endpoint.** For a physical push-in, hold focal length constant and reduce camera distance. For a flat subject near frame center, magnification is approximately inverse to subject distance. Moving from 3.0 m to 2.78 m yields about an 8 percent lift. Start with a 1.2 to 1.8 s move and check the final framing of the nearest corners, where perspective changes are stronger. Use a lateral dolly when foreground parallax should reveal depth. Use a 20 to 35 degree orbit over 2 to 3 s when a product edge or port must emerge. Put the pivot at the product's intended turn point and use a constant radius. Use a crane move when the proof lies above or below a surface, keying height and tracking the proof detail throughout. In each case keep a dominant move. An extra camera axis should solve an actual occlusion or framing problem.

4. **Time acceleration, motion blur, and the cut.** For a settled camera move, use `cubic-bezier(0.42, 0, 0.58, 1)` over the travel span and include a separate hold. For a cut during motion, inspect the screen displacement of the focal detail on the last two outgoing frames and the first two incoming frames. A match of direction and approximate speed keeps a moving cut coherent. At 30 fps start with a 180 degree shutter, equivalent to about 16.7 ms exposure. For tight UI or serial-number detail, test 90 degrees at the same rate and compare text while moving. If the shorter shutter looks staccato, reduce camera screen speed and test the original exposure again. Keep the background move from pulling attention just before the cut.

5. **Rehearse the rack focus on measured targets.** Measure from the camera to the two focal surfaces along camera forward in a renderer or use marked focus distances on set. Hold the starting detail, begin the pull after the cue, and budget 350 to 650 ms for a short rack at 30 fps. On a moving camera, update both target distances per frame before blending between them. Evaluate focus continuity at the start and end of the pull and inspect mid-pull bokeh to catch bright discs crossing the proof. Stop down or widen the shot if the sharp zone covers only part of a label. During UI proof, hold the screen comfortably in focus or composite the readable screen separately and match perspective and occlusion.

6. **Review the shot sequence at delivery size.** Alternate establishing, close detail, and result holds according to the viewer's current question. Introduce secondary labels 120 to 200 ms after the main gesture as a starting offset, then give the finished copy its own dwell. Check adjacent crops for small framing jumps. Choose a cut angle or subject scale with an obvious visual change when the shots are meant as separate views. End on a deliberately held call to action. Verify the cut points against the rendered images so a camera settle or UI result retains its intended hold.

## Verification Checklist

- Confirm product identity and value within the first 60 frames of a 30 fps promo.
- Review silhouettes, reflections, and label legibility at the start, midpoint, and end of each move in each delivery crop.
- Verify that every proof shot reveals an observable result and holds it long enough to read.
- Check cut pairs at normal speed and frame by frame for a focus miss, speed discontinuity, or stray motion after the final settle.
