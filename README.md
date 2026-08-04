<h1 align="center">Roblox FastFlags guide for Fishstrap</h1>
<p align="center">Verified and allowlisted FastFlags for Fishstrap on Windows.</p>

<p align="center">
  <b>Traducciones / Translations:</b>
  <a href="README.md">English</a> |
  <a href="README.es.md">Español</a> |
  <a href="README.zh.md">简体中文</a> |
  <a href="README.ru.md">Русский</a> |
  <a href="README.id.md">Bahasa Indonesia</a> |
  <a href="README.pt.md">Português</a>
</p>

## Table of contents

- [What is Fishstrap?](#what-is-fishstrap)
- [What are FastFlags?](#what-are-fastflags)
- [Confirmed active FFlags](#confirmed-active-fflags)
  - [Rendering & performance](#rendering--performance)
  - [Stability & VRAM](#stability--vram)
  - [UI & windowing](#ui--windowing)
- [Configuration presets](#configuration-presets)
  - [Preset 1: Low-end / integrated graphics](#preset-1-low-end--integrated-graphics)
  - [Preset 2: Balanced / mid-range](#preset-2-balanced--mid-range)
  - [Preset 3: Maximum graphics fidelity](#preset-3-maximum-graphics-fidelity)
- [In-depth topics](#in-depth-topics)
- [Framerate uncapping](#framerate-uncapping)
- [Security & anti-cheat risks](#security--anti-cheat-risks)
- [Deprecated FFlags](#deprecated-fflags)
- [Disclaimer & sources](#disclaimer--sources)

## What is Fishstrap?

Fishstrap is a Windows launcher for Roblox, forked from Bloxstrap. It includes a FastFlag editor, framerate uncapping via Global Basic Settings (GBS), Discord Rich Presence, cache cleaning, and channel switching. 

Config file path: `%UserProfile%\AppData\Local\Fishstrap\Modifications\ClientSettings\ClientAppSettings.json`

## What are FastFlags?

FastFlags (FFlags) are internal Roblox engine variables. Roblox enforces a local allowlist: only approved flags can be changed in configuration files. Unlisted flags are ignored by the client.

> [!IMPORTANT]
> This guide includes only flags currently on the allowlist.

## Confirmed active FFlags

### Rendering & performance

Flags for geometry detail, anti-aliasing, lighting, and rendering backends.

| Flag Name | Type | Value Range | What It Does |
| :--- | :--- | :--- | :--- |
| `DFIntCSGLevelOfDetailSwitchingDistance` | int | `0` - `10000` | Distance threshold for CSG model detail switching. Lower values reduce geometry detail for higher FPS. |
| `DFIntCSGLevelOfDetailSwitchingDistanceL12` | int | `0` - `10000` | Detail switching distance for Graphics Quality 1–2. |
| `DFIntCSGLevelOfDetailSwitchingDistanceL23` | int | `0` - `10000` | Detail switching distance for Graphics Quality 2–3. |
| `DFIntCSGLevelOfDetailSwitchingDistanceL34` | int | `0` - `10000` | Detail switching distance for Graphics Quality 3–4. |
| `FIntDebugForceMSAASamples` | int | `1`, `2`, `4`, `8` | Sets DirectX MSAA anti-aliasing sample count. |
| `DFFlagDebugPauseVoxelizer` | bool | `true` / `false` | Disables voxel lighting calculations. |
| `FFlagDebugSkyGray` | bool | `true` / `false` | Sets skybox color to solid gray and removes stars. |
| `FFlagDebugGraphicsPreferVulkan` | bool | `true` / `false` | Forces the Vulkan renderer. |
| `FFlagDebugGraphicsPreferD3D11` | bool | `true` / `false` | Forces the DirectX 11 renderer. |
| `FFlagDebugGraphicsPreferOpenGL` | bool | `true` / `false` | Forces the OpenGL renderer. |

### Stability & VRAM

Flags for texture memory usage.

| Flag Name | Type | Value Range | What It Does |
| :--- | :--- | :--- | :--- |
| `DFFlagTextureQualityOverrideEnabled` | bool | `true` / `false` | Enables manual texture resolution override. |
| `DFIntTextureQualityOverride` | int | `0` - `3` | Sets texture resolution: 0 (default), 1 (low), 2 (medium), 3 (max). |

> [!WARNING]
> Setting `DFIntTextureQualityOverride` to `3` on GPUs with 4GB VRAM or less can cause driver crashes. Use `1` or `2` on lower-VRAM hardware.

### UI & windowing

Flags for display scaling, motion settings, and fullscreen handling.

| Flag Name | Type | Value Range | What It Does |
| :--- | :--- | :--- | :--- |
| `FFlagHandleAltEnterFullscreenManually` | bool | `true` / `false` | Uses the engine instead of Windows DWM for Alt+Enter fullscreen toggles. |
| `DFFlagDisableDPIScale` | bool | `true` / `false` | Disables Windows DPI scaling for 1:1 pixel rendering. |
| `FIntGrassMovementReducedMotionFactor` | int | `0` - `100` | Sets grass movement animation scale. `0` disables grass animation. |

## Configuration presets

Apply these in Fishstrap's FastFlag editor or save them directly to:

```
%UserProfile%\AppData\Local\Fishstrap\Modifications\ClientSettings\ClientAppSettings.json
```

### Preset 1: Low-end / integrated graphics

For integrated GPUs (Intel UHD, Vega) or dedicated GPUs under 4GB VRAM.

```json
{
  "DFFlagTextureQualityOverrideEnabled": true,
  "DFIntTextureQualityOverride": 1,
  "DFIntCSGLevelOfDetailSwitchingDistance": 100,
  "DFIntCSGLevelOfDetailSwitchingDistanceL12": 75,
  "DFIntCSGLevelOfDetailSwitchingDistanceL23": 100,
  "DFIntCSGLevelOfDetailSwitchingDistanceL34": 150,
  "FIntGrassMovementReducedMotionFactor": 0,
  "FFlagHandleAltEnterFullscreenManually": true
}
```

### Preset 2: Balanced / mid-range

For mid-range GPUs (GTX 1650, RX 580 class) with 4–6GB VRAM.

```json
{
  "DFFlagTextureQualityOverrideEnabled": true,
  "DFIntTextureQualityOverride": 2,
  "DFIntCSGLevelOfDetailSwitchingDistance": 2000,
  "DFIntCSGLevelOfDetailSwitchingDistanceL12": 1000,
  "DFIntCSGLevelOfDetailSwitchingDistanceL23": 1500,
  "DFIntCSGLevelOfDetailSwitchingDistanceL34": 2500,
  "FIntDebugForceMSAASamples": 2,
  "FIntGrassMovementReducedMotionFactor": 50,
  "FFlagHandleAltEnterFullscreenManually": true,
  "DFFlagDisableDPIScale": true
}
```

### Preset 3: Maximum graphics fidelity

For GPUs with 8GB+ VRAM (RTX 3060+, RX 6700 XT+).

```json
{
  "DFFlagTextureQualityOverrideEnabled": true,
  "DFIntTextureQualityOverride": 3,
  "DFIntCSGLevelOfDetailSwitchingDistance": 10000,
  "DFIntCSGLevelOfDetailSwitchingDistanceL34": 10000,
  "FIntDebugForceMSAASamples": 8,
  "FFlagHandleAltEnterFullscreenManually": true,
  "DFFlagDisableDPIScale": true
}
```

## In-depth topics

<details>
<summary><strong>Geometry scaling and level of detail (LOD)</strong></summary>

Complex CSG models increase CPU and GPU load at long rendering distances.

Lowering `DFIntCSGLevelOfDetailSwitchingDistance` forces simpler geometry far from the camera. Physics hitboxes remain unchanged.

Tiered variables (`L12`, `L23`, `L34`) control distance thresholds per graphics quality level.

</details>

<details>
<summary><strong>Texture quality and VRAM management</strong></summary>

High-resolution textures can exceed available GPU memory, forcing Windows to page texture data to system RAM.

Set `DFFlagTextureQualityOverrideEnabled` to `true` and `DFIntTextureQualityOverride` to `1` or `2` to limit texture sizes and keep usage within VRAM limits.

</details>

<details>
<summary><strong>Display scaling and fullscreen settings</strong></summary>

**Fullscreen mode:** `FFlagHandleAltEnterFullscreenManually` switches Alt+Enter fullscreen handling from Windows DWM to the engine.

**DPI scaling:** `DFFlagDisableDPIScale` stops Windows from scaling the viewport, maintaining native display resolution.

</details>

<details>
<summary><strong>Renderer backends</strong></summary>

Roblox uses DirectX 11 by default on Windows. Fishstrap provides renderer options under **FastFlags > Rendering and graphics**:

- Renderer flags (`FFlagDebugGraphicsPreferVulkan`, `FFlagDebugGraphicsPreferD3D11`, `FFlagDebugGraphicsPreferOpenGL`) force specific backends.
- GPU selection must be set in **Windows Settings > System > Display > Graphics**, as `FStringDebugGraphicsPreferredGPUName` is blocked.

</details>

## Framerate uncapping

The `DFIntTaskSchedulerTargetFps` flag is removed from the allowlist.

Uncap or adjust framerates using Fishstrap's GBS editor:

1. Open Fishstrap.
2. Go to **Global Basic Settings**.
3. Set target FPS value (or `0` for uncapped).
4. Launch Roblox.

This edits `GlobalBasicSettings_13.xml` directly in Roblox's app data directory.

## Security & anti-cheat risks

Configuring allowlisted flags in `ClientAppSettings.json` is allowed. Circumventing the allowlist carries ban risks under Hyperion (Byfron).

Risks:
- **Cache file tampering (`IxpSettings.json`):** Editing or write-protecting cache files triggers tamper checks.
- **Memory modification:** Writing flags directly into process memory triggers automated detection.
- **Bypass utilities:** Software designed to inject unlisted flags is treated as an exploit.
- **Luau JIT (`FFlagLuauCodegen`):** Forcing JIT flags via memory modification triggers anti-tamper flags.

## Deprecated FFlags

These flags are no longer on the allowlist and have no effect in `ClientAppSettings.json`:

| Flag | Status |
| :--- | :--- |
| `DFIntTaskSchedulerTargetFps` | Removed. Use GBS editor instead. |
| `FFlagTaskSchedulerLimitTargetFpsTo2402` | Removed. |
| `FFlagGameBasicSettingsFramerateCap5` | Removed. |
| `FFlagDebugDisableTelemetryEventIngest` | Blocked. |
| `FFlagDebugDisableTelemetryEphemeralCounter` | Blocked. |
| `FStringDebugGraphicsPreferredGPUName` | Blocked. Use Windows Graphics settings. |
| `FLogNetwork` | Blocked. |
| `DFFlagEnableRequestAsyncCompression` | Blocked. |
| `FFlagMovePreRender` | Blocked. |
| `FFlagDisablePostFx` | Blocked. |
| `FIntRenderShadowIntensity` | Blocked. |
| `FStringPartTexturePackTable2022` | Blocked. |
| `FFlagRenderCheckThreading` | Blocked. |

## Disclaimer & sources

Allowlist rules are set by Roblox Corporation and can change between client updates.

[Roblox DevForum allowlist announcement](https://devforum.roblox.com/t/allowlist-for-local-client-configuration-via-fast-flags/3966569)
