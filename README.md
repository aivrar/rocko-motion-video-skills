# Rocko Motion Video Skills

![Rocko Motion Video Skills](https://agentrocko.com/assets/skills/rocko-motion-video-skills-hero.png)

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

---

## Part of the Agent Rocko Ecosystem

This skill pack is built for [**Agent Rocko**](https://github.com/aivrar/AgentRocko) — an open-source, MIT-licensed local-first multi-agent AI desktop workspace for Windows and Linux. Install any official app directly from **Apps → Discover** (`topic:agent-rocko-app`) or any official skill pack from **Work → Role Packs** (`topic:agent-rocko-skill`).

### Official MIT Rocko Apps (12 Apps)

| Project | Version | What It Does | Links |
| --- | --- | --- | --- |
| [**Agent Rocko**](https://github.com/aivrar/AgentRocko) | **Core Hub** | Local-first multi-agent AI desktop workspace (Windows & Linux), Canvas apps, Role/Skill Packs & GPU creative studios | [Website](https://agentrocko.com/) · [Wiki](https://github.com/aivrar/AgentRocko/wiki) · [Windows `.exe`](https://github.com/aivrar/AgentRocko/releases/latest) |
| [**Rocko App Manager**](https://github.com/aivrar/rocko-app-manager) | `v1.2.2` | Starter hub & visual App Builder — pin apps, wrap GitHub repos, design `rocko-app.json` blueprints | [Wiki](https://github.com/aivrar/rocko-app-manager/wiki) · [Releases](https://github.com/aivrar/rocko-app-manager/releases) |
| [**Rocko DAW**](https://github.com/aivrar/rocko-daw) | `v0.4.1` | AI-native multi-track DAW — tactile piano roll, live stereo oscilloscope & FFT, per-track FX rack, FluidSynth WAV synthesis, Overtone 48 kHz mastering & ACE-Step 1.5 | [Wiki](https://github.com/aivrar/rocko-daw/wiki) · [Releases](https://github.com/aivrar/rocko-daw/releases) |
| [**Rocko 3D Studio**](https://github.com/aivrar/rocko-3d-studio) | `v0.4.2` | 3D Asset Factory — WebGL2 Cook-Torrance PBR viewport, shared `ashen_core` rendering, opt-in installers (`TRELLIS.2`, `TripoSR`, `UniRig`, `Hunyuan3D-2`, `HY-Motion-1.0`, `nerfstudio`) & procedural meshes | [Wiki](https://github.com/aivrar/rocko-3d-studio/wiki) · [Releases](https://github.com/aivrar/rocko-3d-studio/releases) |
| [**Rocko Game Studio**](https://github.com/aivrar/rocko-game-studio) | `v0.3.3` | Co-driven 2D & 3D playable game workbench — JS engine packs (Three.js/PlayCanvas/Phaser/Rapier/Gelatin/Rigby2D), Godot 4, shared Raea MP4 render & portable HTML5 export | [Wiki](https://github.com/aivrar/rocko-game-studio/wiki) · [Releases](https://github.com/aivrar/rocko-game-studio/releases) |
| [**Rocko CAD Studio**](https://github.com/aivrar/rocko-cad-studio) | `v0.3.1` | Code-first parametric mechanical CAD & 3D printing workbench in millimeters — CNC 3D viewport, printability checks, CadQuery/OpenSCAD/FreeCAD installers & binary STL/OBJ export | [Wiki](https://github.com/aivrar/rocko-cad-studio/wiki) · [Releases](https://github.com/aivrar/rocko-cad-studio/releases) |
| [**Rocko Motion Studio**](https://github.com/aivrar/rocko-motion-studio) | `v0.3.3` | Code-first 60 FPS motion graphics, explainers & launch video workbench — shared `raea` & `ashen_core`, `openmontage`, `bloodshot`, beat-synced timeline, Brand Kits & VME handoff | [Wiki](https://github.com/aivrar/rocko-motion-studio/wiki) · [Releases](https://github.com/aivrar/rocko-motion-studio/releases) |
| [**Rocko Code IDE**](https://github.com/aivrar/rocko-code-ide) | `v0.1.2` | VS Code-inspired co-driven codebase workbench — live diffs, SHA-256 locking, local Git, diagnostics, bounded runner & Stage 2 OpenVSCode status | [Wiki](https://github.com/aivrar/rocko-code-ide/wiki) · [Releases](https://github.com/aivrar/rocko-code-ide/releases) |
| [**Rocko LoRA Studio**](https://github.com/aivrar/rocko-lora-studio) | `v0.2.1` | FLUX.2, Wan 2.2, Qwen-Image, LTX-Video, HunyuanVideo, Z-Image Turbo, Flux, Wan 2.1 & SDXL LoRA training studio wrapping `ostris/ai-toolkit` | [Wiki](https://github.com/aivrar/rocko-lora-studio/wiki) · [Releases](https://github.com/aivrar/rocko-lora-studio/releases) |
| [**Rocko Model Arena**](https://github.com/aivrar/rocko-model-arena) | `v0.1.0` | Zero-dependency blind side-by-side AI evaluation lab — shuffled cards, unique-word diff highlights, local Elo leaderboard (base 1500, K=32) & Markdown/JSON scorecards | [Wiki](https://github.com/aivrar/rocko-model-arena/wiki) · [Releases](https://github.com/aivrar/rocko-model-arena/releases) |
| [**Rocko Talking Studio**](https://github.com/aivrar/rocko-talking-studio) | `v0.3.1` | Audio-driven lip-sync & portrait expression studio — 1-click isolated `MuseTalk` & `LivePortrait` runtime installers, TTS integration & VME handoff | [Wiki](https://github.com/aivrar/rocko-talking-studio/wiki) · [Releases](https://github.com/aivrar/rocko-talking-studio/releases) |
| [**Rocko Torrent**](https://github.com/aivrar/rocko-torrent) | `v0.1.4` | BitTorrent & open-weight AI model downloader — PirateFace, NostrFace, AcademicTorrents, Internet Archive, Torznab, magnets, optional seeding & static GGUF safety scanning | [Wiki](https://github.com/aivrar/rocko-torrent/wiki) · [Releases](https://github.com/aivrar/rocko-torrent/releases) |
| [**Rocko Train Studio**](https://github.com/aivrar/rocko-train-studio) | `v0.2.3` | Full-spectrum local model & adapter trainer (LLM QLoRA, VLM, `FLUX.2`, `Wan 2.2`, `LTX-Video`, `Kokoro-82M`, `ACE-Step 1.5`, `Whisper`, embeddings & `AnyFlow`) + static GGUF safety checks | [Wiki](https://github.com/aivrar/rocko-train-studio/wiki) · [Releases](https://github.com/aivrar/rocko-train-studio/releases) |

### Official Curated MIT Skill Packs (6 Packs · `v2.0.0` · `74` Deep Skills, `140` Lessons · [`topic:agent-rocko-skill`](https://github.com/topics/agent-rocko-skill))

Install directly inside Agent Rocko via **Work → Role Packs → Discover & Import → Search GitHub (Skill Packs)**:

| Skill Pack | Version | Included Craft | Links |
| --- | --- | --- | --- |
| [**Rocko GameDev Skills**](https://github.com/aivrar/rocko-gamedev-skills) | `v2.0.0` | 24 deep skills, 40 lessons — photoreal Three.js/WebGPU, every visual style, GPU/CPU speed & compression, all engines, combat feel, procedural worlds, adaptive audio & rollback netcode | [Wiki](https://github.com/aivrar/rocko-gamedev-skills/wiki) · [Release](https://github.com/aivrar/rocko-gamedev-skills/releases/latest) |
| [**Rocko 3D Blender Skills**](https://github.com/aivrar/rocko-3d-blender-skills) | `v2.0.0` | 12 deep skills, 24 lessons — metric GLB, UV/PBR cage baking, rigging/blendshapes, watertight LODs, bpy automation, Geometry Nodes, CAD decimation & Blender MCP/Ashen handoff | [Wiki](https://github.com/aivrar/rocko-3d-blender-skills/wiki) · [Release](https://github.com/aivrar/rocko-3d-blender-skills/releases/latest) |
| **Rocko Motion Video Skills** *(this pack)* | `v2.0.0` | 10 deep skills, 20 lessons — damped beat-reactor envelopes, spring/easing choreography, 3D/Ashen shots, VME/FFmpeg bt709 rendering, -14 LUFS audio ducking & shortform cuts | [Wiki](https://github.com/aivrar/rocko-motion-video-skills/wiki) · [Release](https://github.com/aivrar/rocko-motion-video-skills/releases/latest) |
| [**Rocko UI Craft Skills**](https://github.com/aivrar/rocko-ui-craft-skills) | `v2.0.0` | 10 deep skills, 20 lessons — OKLCH/WCAG/APCA color systems, fluid typography, concentric surfaces/shadows/icons, purposeful motion, UX copy/tokens & zero-jank Canvas UI | [Wiki](https://github.com/aivrar/rocko-ui-craft-skills/wiki) · [Release](https://github.com/aivrar/rocko-ui-craft-skills/releases/latest) |
| [**Rocko Gemini Dev Skills**](https://github.com/aivrar/rocko-gemini-dev-skills) | `v2.0.0` | 10 deep skills, 20 lessons — context caching, multimodal verification, structured tool loops, thinking budgets, streaming retries, eval harnesses & Search/Code grounding | [Wiki](https://github.com/aivrar/rocko-gemini-dev-skills/wiki) · [Release](https://github.com/aivrar/rocko-gemini-dev-skills/releases/latest) |
| [**Rocko Game Modding Skills**](https://github.com/aivrar/rocko-game-modding-skills) | `v2.0.0` | 8 deep skills, 16 lessons — sandbox isolation, Unreal/Unity/Godot/Bethesda loaders, DDS/BC7 normals, skeleton retargeting, audio banks, digest rollback & VME showcases | [Wiki](https://github.com/aivrar/rocko-game-modding-skills/wiki) · [Release](https://github.com/aivrar/rocko-game-modding-skills/releases/latest) |

> **Explore more:** [agentrocko.com](https://agentrocko.com/) · [User Manual](https://agentrocko.com/manual/) · [All Projects](https://agentrocko.com/projects/) · [Rocko Apps Guide](https://github.com/aivrar/AgentRocko/wiki/Rocko-Apps) · [Role & Skill Packs Guide](https://github.com/aivrar/AgentRocko/wiki/Role-and-Skill-Packs)

## License

MIT — see [LICENSE](LICENSE).
