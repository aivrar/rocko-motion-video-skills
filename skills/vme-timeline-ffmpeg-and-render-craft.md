---
name: vme-timeline-ffmpeg-and-render-craft
description: "Configure VME and FFmpeg 1080p and 4K H.264 render pipelines with bt709 color consistency, crisp UI scaling, and FFprobe verification."
---

# VME Timeline, FFmpeg, and Render Craft

## Procedure

1. **Define a render contract before assembling VME.** Set the timeline in Agent Rocko's Video & Motion Editor to 1920 by 1080 or 3840 by 2160 square pixels with the agreed exact frame rate. Distinguish 30 fps from 30000 frames per 1001 seconds. Mark the inclusive timeline in-point and exclusive out-point. Confirm that picture, caption timing, and 48 kHz WAV stems share the same program start. Interpret image sequences at their capture rate. For variable-rate footage, use its presentation timestamps and create a constant-rate edit intermediate if necessary. Compare a marker near each end after conform. A growing mismatch points to a rate interpretation error and a constant mismatch points to an offset.

2. **Preserve UI edges upstream.** Render vector type and screen overlays at final composition size when possible. Capture native UI at delivery resolution or higher. Size UI in the composition before the delivery encode and avoid chained scaling. For a 2160p source downsampled to 1080p, compare a Lanczos pass against bicubic on small black text and thin colored strokes. Use the gentler filter if Lanczos generates bright and dark edge rings. Avoid tiny colored type on a near-equal-luminance background because `yuv420p` subsamples chroma. For 4K, inspect native 3840 by 2160 output. A delivery size change can preserve a pixel count while inherited artwork still sets the real detail limit. Review final vertical exports as their own layouts and scale only once to the intended frame.

3. **Normalize SDR color before the handoff.** Identify primaries, transfer, matrix, and range for each source. Check RGB sources from screen capture against reference patches and inspect camera footage for its input color transform. Convert sources into the project's working space, then render an SDR bt709 master with documented transfer and range. For a conventional limited-range 8-bit master, reference black and white in the luma plane are code values 16 and 235. Keep the data levels consistent with the tags. Use `zscale` or an editor color transform for an actual transfer or matrix conversion when needed. FFmpeg options such as `-colorspace bt709` write signaling. Test imported color bars, a grayscale ramp and a known brand swatch through the master and delivery paths to reveal a mistaken range expansion or a second conversion. Use a mezzanine file for final encoding so repeated revisions avoid stacking delivery compression.

4. **Encode from the verified master.** This example starts from square-pixel, limited-range bt709 YUV ProRes with 48 kHz audio at the target cadence. It outputs 1080p, with Lanczos used if the source dimensions differ. For 4K, use width 3840 and height 2160 on an appropriately authored master. Keep the frame rate inherited when already verified. CRF 17 to 20 is a reasonable test range for sharp UI. Adjust after reviewing the encoded result and target size. Choose profile, level and any `-maxrate` and `-bufsize` from actual delivery limits. Level 4.1 is common for 1080p30 and 5.2 for 2160p60, subject to platform constraints. The `-n` flag protects an existing output from overwrite.

   This command expects one intended video stream and one intended audio stream. For alternate stems or captions, use the approved stream mapping and verify each resulting track.

   ```sh
   ffmpeg -n -i master.mov -map 0:v:0 -map 0:a:0 \
     -vf 'scale=1920:1080:flags=lanczos,setsar=1,format=yuv420p' \
     -c:v libx264 -preset slow -crf 18 -profile:v high \
     -color_primaries bt709 -color_trc bt709 -colorspace bt709 -color_range tv \
     -c:a aac -b:a 192k -ar 48000 -movflags +faststart delivery.mp4
   ```

5. **Inspect the encoded result and diagnose mismatches.** Run `ffprobe -v error -count_frames -show_streams -show_format -of json delivery.mp4`. Check `nb_read_frames`, frame size, SAR, codec and profile, pixel format, presentation timing, all four color fields, and audio channels and sample rate. Compare decoded first and last frames with the intended trim and check audio sync at widely spaced markers. Run `ffmpeg -v error -xerror -i delivery.mp4 -f null -` to screen for decode errors. Check startup in the target player or inspect MP4 box order for `moov` preceding `mdat`. If fine chroma detail turns soft, test higher luminance contrast or thicker source strokes before lowering CRF. If blacks look raised only after muxing, inspect both actual range and tag interpretation with a known patch instead of applying a contrast correction blindly.

## Verification Checklist

- Compare frame count, duration, cadence, color tags, and stream layout against the delivery contract.
- Compare decoded graphics and color reference patches with the verified mezzanine, allowing for intended chroma subsampling and compression.
- Watch the hook and end card in the target player, check the two marker sync offsets, and record the exact master and command used.
