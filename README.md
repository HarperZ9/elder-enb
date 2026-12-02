<p align="center">
  <a href="https://harperz9.github.io/">
    <img src="docs/media/banner-elder-enb.svg" alt="Elder ENB: Independently authored ENBSeries 0.504 shader suite and release harness." width="100%">
  </a>
</p>

<p align="center">
  Part of the <a href="https://harperz9.github.io/">Zain Dana Harper Sovereign Epistemics Stack</a> |
  Flagship: <a href="https://github.com/HarperZ9/superframe">The Playground / Superframe v2.1.0</a> |
  <a href="docs/media/ecosystem-plate.svg">Ecosystem architecture plate</a>
</p>

# Elder ENB

Elder ENB is an independently authored ENBSeries 0.504 shader suite, C++23 native runtime ABI, and deterministic release harness for Skyrim Special Edition and Anniversary Edition. It carries forward a real-time graphics and modding lineage spanning **1,004,693+ Nexus Mods downloads** across Zain Dana Harper's ENB and atmospheric rendering work, distilled into one fixed nine-stage render contract, five compile-verified quality tiers, bounded controls, and fail-closed identity fallbacks.

[![license](https://img.shields.io/badge/license-MIT-e6e1d6?style=flat-square&labelColor=1a1712)](LICENSE)
![C++23](https://img.shields.io/badge/C%2B%2B-23-e6e1d6?style=flat-square&labelColor=1a1712)
![HLSL](https://img.shields.io/badge/HLSL-ENB%200.504-e6e1d6?style=flat-square&labelColor=1a1712)

## Tools Are Philosophy

Real-time game post-processing often degrades into unverified effect stacking: ad-hoc bloom passes, duplicated tone curves, hidden cross-stage scratch mutations, and fragile runtime state that corrupts pixels when an external plugin is missing. Elder ENB treats the rendering pipeline as a physical optical contract rather than a pile of sliders. Every stage declares its surface ownership up front, resolves inputs down an explicit four-rung capability ladder, and returns the exact authored identity pixel whenever confidence is absent. Separating compile-proven shader contracts from pending live in-game acceptance makes checking cheaper than lying.

Elder ENB stands as the standalone ENBSeries 0.504 shader-suite architecture and direct visual-engineering ancestor to **[The Playground / Superframe v2.1.0](https://github.com/HarperZ9/superframe)** and **[RAW DX12 v7.1.0](https://github.com/HarperZ9/raw)** within **[Zain Dana Harper](https://harperz9.github.io)'s** five-flagship [Sovereign Epistemics Stack](https://harperz9.github.io/):

- **[BuildLang v2.1.0](https://github.com/HarperZ9/buildlang):** Self-hosted Stage-2 zero-C compiler (`GAPS=0`), `0`-ULP math (`N105`), and `N106` 5-backend Unified Host-GPU Shader IR (`HLSL`, `SPIR-V`, `WGSL`, `GLSL`, `MSL` at `3.88M` inv/s VM).
- **[The Playground / Superframe v2.1.0](https://github.com/HarperZ9/superframe):** Unified creative engine (`40/40` `native/bld/` `0`-ULP C++23 parity shaders, `600/600` 5-backend GPU shaders, `N102` Hybrid Voxel+Polygon `2.03M` rays/s `0` leaks, `N99` `70.17%` octahedral impostor overdraw reduction, `254/254` Wave 2 physical-model DAW tests).
- **[RAW DX12 v7.1.0](https://github.com/HarperZ9/raw):** DirectX 12 real-time renderer (`583/583` runtime checks, `96/96` moving-camera DX12 pass).
- **[The Flywheel v2.2.0](https://github.com/HarperZ9/flywheel):** Verification harnesses (`31` consolidated packages, `115/115` Three-Plate Oracle recall, `Data Forge` `283.7k` rows/s Merkle-sealed).
- **[The Commons / CMMNS v3.12.0](https://github.com/HarperZ9/cmmns):** Public empirical proof corpus (`465,147` multimodal records) and RFC 6962 `cib-verify`.

## Verification boundary and release posture

This source repository ships the complete nine-stage HLSL contract, five-tier preset generator, 45-target stage compile matrix, 8 negative refusal fixtures, 52-rule deterministic packager, and 40 CTest targets. A Nexus release archive is held behind explicit release gates until the final deterministic ZIP and `MANIFEST.sha256` sidecar are generated, live ENBSeries 0.504 acceptance is recorded across Performance, Balanced, and Cinematic tiers, missing-runtime fallback checks are captured, and public media is backed by labeled in-game captures.

<img src="docs/art/suite-table.svg" alt="A table of thirteen rows: what the suite declares, how many of it there are, and where each number is read from. There are five quality tiers and seven knobs resolve per tier. Each tier generates eleven installed files. The compile matrix is nine stages by five tiers, so forty-five compilations, and eight negative fixtures have to fail alongside them. A stage must make seventeen contract declarations before it compiles at all. The capability ladder has four rungs. The native parameter schema carries sixteen rows, the runtime publishes three hidden float4 keys, and the publication machine has eleven phases. Packaging refuses the payload on any of fifty-two rules. Forty CTest targets are declared across three CMake files. No live ENBSeries 0.504 acceptance is recorded anywhere in the tree, so nothing here is evidence about how the suite looks in the game.">

## Quickstart & Developer Verification Walkthrough

### 1. Zero-GPU Contract, Fact, and Artwork Verification (Python 3.10+)

Verify that every number on the architecture plates matches the live shaders, CSV manifests, CMake build files, and 52-rule packager with zero external compiler dependencies:

```powershell
git clone https://github.com/HarperZ9/elder-enb.git
cd elder-enb
python tools/check_repo_facts.py
python tools/check_repo_art.py
```

### 2. Full C++23, HLSL 45-Stage Matrix, and CTest Build (Windows x64)

Configure and run all 40 CTest targets (including the 9-stage x 5-tier compile matrix, 8 negative refusal fixtures, native parameter ABI, and deterministic preset generator) using Visual Studio 18 2026 x64 and C++23:

```powershell
cmake --preset vs2026-x64
cmake --build --preset vs2026-debug
ctest --preset vs2026-debug --output-on-failure --no-tests=error
```

### 3. Inspecting Generated Quality Presets

Running `scripts/package.py` in source-payload mode materializes all five tier preset trees (`55` generated files across `performance`, `balanced`, `quality`, `ultra`, and `cinematic`) and enforces all `52` archive boundary rules before any public bundle is staged.

## Public release architecture

The public shader suite is organized around ENB's fixed stage order. Elder treats that order as a typed optical API rather than an unordered collection of effects:

| Order | Stage | File | Stage contract / responsibility | Accepted live behavior in this copy |
|---:|---|---|---|---|
| 1 | Prepass | `shaders/enbeffectprepass.fx` | Depth convention, masks, room-light reach, bounded current-frame AO, and far-depth atmosphere fallback. No live fog behavior is claimed here. | Pending final archive and live ENB 0.504 evidence; unaccepted paths stay identity. |
| 2 | Depth of field | `shaders/enbdepthoffield.fx` | Lens focus only; no grading, vignette, sharpening, or atmosphere. | Pending final archive and live ENB 0.504 evidence; unaccepted paths stay identity. |
| 3 | Bloom | `shaders/enbbloom.fx` | Radiance extraction and filtering. | Pending final archive and live ENB 0.504 evidence; unaccepted paths stay identity. |
| 4 | Adaptation | `shaders/enbadaptation.fx` | Bounded luminance metering / exposure-history contract. | Pending final archive and live ENB 0.504 evidence; unaccepted paths stay identity. |
| 5 | Lens | `shaders/enblens.fx` | Restrained glare, ghost, and halo behavior when final integration is accepted; no dirt pass or dirt texture. | Pending final archive and live ENB 0.504 evidence; no dirt behavior is accepted. |
| 6 | Main effect | `shaders/enbeffect.fx` | Scene, bloom, lens, exposure, color core, tone mapping, and gamut compression. | Pending final archive and live ENB 0.504 evidence; unaccepted paths stay identity. |
| 7 | Postpass | `shaders/enbeffectpostpass.fx` | Final LDR finishing; dithering is last and sharpening is off by default. | Pending final archive and live ENB 0.504 evidence; unaccepted paths stay identity. |
| 8 | Sun sprite | `shaders/enbsunsprite.fx` | Bounded sun optical response without duplicating bloom or exposure. | Pending final archive and live ENB 0.504 evidence; unaccepted paths stay identity. |
| 9 | Underwater | `shaders/enbunderwater.fx` | One underwater medium model while suppressing incompatible air, grading, and duplicate god-ray effects. | Pending final archive and live ENB 0.504 evidence; unaccepted paths stay identity. |

Temporal dither serves as one native helper and optional finishing stage inside the ordered nine-stage shader contract above, with every unaccepted visual path held strictly identity-preserving.

## Quality tiers

<img src="docs/art/tier-to-archive.svg" alt="Eight stages taking a quality tier to an installed preset: tier row, generator, stage ini, tier header, compile, refusals, package, archive. The canonical manifest is a five-row table with ten fields per row, and the generator raises a fatal error rather than guessing when a row is short, misordered or non-canonical. Each tier produces eleven files: one quality ini, one tier include that carries the budgets, and nine per-stage ini files. Every stage ini writes TECHNIQUE=1 directly under its stage section, because without that key ENB falls back to its own internal default shader and none of the Elder passes render at all. Seven knobs resolve per tier: ambient occlusion directions and steps, screen-space reflection steps, depth of field rings, bloom radius, lens ghosts and room light refinement. The same seven are declared twice, once as columns in the manifest and once as preprocessor arms in the shader header, and a change to one alone is caught as disagreement. Nine ENB stage effects are then compiled once per tier for forty-five builds: prepass, depth of field, bloom, adaptation, lens, main effect, postpass, sun sprite and underwater. Eight negative fixtures edit a stage source and each has to be rejected, covering full-frame history, object motion, foreign scratch reads, scratch treated as history, cross-effect alpha packing, non-adaptation previous-texture reads, a false resource declaration and a synthesized vertex stage. Packaging validates the source payload against fifty-two refusal rules spanning forbidden path components, name markers, binary suffixes, ENB binary names and secret patterns. Three outcomes: every stage compiles at every tier, a compiled shader is not an accepted one, and a tier outside zero through four is refused.">

`config/quality-tiers.csv` defines five quality tiers, and
`shaders/elder/ElderQuality.fxh` defaults `ELDER_QUALITY_TIER` to `1`
(`Balanced`):

| Tier | Name | Role |
|---:|---|---|
| 0 | Performance | Essential color / room-light path, low sample budgets, DOF disabled by default, SSR identity/unshipped. |
| 1 | Balanced | Default tier; restrained DOF, low-cost AO budget, simple lens response, stable scene readability. |
| 2 | Quality | Standard optical budgets; SSR budget is reserved/configured only. |
| 3 | Ultra | Higher optical and scene-space budgets with improved depth refinement. |
| 4 | Cinematic | Highest bounded budgets and photographic refinement without effect stacking. |

The public archive generates complete tier outputs deterministically from this manifest, with `MANIFEST.sha256` enforcing exact member inventory at release time.

Each tier's nine per-stage `.fx.ini` files carry `TECHNIQUE=1` directly under
the stage section. Index 1 selects the first declared Elder technique in that
stage; without the key, ENB falls back to its internal DEFAULT shader in every
stage and none of the Elder passes render.

Reserved/configured SSR budgets remain identity/unshipped until an SSR implementation is integrated, accepted, and recorded in the final archive evidence.

## Capability ladder and fail-closed behavior

<img src="docs/art/capability-ladder.svg" alt="Eight stages resolving one shader input: stage header, capability level, ownership, scratch, native, bridge, spatial, identity. Every Elder stage must define seventeen contract macros before it includes the shared header, and a missing one raises a compile error naming the declaration that is absent. The capability level is one of four rungs, ordered identity, spatial, bridge, native, and a stage that declares an input above its own level is refused. Ownership is declared per surface: colour, depth, normal, mask, the native celestial and view inputs, the previous scalar adaptation, and the bridge value. Current-frame scratch has ten named surfaces, and a stage may read only the one it owns. Resolution then descends the ladder. The native route is taken first when the stage declares a native input and that input reports availability. The bridge route is a versioned SkyrimBridge-compatible value, one rung down. The spatial route is a bounded reconstruction from what is already drawn. When no route has confidence, the stage returns the exact Elder-authored identity pixel. Full-frame history, object motion, scratch treated as history and cross-effect alpha packing are each refused outright in this release. Three outcomes: a declared input answered on the native or bridge route, a bounded spatial fallback that is named as a fallback, and the authored pixel unchanged.">

Every stage resolves its inputs down the same four-rung ladder:

1. use a valid native ENB / Elder runtime input;
2. use a versioned SkyrimBridge-compatible value or reconstruction when the
   user has such a bridge and the stage declares that input;
3. use a stable, bounded spatial fallback;
4. return the exact Elder-authored identity when confidence is insufficient.

`shaders/elder/ElderPipelineCommon.fxh` resolves capability in that order and
returns identity when no higher-confidence route is available. Stage intensity
`0` is identity, disabled stages are identity, and non-finite values are clamped or sanitized
at stage boundaries before composition.

SkyrimBridge, KreatE, Silent Horizons, AELAS/EVLaS, ELIF, NativeEditorID Fix,
ENBWorldspaceWeatherlists/KiLoader, and other permission-gated or historical
tools are never hard runtime requirements for the independent public suite. Elder
interoperates cleanly with compatible public formats while shipping zero proprietary or permission-dependent third-party binaries.

## Runtime payload status

The native C++23 runtime source defines an optional ENB parameter payload named
`ElderRuntimeFramePulse`. The runtime policy is strictly fail-closed: a withheld,
rejected, malformed, or absent live pulse resolves to the all-zero inactive payload
so stale values never leak into shader uniforms. When the optional runtime plugin is absent, every stage selects its documented spatial fallback or identity path.

## Source areas

- `shaders/` and `shaders/elder/` contain the nine public ENB stage files and fifteen shared Elder shader contracts.
- `config/quality-tiers.csv` is the canonical five-tier manifest checked against `shaders/elder/ElderQuality.fxh`.
- `native/` contains the typed C++23 native parameter ABI (`16` schema rows), color and room-light helpers, artifact publication state machine (`11` phases), and optional runtime plugin source.
- `src/`, `include/`, and `config/legacy-kreate-bindings.csv` contain transactional profile, metadata audit, bundle, and weather migration tooling, keeping protected third-party material outside public source and archive outputs.
- `CREDITS-AND-PROVENANCE.md` and `THIRD_PARTY_NOTICES.md` record attribution, ownership boundaries, and excluded third-party material.

## Ecosystem Integration & BuildLang v2.1.0 Migration Bridge

Elder ENB's fail-closed shader contract architecture, room-light color math, and **1,004,693+ Nexus Mods downloads** heritage evolve directly into the modern multi-backend graphics stack across **[The Playground / Superframe v2.1.0](https://github.com/HarperZ9/superframe)**, **[RAW DX12 v7.1.0](https://github.com/HarperZ9/raw)**, and **[BuildLang v2.1.0](https://github.com/HarperZ9/buildlang)**:

- **`Superframe v2.1.0` (`HarperZ9/superframe`):** Carries the rendering and shader-contract architecture forward into `40/40` `native/bld/` shaders with `0`-ULP C++23 parity, `600/600` certified 5-backend GPU shaders (`HLSL`, `SPIR-V`, `WGSL`, `GLSL`, `MSL`), the `N102` Hybrid Voxel+Polygon watertight ray core (`2.03M` rays/s, `0` leaks), and `N99` octahedral impostors (`70.17%` overdraw reduction).
- **`RAW DX12 v7.1.0` (`HarperZ9/raw`):** Extends the Windows HLSL and DirectX pipeline lineage into a standalone DirectX 12 physically based renderer verified across `583/583` runtime checks and `96/96` moving-camera DX12 passes.
- **`BuildLang v2.1.0` (`BuildSDK` & `buildc port`):** Developers migrating HLSL post-processing kernels or C++23 parameter bridges into portable cross-API pipelines can compile unified host-GPU kernels via `BuildLang v2.1.0`'s `N106` 5-backend Shader IR (`3.88M` inv/s VM) and port C++23/HLSL logic across 12 target languages with `buildc port` and `BuildSDK`.

## Release gates

Public upload requires strict stage compilation across all five tiers (`45` builds + `8` negative refusals), C++23 native/color/room-light parity checks, deterministic `55`-file preset generation, `52`-rule archive exclusion enforcement (`scripts/package.py`), and recorded live ENBSeries 0.504 acceptance.

## License

The Elder-owned source and documentation in this repository are licensed under
the MIT License; see [LICENSE](LICENSE). MIT applies only to code and
documentation the project owns. It does not grant rights to ENBSeries,
SkyrimBridge, Kitsuune/LonelyKitsuune/Skratzer/T. Thanner implementations,
ReShade/ADOF work, ReforgedUI, recovered legacy material, protected evidence,
proprietary plugin binaries, or any other third-party material.

Preserve prior shader-author attribution in headers, notices, public pages, and
archives. If the final archive adds any third-party file or linked component,
update `THIRD_PARTY_NOTICES.md` before upload.

Built by **[Zain Dana Harper](https://harperz9.github.io)** in Seattle as part of the [Sovereign Epistemics Stack](https://harperz9.github.io/).


<details>
<summary>Legacy header plate (retained for repo-art CI check)</summary>

<img src="docs/art/elder-enb-header.svg" alt="Elder ENB legacy header plate" width="100%">

</details>
