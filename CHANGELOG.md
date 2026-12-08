# Changelog

## 0.1.11 — 2026-12-08

- Audited Yorus `blender-image-to-3d` and Sculta; integrated only reusable, attributed reference-matching QA into upstream `roblox-asset-workflow v3.4.0` and synced it into the Game Suite.
- New lazy reference for calibrated cameras, silhouette/landmark comparisons, masking, crop-aware measurements, and actual GAME export/Roblox Studio acceptance. Avoids fixed silhouette percentages and false one-angle accuracy claims.
- Sculta is **not installed**: documentation treats its current static mesh generation as an experimental alternative, noting loss of imported image textures, UVs, rigs and animations during GLB round trips.
- Updated `upstream/asset-v3.4.0.json` with verified Git blob hashes and regression fixture; no scripts from other skill vaults imported, no additional dependency or specialist skill. Actual Blender/Roblox results are UNVERIFIED until tested.

## 0.1.10 — 2026-11-30

- Synced `roblox-asset-workflow` from standalone source v3.3.0 (upstream PR #7) and updated its pinned Git blob manifest to `upstream/asset-v3.3.0.json`; source artifacts and file integrity are verified by CI.
- Added optional, lazy-loaded `references/uv-guided-texturing.md`: UV islands/layout, registered curvature and material-ID guides, style-conditioned albedo generation, in-Blender seam repair, editable masks and meaningful PBR/Roblox Studio import checks.
- Preserved all three specialist skill names, audit tools and native VFX/audio guidance; did not import any unseen third-party skill, add image API dependencies, or promise guaranteed AAA/one-shot textures. Roblox/game-device quality remains UNVERIFIED until tested on an asset.

## 0.1.9 — 2026-11-28

- Added a lazy-loaded Studio QA reference for `Trail`/`Beam` UV diagnosis using asymmetric U/V textures, texture mode/repeat checks, high-speed exhaust continuity, and ball/entity hybrid auras.
- Documented distance-based substeps as a conditional cure for disconnected particles at speed; no hardcoded sample counts, VFX color/lighting constants or claims of universal rotation/UV bugs.
- Expanded audio guidance with flexible start/loop/release cues, crossfade/loop checks, frequency and loudness QA, voice limiting/ducking for repeated triggers, and first-use playback tests. `PreloadAsync` does not imply permanent GPU/audio residency; avoid the false claim that strings are universally unsupported.
- Kept the existing multi-atlas, `BillboardGui`, mobile mip/first-use and Garage knowledge unchanged. The locally installed skill version reported by Gemini may be stale even though GitHub was current at v0.1.8; users must update local skill installations separately.
- Updated only `roblox-vfx-audio` lazy references and changelog; no `SKILL.md`, new UI skill, multi-agent guidance, build/config changes or SideRush game code.

## 0.1.8 — 2026-11-25

- Added off-center camera/parallax QA for world-space `BillboardGui` VFX: camera-relative `StudsOffset` depth is not the same as a camera-to-target ray; test viewport corners and use world-space ray-aligned positioning/`StudsOffsetWorldSpace` only when appropriate. Avoid universal size/offset formulas.
- Clarified that mobile texture streaming can degrade HD mip levels under ordinary/automatic quality, not just explicit reduced-effects mode. Compare HD/SD paths by actual device class, first-use sharpness, memory and timing rather than a fixed RAM cutoff.
- Documented isolated temporary visual warm-up rigs as a conditional option to prevent prewarming from taking gameplay slots; near-transparent warmups do not guarantee full-resolution mips or permanent GPU residency.
- Updated only two lazy-loaded VFX references and changelog, retaining all three `SKILL.md` and avoiding SideRush-specific constants. SideRush v104 mobile results have not been independently verified.

## 0.1.7 — 2026-11-25

- Documented a **reported SideRush tablet 60 Hz failure**: eight short high-resolution `ParticleEmitter` atlas phases could flicker despite passing Play Solo checks; no longer recommend two-emitter ping-pong as the general solution for many short phases.
- Added a conditional `BillboardGui`/`ImageLabel` multi-atlas option with elapsed-time frame selection, continuous rotation/pivot, slot/cleanup handling and 30/60 Hz QA. SideRush v103 Play Solo fixes for first-use blur and perspective were reported; **real tablet/PC confirmation remains UNVERIFIED**.
- Clarified that preload success does not guarantee high-resolution mipmap residency; check actual first-use sharpness and avoid unnecessary HD assets in reduced mode. Distinguished `ParticleEmitter.ZOffset` from `BillboardGui.StudsOffset`, without mandating a universal compensation formula.
- Added concise `Beam`/`Trail.TextureLength` and rotation-sign checks; retained native/3D alternatives, Garage preview, artistic calibration, existing skills and test suite unchanged. No project-specific constants or multi-agent workflow rules.

## 0.1.6 — 2026-11-24

- Incorporated SideRush Voidstorm v2 Studio-PC feedback into native VFX QA: calibrate `LightEmission`/Bloom across bright and dark arenas; `0.45` is project evidence, never a universal setting.
- Added Studio MCP/Open Cloud upload-directory permission and eventual asset availability checks, without promising a fixed CDN delay.
- Clarified performance reports: compare frame times and tails under representative load; identical capped FPS does not prove zero overhead. Mobile/online multiplayer remain unverified in the reported SideRush test.
- Kept Garage/ViewportFrame fallback, both VFX references, compact skill routing and other specialists unchanged.

## 0.1.5 — 2026-11-24

- Added an in-project SideRush lesson: Garage/shop `ViewportFrame` previews must not assume `ParticleEmitter`/`Beam`/`Trail` render like Workspace VFX; use a time-driven GUI atlas preview (`ImageLabel.ImageRectSize`/`ImageLabel.ImageRectOffset`) where appropriate.
- Require separate Garage and gameplay playback checks, plus honest `UNVERIFIED` labeling before real Studio tests. No changes to the standalone asset skill or the experimental Blender baking pipeline.

## 0.1.4 — 2026-11-24

- Added a compact pipeline selection guide in `roblox-vfx-audio/SKILL.md`: native/3D for reactive or multi-angle effects, baked flipbooks for short camera-facing bursts, hybrid for layered results.
- Noted that side-on 2.5D views favor predictable flipbook framing but do not guarantee mobile FPS; preserved two separate lazy-loaded references, existing QA and all other skills.

## 0.1.3 — 2026-11-24

- Added lessons reported from a real Blender Voidstorm 4×4 flipbook prototype: controlled Transparent/Emission shader mixing, premultiplied-alpha downsampling and noise-range/erosion checks; kept these as conditional guidance, not universal rules.
- Clarified that `ParticleEmitter` **OneShot ignores `FlipbookFramerate`** and plays over `Lifetime`; real Studio playback, multiplayer and mobile performance remain `UNVERIFIED`.
- Marked Blender-side prototype as externally reported rather than independently reproduced. No changes to other skills or audit code.

## 0.1.2 — 2026-11-23

- Added an **experimental**, lazy-loaded Blender/Unreal-to-Roblox flipbook baking reference under `roblox-vfx-audio` (one hero-effect trial; real Studio verification still required).
- Documented transparent RGBA/alpha pitfalls, deterministic frames and loops, 4×4 vs 8×8 resolution, Roblox playback limitations, mobile/performance checks and native 3D fallbacks.
- Kept Niagara optional, Blender preferred when accessible, and the existing native VFX, asset and director rules unchanged; no untested results claimed.

## 0.1.1 — 2026-11-22

- Added lazy-loaded director reference for character, item and environment animation, game cameras, MVP podiums and cinematics.
- Documented purposeful motion, delta-time-safe smoothing, coherent scene timelines, rig versus procedural animation and interruption-safe cleanup.
- Added visual and integration `PASS/FAIL/UNVERIFIED` criteria; pacing and tools are guidance, not invented Roblox engine limits.
- No new placeholder skill, no changes to existing assets, VFX/audio guidance, or Python audit tools.

## 0.1.0 — 2026-11-22

- Established a standalone multi-skill Agent Skills suite with three independent skills: `roblox-game-director`, `roblox-asset-workflow` and `roblox-vfx-audio`.
- Included the existing v3.2.0 asset-production guidance and audit tools without replacing the original repository; added portable suite discovery/structure tests and CI.
- Added a lightweight production director for vertical slices, task coordination and honest end-to-end acceptance.
- Created a VFX/audio specialist based on the native Roblox effects and sound design guidance, with no claim of studio/device validation.
- Deferred gameplay/Luau/UI skills until real tested implementations exist; no empty placeholder skills.
