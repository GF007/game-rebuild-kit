# Game Rebuild Kit

**English** | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

**Vision: analyze any game in one click and reconstruct its full implementation.**

- **Analyze:** trace the algorithms, data relationships and execution flow behind game behavior.
- **Reconstruct:** reproduce game systems from recovered evidence, covering logic, animation, physics and rendering.

This release provides an agent skill and worked examples. Universal one-click automation and complete reconstruction remain project goals.

## Case showcase

Watch the workbenches in action, then explore the interactive demos. Videos are samples captured at a point in time; the live demo may have changed.

### Featured · live render-pipeline inspection

https://github.com/user-attachments/assets/f7a09f37-7677-445d-859e-5addb5d745da

26.5 s · 4K · 25 fps · silent · 13 static character and outfit variants

### Rendering and image quality

<table>
<tr>
<td width="50%" valign="top"><a href="https://promilia-character-study.pages.dev/?character=skin-1010101"><img src="media/showcase/promilia.webp" alt="Azur Promilia" width="100%"></a><br><strong>Azur Promilia</strong><br>Scrub reconstructed render stages and inspect live buffers while moving the camera.<br><a href="https://promilia-character-study.pages.dev/?character=skin-1010101">Live demo</a></td>
<td width="50%" valign="top"><a href="https://remielle-motion-study.pages.dev/"><img src="media/character-debug.webp" alt="Remielle / ZZZ" width="100%"></a><br><strong>Remielle / ZZZ</strong><br>Compare five synchronized views including MRT0 / MRT3 and bloom; parameters are fitted and native equivalence is unverified.<br><a href="https://remielle-motion-study.pages.dev/">Live demo</a> · <a href="https://raw.githubusercontent.com/GF007/game-rebuild-kit/refs/heads/codex/initial-draft/media/character-debug-1080p.mp4">Download MP4</a></td>
</tr>
</table>

<details>
<summary><strong>Remielle / ZZZ · Demo video</strong> · 16 s · 1080p · 30 fps</summary>

https://github.com/user-attachments/assets/8cbf6070-7972-499e-b3ca-66c94ba9ff7f

</details>

### Characters and actions

<table>
<tr>
<td width="50%" valign="top"><a href="https://game-rebuild-study-b.pages.dev/"><img src="media/showcase/case-b.webp" alt="Case B · MH xx" width="100%"></a><br><strong>Case B · MH xx</strong><br>Explore Unreal actions, weapon attachments, animation states and the render pipeline.<br><a href="https://game-rebuild-study-b.pages.dev/">Live demo</a> · <a href="https://raw.githubusercontent.com/GF007/game-rebuild-kit/refs/heads/codex/initial-draft/media/showcase/case-b.mp4">Download MP4</a></td>
<td width="50%" valign="top"><a href="https://game-rebuild-study-c.pages.dev/"><img src="media/showcase/case-c.webp" alt="Case C · 燕云 xx" width="100%"></a><br><strong>Case C · 燕云 xx</strong><br>Try custom-engine combat, weapon changes, outfits, traversal and state inspection.<br><a href="https://game-rebuild-study-c.pages.dev/">Live demo</a> · <a href="https://raw.githubusercontent.com/GF007/game-rebuild-kit/refs/heads/codex/initial-draft/media/showcase/case-c.mp4">Download MP4</a></td>
</tr>
<tr><td width="50%" valign="top"><a href="https://game-rebuild-study-e.pages.dev/"><img src="media/showcase/case-e.webp" alt="Case E · DL xx" width="100%"></a></td><td width="50%" valign="top"><strong>Case E · DL xx</strong><br>Inspect Source 2 / AnimGraph2, on-demand characters, shooting and live state graphs.<br>Switch characters to inspect animation states and material buffers.<br><a href="https://game-rebuild-study-e.pages.dev/">Live demo</a> · <a href="https://raw.githubusercontent.com/GF007/game-rebuild-kit/refs/heads/codex/initial-draft/media/showcase/case-e.mp4">Download MP4</a></td></tr>
</table>

### Scenes and interaction

<table>
<tr>
<td width="50%" valign="top"><a href="https://game-rebuild-study-a.pages.dev/"><img src="media/showcase/case-a.webp" alt="Case A · 棕尘 xx" width="100%"></a><br><strong>Case A · 棕尘 xx</strong><br>Inspect a Unity SpriteAtlas scene, Spine interactions and rig bindings.<br><a href="https://game-rebuild-study-a.pages.dev/">Live demo</a> · <a href="https://raw.githubusercontent.com/GF007/game-rebuild-kit/refs/heads/codex/initial-draft/media/showcase/case-a.mp4">Download MP4</a></td>
<td width="50%" valign="top"><a href="https://game-rebuild-study-d.pages.dev/"><img src="media/showcase/case-d.webp" alt="Case D · jiao力xx" width="100%"></a><br><strong>Case D · jiao力xx</strong><br>Experiment with voxel destruction, construction and material inspection.<br><a href="https://game-rebuild-study-d.pages.dev/">Live demo</a> · <a href="https://raw.githubusercontent.com/GF007/game-rebuild-kit/refs/heads/codex/initial-draft/media/showcase/case-d.mp4">Download MP4</a></td>
</tr>
</table>

Cases A–E are independent, unofficial demonstrations for learning and technical research. Third-party content belongs to its respective rights holders; no commercial-use permission or complete equivalence to the original game is implied.

## What you can get

Use the skill to guide an agent toward the deliverable you request. Depending on the available target resources, tools and evidence, the result can include:

| Deliverable | What you can inspect or use |
|---|---|
| Evidence-backed analysis | Resource and behavior relationships, algorithms, parameter origins and unresolved questions, with evidence locators and reproducible checks |
| Interactive reconstruction | A runnable HTML/viewer with camera controls, material and post-processing output, and supported character/outfit selection; animation or secondary motion when requested and supported by recovered data |
| Animation and behavior workbench | Interactive stages or character actions with inspectable clips, bindings, constraints and attachments; requested state/pose views show input handling, transitions and timed events from actual execution |
| Live render-pipeline inspector | A stage list generated from actual renderer execution, a slider or selector for stage outputs, and views of color, depth, normals or post-processing buffers where available; inputs, outputs, dimensions, formats and relevant draw state are exposed alongside them |
| Verified quality and variant coverage | An audit of selected meshes, skinning, textures and required passes, plus matched comparisons that separate asset detail, anti-aliasing, alpha composition and output resolution |
| Portable delivery | A package with declared runtime dependencies, launch instructions, package-integrity checks and separate startup validation using only the delivered contents |

For a rendering task, this can mean opening a viewer, moving the camera, switching supported variants and inspecting intermediate buffers through to the final image. The inspector describes the reconstructed renderer's execution; cached inputs and display conversions are labeled. Static poses, animation support and recovered original-game behavior are reported separately.

For an animation task, you can inspect a stage or action, exercise hold/release/cancel sequences, and trace the resulting pose, movement and attachment changes. Recovered data, fitted timing and debug overrides remain distinguishable; checks cover behavior over time, not just a successful first frame.

These are task-specific outputs the agent builds and validates, not a viewer runtime bundled with this repository. Select the outputs you need; a focused analysis does not require every feature. See the [rendering](skills/game-analysis/references/field-guide.md#diagnose-the-final-image) and [animation/interaction](skills/game-analysis/references/field-guide.md#animation-and-interaction-reconstruction) guidance.

## Quick start

1. Ask your agent to read [SKILL.md](skills/game-analysis/SKILL.md).
2. Provide the game build or sample, the question, and the result you need.

> Use game-analysis to investigate this game behavior. State the question, choose the smallest useful evidence path, and explain what is established and what could change the conclusion.

For a viewer deliverable:

> Build an interactive character HTML viewer from this sample, with a live render-stage inspector and a portable package. Verify the selected asset quality, expose actual render/output dimensions, and report supported interactions and unresolved differences from the original game.

For animation or action behavior:

> Reconstruct one representative interaction or action sequence from this sample. Trace its animation bindings and state transitions, expose the relevant runtime state, and validate normal and interrupted sequences before extending to matching variants. Identify fitted or missing behavior.

For reuse, copy the entire `skills/game-analysis/` directory into a skill directory supported by your agent. Load the [field guide](skills/game-analysis/references/field-guide.md) when selecting tools, designing checks or reporting results.

The skill and field guide are maintained in English.

## Scope and requirements

| Item | Scope |
|---|---|
| Focus | Game logic, animation, physics, rendering and reconstruction audits |
| Requirements | No runtime dependencies for the skill itself; analysis tools depend on the target and question |
| Included | One skill, one field guide, four sanitized case notes and representative media |
| Not included | Extracted game assets, format decoders, a viewer runtime or an automated reconstruction system |
| Current evidence | Unity/Spine, Unreal, custom-engine and Source 2 case work, including iterative and transferred work; general effectiveness needs further evaluation |

Keep samples and task-specific scripts in local case directories. Select existing tools as needed; add shared code only when repeated use justifies it.

## Method case notes

These optional, sanitized references explain decisions and validation limits. Private evidence and game assets are not distributed; the cases are not independent cold-start benchmarks.

- [Unity / Spine interaction](skills/game-analysis/references/cases/unity-2d-interaction.md): frame/page bindings and staged interaction.
- [Unreal character actions](skills/game-analysis/references/cases/unreal-character-actions.md): animation mappings and changing attachments.
- [Custom-engine combat](skills/game-analysis/references/cases/custom-engine-combat.md): input buffering, root motion and shared-rig variants.
- [Source 2 shooter animation graph](skills/game-analysis/references/cases/source2-shooter-animgraph.md): layered state graphs, secondary cloth physics, cross-layer omission audits and large-roster variants.

## Method

1. Define the scope of each claim.
2. Trace inputs through computation and downstream use to the result.
3. Describe the supported behavioral contract; mark unknowns.
4. Validate against an independent reference.
5. Distinguish observations, deductions and fitted values.
6. Choose checks that resolve uncertainty; stop when the requested goal is met.

The game-specific focus is on **resource references, state over time, and downstream use of computed results**.

## Attribution

Inspired by the direct-CLI approach in [leanrea](https://github.com/aicodeking/leanrea), reviewed at commit `09ba4aa`. Upstream benchmark results are not performance claims for this repository.

The skill text is [MIT licensed](LICENSE). Third-party game content shown in the media and external tools retain their respective rights and licenses.
