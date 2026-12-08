# Image-reference modeling: calibrated QA gates

Use for a **3D model constructed from one or more images** when silhouette, dimensions and recognizable proportions matter. These are optional production gates, not a prescribed number of prompts/renders. Inspired by the MIT-licensed `blender-image-to-3d` workflow in the Yorus vault (originally from Majid Manzarpour); no external scripts or skill content have been bundled. Works with Blender MCP, local `bpy`, or comparable tools. Follow `REF`, `LOCK`, `SAFE`, `RBX` and `VERIFY` in `../SKILL.md`.

## Reference calibration before detail

1. Classify each image: orthographic front/side/top, perspective photograph, stylized concept or mixed turnaround. Record visible landmarks, scale cues, likely focal length/camera angle, target gameplay camera, and **which sides/dimensions must be inferred**. Conflicting references need an explicit priority; do not pretend a single image proves the back or underside.
2. Decide real asset dimensions and component pivots from the brief; record a compact measurement sheet (e.g. car wheelbase/roof/wheel diameter, character head-to-body proportions, door height or prop profile). Distinguish measured ratios from assumptions. Set one coordinate/scale convention for modeling and export, then verify it in Roblox Studio rather than imposing a universal axis-rotation correction.
3. Establish stable comparison cameras in Blender, including at least one matched to the reference when the source permits it. Use clay/silhouette previews at **real gameplay pixel size** as well as readable inspection renders. Save camera settings and comparisons alongside the editable master so a later revision can be checked against the same views.

## Three lightweight gates

- **G1 — Silhouette/blockout:** compare reference vs generated model before adding detail. Use identical crop/camera framing, measured landmark ratios and, where useful, mask overlap such as silhouette IoU. Beware that bounding-box alignment can hide wrong scale or position: include at least one **world-registered / fixed-framing** comparison when source measurements permit. Perspective art without reliable calibration warrants visual and ratio checks, not falsely precise 3D error scores.
- **G2 — Forms/materials:** compare 3–5 high-value landmarks from front, side, rear and three-quarter views when available. Repair substantial mismatches **in geometry first**; details, painted shadows and high-res textures must not camouflage incorrect shape. Inspect materials under moving neutral light and at actual gameplay size; preserve approved color/shape decisions.
- **G3 — GAME delivery:** inspect the evaluated, triangulated export rather than only the HQ .blend; check part boundaries, sockets, UVs, textures, transforms, material groups and per-mesh Roblox budgets. Reimport through the real Studio importer when possible and inspect gameplay camera / day-night readability and device performance. A Blender render is not a Studio PASS.

## Measurement discipline

- Tools may produce a contact sheet with source image, matching-camera render, overlay, mask comparison, width profile and gameplay-pixel strip. Prefer **meaningful, repeatable numbers** (e.g. wheelbase ratio, roof height, overlap) to subjective claims of 'perfect.' Pick tolerances based on the asset and intended view, not an imposed universal IoU or percentage.
- Save inputs, versioned Blender scripts/settings, review outputs, assumptions and unresolved disagreements. When using auto-generated masks, remove labels/UI/background that are not part of the modeled subject; otherwise metrics become misleading.
- Do not require heavy numeric comparisons for every small prop. Apply this gate when a reference match materially matters, especially on hero vehicles/characters, recognizable architecture or approved revisions.

## Optional modeling engine boundary

- Blender remains the primary **full-asset** authoring and inspection tool for texturing, UVs, rigs, animation and final validation. Lightweight procedural solid-modeling engines can be evaluated for simple watertight/static geometry, but must pass the same GAME export and Studio checks.
- In **Sculta v0.4.6**, importing an existing `.glb` preserves geometry and certain PBR factors but **drops imported image textures, UV coordinates, skeletons and animation**; its `.blend` export uses a local Blender bridge. It is an optional untested producer for *new static parts*, **not** a safe round-trip editor of accepted textured/rigged assets. Do not auto-install or execute third-party code just because a skill mentions it. Source: https://github.com/wrong-nebula/sculta/blob/main/docs/reference/language-and-formats.md

## PASS / FAIL / UNVERIFIED

- **PASS (reference comparison):** archived views/measurements clearly show intended silhouette and ratios within the project's justified tolerances; inferred features are labeled.
- **PASS (Studio):** actual imported GAME mesh retains correct size, orientation, materials and gameplay readability on the checked client.
- **FAIL:** false scale hidden by recropping, salient reference mismatch, unintentionally changed accepted silhouette, broken pivot/UV/texture or over-budget per-mesh export.
- **UNVERIFIED:** unrun Blender compare, round-trip import, Roblox Studio checks, performance or device tests. An automatically computed overlap from one angle does not prove a full 3D match.

Further source: https://github.com/yorusd1/yoruskills/tree/main/skills/blender-image-to-3d · https://github.com/yorusd1/yoruskills/blob/main/SOURCES.md
