---
name: kinetic-typography-and-pacing
description: "Animate crisp kinetic titles respecting reading-speed ceilings, title-safe margins, optical kerning, and purposeful stagger timing."
---

# Kinetic Typography and Pacing

## Procedure

1. **Separate the copy by reading task.** Use one line for the claim and one for supporting detail when both must appear at once. Start with 5 to 7 words in a headline and up to 12 words in a supporting line. Keep numbers with units, short names together, and phrases intact at line breaks. Split long claims at natural phrases across cards. For captions, time phrase blocks to speech, with punctuation and speaker changes guiding the breaks. Use the delivery language's segmentation. Symbols, technical terms, and unfamiliar names often take longer than their word counts imply. Review captions with speech muted before locking picture.

2. **Budget full-opacity dwell.** At a starting ceiling of 200 words per minute, allow 0.30 s per word of new title copy plus 0.5 s for finding the text. Give a short line at least 0.8 s. For captions, use the stricter of the platform limit and a starting 17 characters per second, counting spaces. In a title with 7 new words, budget 2.6 s after the last reveal settles. At 30 fps that is 78 frames. An eight-frame entrance for each line with a two-frame stagger consumes 10 frames total, then a six-frame exit brings the card to 94 frames. Use ceiling rounding for minimum holds and take all line starts from the card's absolute start. Trim copy or lengthen the scene when the reading budget exceeds the edit. Inspect neighboring cards for competing text that reduces effective reading time.

3. **Set type in the final composition.** For 1080p, start at roughly 70 px for a short headline and 40 px for supporting text. Fonts with small x-heights may need more size. Use about 1.5 times the body size for display and start with line spacing of 1.12 to 1.25 times font size. Set optical kerning or the font's metric kerning once. Compare pairs such as AV, To, and numeric labels visually at output size before adding per-pair adjustments. Use tabular figures for changing scores or counters that need steady alignment and proportional figures where natural text spacing matters. Keep baselines and visual left edges aligned across cards. Check accents, descenders, quote marks, and fallback glyphs on the complete localized strings. Animate shaped words or complete lines for connected scripts so the renderer preserves contextual forms and ligatures.

4. **Define usable text bounds per destination.** On 1920 by 1080 start with a 10 percent title-safe inset, giving x from 192 through 1728 and y from 108 through 972 as bounding edges. On 1080 by 1920 start with 10 percent horizontal and 15 percent top and bottom, giving x from 108 through 972 and y from 288 through 1632. Intersect these bounds with the actual player overlays, which can leave less room on the right or bottom. Measure the union of settled glyph bounds, backing plates, shadows, and the visible travel path against the resulting safe rectangle. Position captions and product labels in separate lanes. For vertical reflow, rebreak lines or relocate labels as needed and retime the card when the copy changes.

5. **Stagger to clarify reading order.** Enter the first line with a 12 to 24 px vertical offset and a short opacity ramp, then start the next line 60 to 110 ms later. Use `cubic-bezier(0.22, 1, 0.36, 1)` for a position settle over roughly 180 to 280 ms. Ramp opacity to full early enough for the finishing move to remain readable. For a word-by-word title, preserve layout space for the whole shaped line and time the onset by phrase groups. Hold body and caption text stationary during speech. Apply any optional emphasis to a single word after the line is established. Stop blur at rest and use whole output pixels for fixed label position when fractional placement makes fine strokes shimmer. Keep regular captions free of entry stunts that delay reading.

6. **Measure contrast where the text actually lands.** Sample the backing across the glyph footprint on the brightest and darkest relevant frames. For SDR, compute the ratio `(Lbright + 0.05) ÷ (Ldark + 0.05)` using linearized relative luminances. Target at least 4.5 to 1 for essential text. White text needs a background luminance no higher than about 0.183. Use a scrim or plate sized to the entire block when a moving highlight crosses it. Inspect the encoded output for color bleed on fine saturated strokes and raise stroke weight or shift luminance when necessary. Export caption timing alongside the burned version when separate captions are required, and inspect the subtitle track after muxing to catch offset or frame-rate changes.

## Verification Checklist

- Time each card from its final settle to the first exit movement and compare against the reading budget.
- Check the longest localization, accented glyphs, and number changes in the final font at output size.
- Review all caption and callout overlaps with actual player chrome for each aspect ratio.
- Decode the densest card on the worst background. Check measured contrast, clean strokes, and legibility at normal playback speed on a phone-sized preview.
