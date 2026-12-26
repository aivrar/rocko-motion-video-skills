# Rocko Motion Video Skills

Official MIT skill pack for Agent Rocko, version **2.0.0**. It covers motion graphics, launch promos, technical explainers, 3D product shots, and verified video delivery. [Agent Rocko](https://github.com/aivrar/AgentRocko)

- [Wiki](https://github.com/aivrar/rocko-motion-video-skills/wiki)
- [Latest release and checksums](https://github.com/aivrar/rocko-motion-video-skills/releases/latest)

## Skills

| Skill | Use |
| --- | --- |
| [`beat-synced-scene-transitions`](skills/beat-synced-scene-transitions.md) | Place cuts, reveals, and accents against a verified beat map. |
| [`cinematic-product-promo-shots`](skills/cinematic-product-promo-shots.md) | Stage product proof with purposeful camera travel and focus. |
| [`isometric-system-diagrams`](skills/isometric-system-diagrams.md) | Explain architecture with projected layers, routes, and callouts. |
| [`kinetic-typography-and-pacing`](skills/kinetic-typography-and-pacing.md) | Set type hierarchy, reading dwell, and title-safe motion. |
| [`launch-video-storyboard-qa`](skills/launch-video-storyboard-qa.md) | Audit storyboard timing, decoded frames, and final streams. |
| [`motion-easing-springs-and-choreography`](skills/motion-easing-springs-and-choreography.md) | Tune easing, spring response, and motion handoffs. |
| [`threejs-and-ashen-3d-motion-shots`](skills/threejs-and-ashen-3d-motion-shots.md) | Capture frame-indexed 3D turntables, camera moves, and lighting sweeps. |
| [`vme-timeline-ffmpeg-and-render-craft`](skills/vme-timeline-ffmpeg-and-render-craft.md) | Assemble VME timelines and verify SDR H.264 delivery. |
| [`promo-audio-ducking-and-sound-design`](skills/promo-audio-ducking-and-sound-design.md) | Balance narration, duck music, and verify encoded loudness. |
| [`color-grading-contrast-and-shortform-cuts`](skills/color-grading-contrast-and-shortform-cuts.md) | Protect brand color and caption legibility in horizontal and vertical cuts. |

## Lessons

- Open with an immediate visual hook — `item-mv-01-hook-pacing`
- Duck music beds under narration — `item-mv-02-audio-ducking`
- Respect title-safe and action-safe margins — `item-mv-03-safe-text-margins`
- Eliminate frantic jitter with calm dwell times — `item-mv-04-no-frantic-jitter`
- Enforce readable contrast over moving footage — `item-mv-05-color-and-contrast`
- Use one disciplined transition family — `item-mv-06-transition-restraint`
- Verify encoded streams and sampled frames — `item-mv-07-ffprobe-frame-qa`
- Anchor beat grids to measured transients — `item-mv-08-beat-grid-anchors`
- Gate beat accents with a cooldown — `item-mv-09-beat-accent-cooldown`
- Hold the result of a product proof shot — `item-mv-10-proof-shot-hold`
- Animate isometric paths by screen distance — `item-mv-11-isometric-path-distance`
- Budget the fully settled reading hold — `item-mv-12-settled-title-dwell`
- Audit the storyboard as a frame ledger — `item-mv-13-storyboard-frame-ledger`
- Size springs for a measured settle — `item-mv-14-spring-damping`
- Capture turntables from absolute frame time — `item-mv-15-deterministic-turntables`
- Conform image sequences before trimming — `item-mv-16-vme-frame-rate-conform`
- Verify bt709 data and signaling together — `item-mv-17-bt709-encoding`
- Protect the first syllable with pre-ducking — `item-mv-18-sidechain-preduck`
- Remeasure loudness after delivery encoding — `item-mv-19-encode-loudness`
- Reframe vertical cuts around visible proof — `item-mv-20-vertical-proof-reframe`

Find the full lesson text in [lessons.jsonl](lessons.jsonl).

## Online installation

1. Open **Work → Role Packs** in Agent Rocko and choose **Import from GitHub**.
2. Enter the [pack repository URL](https://github.com/aivrar/rocko-motion-video-skills).
3. Select the target role, review the preflight diff and secret scan, and approve the import.
4. Review the staged skills in the role's **Value Check Skill Inbox**. The pack import merges the lessons into the role.

## Offline installation

1. On a connected machine, obtain `rocko-motion-video-skills-v2.0.0.rocko-role.zip` and `SHA256SUMS.txt`. [Latest release](https://github.com/aivrar/rocko-motion-video-skills/releases/latest)
2. Compute the ZIP's SHA-256 with `sha256sum rocko-motion-video-skills-v2.0.0.rocko-role.zip` and compare it with the entry for that exact filename in `SHA256SUMS.txt`.
3. Transfer the verified ZIP to the offline machine. Open **Work → Role Packs** in Agent Rocko and import the local ZIP.
4. Select the target role, approve the preflight, and review the staged skills in the **Value Check Skill Inbox**.

## License

[MIT](LICENSE)
