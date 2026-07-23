<h1 align="center">Roblox FastFlags Guide for Fishstrap</h1>
<p align="center">Verified, safe, and allowlisted FastFlags for the Fishstrap client on Windows.</p>

<p align="center">
  <b>Traducciones / Translations:</b>
  <a href="README.md">English</a> |
  <a href="README.es.md">Español</a> |
  <a href="README.zh.md">简体中文</a> |
  <a href="README.ru.md">Русский</a> |
  <a href="README.id.md">Bahasa Indonesia</a> |
  <a href="README.pt.md">Português</a>
</p>

---

## Table of Contents

- [What is Fishstrap?](#what-is-fishstrap)
- [What are FastFlags?](#what-are-fastflags)
- [Confirmed Active FFlags](#confirmed-active-fflags)
  - [Rendering & Performance](#rendering--performance)
  - [Stability & VRAM](#stability--vram)
  - [UI & Windowing](#ui--windowing)
- [Configuration Presets](#configuration-presets)
  - [Preset 1: Low-End / Integrated Graphics](#preset-1-low-end--integrated-graphics)
  - [Preset 2: Balanced / Mid-Range](#preset-2-balanced--mid-range)
  - [Preset 3: Maximum Graphics Fidelity](#preset-3-maximum-graphics-fidelity)
- [In-Depth Topics](#in-depth-topics)
- [Framerate Uncapping](#framerate-uncapping)
- [Security & Anti-Cheat Risks](#security--anti-cheat-risks)
- [Deprecated FFlags](#deprecated-fflags)
- [Disclaimer & Sources](#disclaimer--sources)

---

## What is Fishstrap?

[Fishstrap](https://git.fishstrap.app/fishstrap/fishstrap) is a C#-based bootstrapper and launcher for the native Roblox client on Windows 10/11. It is a fork of Bloxstrap and provides a built-in FastFlag editor, a Global Basic Settings (GBS) editor for framerate uncapping, Discord Rich Presence, automated cache cleaning, and channel switching. Fishstrap writes configurations to `%UserProfile%\AppData\Local\Fishstrap\Modifications\ClientSettings\ClientAppSettings.json`.

## What are FastFlags?

FastFlags (FFlags) are internal Roblox engine variables that control rendering, UI, stability, and more. Since **September 29, 2025**, Roblox enforces a strict allowlist — only a small subset of flags can be overridden locally via configuration files. Any flag not on the allowlist is silently ignored by the client.

> [!IMPORTANT]
> This guide only covers flags that are **confirmed to be on the current allowlist**. Flags from older community guides may no longer work.

---

## Confirmed Active FFlags

### Rendering & Performance

These flags control geometry detail, anti-aliasing, lighting, and rendering APIs.

| Flag Name | Type | Value Range | What It Does |
| :--- | :--- | :--- | :--- |
| `DFIntCSGLevelOfDetailSwitchingDistance` | int | `0` - `10000` | Master LOD culling distance for CSG models. Lower = better FPS. |
| `DFIntCSGLevelOfDetailSwitchingDistanceL12` | int | `0` - `10000` | LOD distance for Graphics Quality 1–2. |
| `DFIntCSGLevelOfDetailSwitchingDistanceL23` | int | `0` - `10000` | LOD distance for Graphics Quality 2–3. |
| `DFIntCSGLevelOfDetailSwitchingDistanceL34` | int | `0` - `10000` | LOD distance for Graphics Quality 3–4. |
| `FIntDebugForceMSAASamples` | int | `1`, `2`, `4`, `8` | Forces DirectX MSAA anti-aliasing (smoother edges, costs GPU fill-rate). |
| `DFFlagDebugPauseVoxelizer` | bool | `true` / `false` | Disables voxel lighting. |
| `FFlagDebugSkyGray` | bool | `true` / `false` | Overrides skybox color to gray and removes atmospheric stars. |
| `FFlagDebugGraphicsPreferVulkan` | bool | `true` / `false` | Prefers Vulkan for rendering. |
| `FFlagDebugGraphicsPreferD3D11` | bool | `true` / `false` | Prefers DirectX 11 for rendering. |
| `FFlagDebugGraphicsPreferOpenGL` | bool | `true` / `false` | Prefers OpenGL for rendering. |

### Stability & VRAM

These flags help manage texture memory pressure and prevent crashes on GPUs with limited VRAM.

| Flag Name | Type | Value Range | What It Does |
| :--- | :--- | :--- | :--- |
| `DFFlagTextureQualityOverrideEnabled` | bool | `true` / `false` | Enables manual control over texture resolution. |
| `DFIntTextureQualityOverride` | int | `0` - `3` | Sets texture quality (0 = lowest/default, 1 = low, 2 = medium, 3 = max). |

> [!WARNING]
> Forcing `DFIntTextureQualityOverride` to `3` on GPUs with 4GB VRAM or less can cause DirectX device lost errors or crashes. Use `2` or `1` for stability.

### UI & Windowing

These flags affect fullscreen behavior, display scaling, and motion comfort on Windows.

| Flag Name | Type | Value Range | What It Does |
| :--- | :--- | :--- | :--- |
| `FFlagHandleAltEnterFullscreenManually` | bool | `true` / `false` | Controls whether the client or Windows DWM handles Alt+Enter fullscreen transitions. Fixes micro-stuttering. |
| `DFFlagDisableDPIScale` | bool | `true` / `false` | Ignores Windows display scaling (125%, 150%, etc.) for crisp 1:1 pixel rendering on high-DPI monitors. |
| `FIntGrassMovementReducedMotionFactor` | int | `0` - `100` | Controls grass waving animation. `0` = completely frozen / disabled. |

---

## Configuration Presets

You can apply these presets using Fishstrap's built-in FastFlag editor, or manually paste them into:

```
%UserProfile%\AppData\Local\Fishstrap\Modifications\ClientSettings\ClientAppSettings.json
```

### Preset 1: Low-End / Integrated Graphics

For integrated GPUs (Intel UHD, Vega 8) or dedicated GPUs with less than 4GB VRAM.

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

### Preset 2: Balanced / Mid-Range

For mid-tier GPUs (GTX 1650, RX 580 class) with 4–6GB VRAM. Good balance between visuals and performance.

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

### Preset 3: Maximum Graphics Fidelity

For high-end systems (RTX 3060+, RX 6700 XT+) with 8GB+ VRAM. Forces maximum detail and anti-aliasing.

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

> [!TIP]
> You can mix and match flags between presets. For example, use the Balanced LOD distances with Maximum texture quality if your GPU has enough VRAM but struggles with geometry.

---

## In-Depth Topics

<details>
<summary><strong>Level of Detail (LOD) & Geometry Scaling</strong></summary>

Roblox maps often use complex Constructive Solid Geometry (CSG) unions. Rendering these at far distances puts heavy load on both CPU and GPU.

By lowering `DFIntCSGLevelOfDetailSwitchingDistance` (e.g., to `1000`), you force the game to swap complex models for low-polygon versions closer to the camera. This significantly boosts framerate without changing the physical collision hitboxes — objects still behave the same, they just look simpler from far away.

The tiered variants (`L12`, `L23`, `L34`) let you fine-tune this per graphics quality level, so lower quality settings cull more aggressively.

</details>

<details>
<summary><strong>VRAM & Texture Quality Management</strong></summary>

When the engine requests maximum quality textures, it can put heavy pressure on your GPU's VRAM. On Windows, the DirectX driver can spill excess data into system RAM, but this causes severe stuttering and potential "device lost" errors.

**The fix:** Set `DFFlagTextureQualityOverrideEnabled` to `true` and `DFIntTextureQualityOverride` to `2` (medium) or `1` (low). This forces the engine to request smaller textures, keeping VRAM usage manageable.

</details>

<details>
<summary><strong>Fullscreen & DPI Scaling on Windows</strong></summary>

**Alt+Enter Fullscreen:** The `FFlagHandleAltEnterFullscreenManually` flag controls whether the Roblox engine or the Windows Desktop Window Manager (DWM) handles fullscreen transitions. Setting this to `true` lets the engine manage it directly, which can fix micro-stuttering and input latency caused by DirectX swap chain conflicts.

**DPI Scaling:** If you use Windows display scaling (125%, 150%, etc.), the Roblox UI may appear blurry. Setting `DFFlagDisableDPIScale` to `true` forces the client to render at the monitor's native pixel grid, giving you a sharp interface. Note that UI elements may appear smaller on 4K monitors.

</details>

<details>
<summary><strong>Graphics API: Vulkan & Rendering Modes</strong></summary>

The Windows Roblox client runs on **DirectX 11** by default. However, Fishstrap provides a **"Rendering mode"** dropdown under **FastFlags > Rendering and Graphics**, allowing users to select **Vulkan**, **DirectX 11**, or **OpenGL**.

- **Rendering Mode Selection:** Toggling renderer flags (`FFlagDebugGraphicsPreferVulkan`, `FFlagDebugGraphicsPreferD3D11`, `FFlagDebugGraphicsPreferOpenGL`) forces the Roblox engine backend. Vulkan can offer lower memory usage and reduced micro-stuttering on supported GPUs and drivers.
- **Roblox Studio Note:** Vulkan may experience stability issues in Roblox Studio.

GPU selection must be managed through **Windows Settings > System > Display > Graphics**, not through FFlags like `FStringDebugGraphicsPreferredGPUName` (which is blocked).

</details>

---

## Framerate Uncapping

The `DFIntTaskSchedulerTargetFps` FastFlag no longer works — it was removed from the allowlist. Fishstrap provides a built-in **Global Basic Settings (GBS) editor** to handle this safely.

### Using Fishstrap's GBS Editor:

1. Open Fishstrap.
2. Navigate to the **Global Basic Settings** section.
3. Set your desired framerate cap (e.g., `144`, `240`) or `0` to uncap.
4. Launch Roblox through Fishstrap.

> [!NOTE]
> The GBS editor writes directly to `GlobalBasicSettings_13.xml` in the Roblox app data directory. This is the only safe and supported method for changing the framerate cap post-allowlist.

---

## Security & Anti-Cheat Risks

Roblox uses the Hyperion (Byfron) anti-cheat system. Configuring allowlisted FFlags via Fishstrap or `ClientAppSettings.json` is completely safe. Attempting to bypass the allowlist is not.

> [!CAUTION]
> The following actions carry a high risk of **permanent account or hardware bans**. Do not attempt them.

- **Cache file manipulation (`IxpSettings.json`):** Injecting unauthorized flags into cache files and locking them to read-only is detected as tampering by Hyperion.
- **Memory editing:** Using tools to force-load disallowed flags (e.g., physics timestep manipulation via `DFIntTimestepArbiterThresholdCFLThou`, or texture bypasses for wallhacks) triggers automated bans.
- **Allowlist bypass programs:** Any program that writes directly to client process memory to circumvent the FFlag filter is classified as an exploit.
- **Luau JIT injection (`FFlagLuauCodegen`):** Enabling the Luau JIT compiler via memory bypasses triggers Hyperion anti-tamper detection.

---

## Deprecated FFlags

The following flags are commonly found in older guides but are **no longer on the allowlist**. Adding them to `ClientAppSettings.json` has zero effect — they are silently ignored.

| Flag | Why It's Deprecated |
| :--- | :--- |
| `DFIntTaskSchedulerTargetFps` | Replaced by Fishstrap's GBS editor. |
| `FFlagTaskSchedulerLimitTargetFpsTo2402` | Removed from the allowlist. |
| `FFlagGameBasicSettingsFramerateCap5` | Removed from the allowlist. |
| `FFlagDebugDisableTelemetryEventIngest` | Telemetry suppression is blocked. |
| `FFlagDebugDisableTelemetryEphemeralCounter` | Telemetry suppression is blocked. |
| `FStringDebugGraphicsPreferredGPUName` | GPU selection must be done via Windows Settings. |
| `FLogNetwork` | Network logging is blocked. |
| `DFFlagEnableRequestAsyncCompression` | Network compression overrides are blocked. |
| `FFlagMovePreRender` | Thread manipulation flags are blocked. |
| `FFlagDisablePostFx` | Post-processing removal is blocked (competitive advantage). |
| `FIntRenderShadowIntensity` | Shadow intensity overrides are blocked. |
| `FStringPartTexturePackTable2022` | Custom texture packs are blocked. |
| `FFlagRenderCheckThreading` | Diagnostic thread flags are blocked. |

---

## Disclaimer & Sources

> [!NOTE]
> The FFlag allowlist is maintained by Roblox Corporation and may change at any time with future client updates. This guide is accurate as of **July 2026**. Always verify against the official source before deploying configurations.

**Official Source:** [Allowlist for local client configuration via Fast Flags — Roblox DevForum](https://devforum.roblox.com/t/allowlist-for-local-client-configuration-via-fast-flags/3966569)
