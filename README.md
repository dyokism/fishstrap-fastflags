<h1 align="center">Roblox FastFlags guide for Fishstrap</h1>
<p align="center">Working, allowlisted FastFlags and practical presets for Fishstrap on Windows.</p>

## Contents

- [Quick start](#quick-start)
- [What are FastFlags?](#what-are-fastflags)
- [Ready-to-use presets](#ready-to-use-presets)
  - [Low-end / integrated graphics](#low-end--integrated-graphics)
  - [Balanced / mid-range](#balanced--mid-range)
  - [Maximum graphics fidelity](#maximum-graphics-fidelity)
- [All 18 allowlisted FastFlags](#all-18-allowlisted-fastflags)
  - [Rendering and performance](#rendering-and-performance)
  - [Textures and VRAM](#textures-and-vram)
  - [Display and motion](#display-and-motion)
- [Uncapping your framerate](#uncapping-your-framerate)
- [How these settings work](#how-these-settings-work)
- [Troubleshooting](#troubleshooting)
- [Safety and anti-cheat](#safety-and-anti-cheat)
- [Removed and blocked flags](#removed-and-blocked-flags)
- [Sources](#sources)

## Quick start

[Fishstrap](https://www.fishstrap.app) is a Windows 10+ Roblox launcher forked from Bloxstrap. Along with a visual FastFlag editor and Global Basic Settings (GBS) editor, recent releases (v3.3.x) also include desktop game shortcuts, Discord invites, and server region info.

You don't need to edit files by hand to use FastFlags:

1. Open **Fishstrap Settings** and go to the **FastFlags** tab.
2. Pick a preset below and copy the JSON block.
3. Click **Import JSON** in Fishstrap's FastFlag editor and paste it in (or add individual flags one by one).
4. Save and launch Roblox.

If you'd rather edit the file yourself, Fishstrap stores your flags at:

```text
%UserProfile%\AppData\Local\Fishstrap\Modifications\ClientSettings\ClientAppSettings.json
```

> [!CAUTION]
> Only download Fishstrap from its [official GitHub repository](https://github.com/fishstrap/fishstrap) or [fishstrap.app](https://www.fishstrap.app). Third-party mirror sites aren't affiliated with the project.

## What are FastFlags?

FastFlags (FFlags) are internal Roblox engine variables that control rendering, textures, and display behavior. Since September 29, 2025, Roblox enforces a strict allowlist on the Player client: only 18 flags can be changed locally. Any flag outside that list is silently ignored.

Roblox Studio isn't subject to the allowlist, so this guide only covers what actually works in the live Roblox Player.

## Ready-to-use presets

Copy any preset below into Fishstrap's FastFlag editor. Feel free to mix and match flags if your hardware falls between tiers.

### Low-end / integrated graphics

Built for integrated GPUs (Intel UHD, AMD Vega) or cards with 4 GB VRAM or less. It lowers texture memory usage, trims far-away geometry detail, and disables terrain grass.

```json
{
  "DFFlagTextureQualityOverrideEnabled": true,
  "DFIntTextureQualityOverride": 1,
  "DFIntCSGLevelOfDetailSwitchingDistance": 100,
  "DFIntCSGLevelOfDetailSwitchingDistanceL12": 75,
  "DFIntCSGLevelOfDetailSwitchingDistanceL23": 100,
  "DFIntCSGLevelOfDetailSwitchingDistanceL34": 150,
  "FIntFRMMaxGrassDistance": 0,
  "FIntFRMMinGrassDistance": 0,
  "FIntGrassMovementReducedMotionFactor": 0,
  "FFlagHandleAltEnterFullscreenManually": true
}
```

### Balanced / mid-range

A good fit for 4–6 GB VRAM cards (GTX 1650, RX 580, RTX 3050 mobile). Keeps textures sharp without maxing out memory, uses light 2x MSAA, and disables Windows DPI scaling.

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

### Maximum graphics fidelity

For GPUs with 8 GB+ VRAM (RTX 3060, RX 6700 XT, or newer). Pushes geometry distance, textures, and anti-aliasing to their highest supported values.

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

## All 18 allowlisted FastFlags

These are all 18 flags currently permitted in `DFStringAllowedPublicFlags` for the Windows Roblox Player.

### Rendering and performance

| Flag Name | Type | Accepted Values | What It Does |
| :--- | :--- | :--- | :--- |
| `DFIntCSGLevelOfDetailSwitchingDistance` | int | `0` - `10000` | Master distance where complex union (CSG) models switch to simpler shapes. Lower values boost FPS. |
| `DFIntCSGLevelOfDetailSwitchingDistanceL12` | int | `0` - `10000` | CSG detail switching distance at graphics quality 1–2. |
| `DFIntCSGLevelOfDetailSwitchingDistanceL23` | int | `0` - `10000` | CSG detail switching distance at graphics quality 2–3. |
| `DFIntCSGLevelOfDetailSwitchingDistanceL34` | int | `0` - `10000` | CSG detail switching distance at graphics quality 3–4. |
| `DFIntDebugFRMQualityLevelOverride` | int | `0` - `21` | Locks graphics quality to a fixed level (`0` disables the override). Locks out the in-game graphics slider. |
| `FIntDebugForceMSAASamples` | int | `1`, `2`, `4`, `8` | Forces MSAA anti-aliasing samples for smoother edges at a GPU cost. |
| `FIntFRMMaxGrassDistance` | int | `0` - `1000` | Maximum distance (in studs) where terrain grass renders. Set to `0` to turn grass off. |
| `FIntFRMMinGrassDistance` | int | `0` - `1000` | Minimum distance where terrain grass starts rendering. |
| `DFFlagDebugPauseVoxelizer` | bool | `true` / `false` | Turns off voxel lighting updates. |
| `FFlagDebugSkyGray` | bool | `true` / `false` | Replaces the skybox with flat gray and removes stars. |
| `FFlagDebugGraphicsPreferD3D11` | bool | `true` / `false` | Forces the DirectX 11 renderer (Windows default). |
| `FFlagDebugGraphicsPreferVulkan` | bool | `true` / `false` | Forces the Vulkan renderer. |
| `FFlagDebugGraphicsPreferOpenGL` | bool | `true` / `false` | Forces the OpenGL renderer. |

### Textures and VRAM

| Flag Name | Type | Accepted Values | What It Does |
| :--- | :--- | :--- | :--- |
| `DFFlagTextureQualityOverrideEnabled` | bool | `true` / `false` | Lets `DFIntTextureQualityOverride` control texture resolution. |
| `DFIntTextureQualityOverride` | int | `0` - `3` | Sets texture quality: `0` (lowest), `1` (low), `2` (medium), `3` (max). |

> [!WARNING]
> Setting `DFIntTextureQualityOverride` to `3` on GPUs with 4 GB VRAM or less can cause driver timeouts or crashes. Stick to `1` or `2` on lower-VRAM cards.

### Display and motion

| Flag Name | Type | Accepted Values | What It Does |
| :--- | :--- | :--- | :--- |
| `FFlagHandleAltEnterFullscreenManually` | bool | `true` / `false` | Lets the Roblox engine handle `Alt+Enter` fullscreen toggles instead of Windows DWM, which can reduce input lag. |
| `DFFlagDisableDPIScale` | bool | `true` / `false` | Ignores Windows display scaling so Roblox renders at native 1:1 pixels. |
| `FIntGrassMovementReducedMotionFactor` | int | `0` - `100` | Controls how much terrain grass sways. `0` stops grass movement completely. |

## Uncapping your framerate

`DFIntTaskSchedulerTargetFps` was removed from the allowlist and no longer works in `ClientAppSettings.json`. Use Fishstrap's Global Basic Settings editor instead:

1. Open **Fishstrap Settings**.
2. Go to **Global Basic Settings**.
3. Set your target framerate (or `0` to uncap it).
4. Launch Roblox.

Fishstrap writes this directly to Roblox's `GlobalBasicSettings_13.xml` file, which the client still respects.

## How these settings work

<details>
<summary><strong>Geometry detail (CSG LOD)</strong></summary>

Detailed maps use lots of Constructive Solid Geometry (CSG) unions, which tax both your CPU and GPU when rendered far away. Lowering `DFIntCSGLevelOfDetailSwitchingDistance` tells the engine to swap distant models for simpler versions closer to your camera. Collision hitboxes stay identical, so gameplay doesn't change.

</details>

<details>
<summary><strong>Texture quality and VRAM</strong></summary>

When high-resolution textures exceed your GPU's dedicated memory, Windows starts paging texture data into slower system RAM, causing stutters or driver crashes. Turning on `DFFlagTextureQualityOverrideEnabled` with `DFIntTextureQualityOverride` set to `1` or `2` caps texture sizes so they fit comfortably in VRAM.

</details>

<details>
<summary><strong>Graphics renderers (DirectX 11, Vulkan, OpenGL)</strong></summary>

Roblox defaults to DirectX 11 on Windows. You can switch renderers in Fishstrap under **FastFlags > Rendering and graphics**, or by setting one of the `FFlagDebugGraphicsPrefer*` flags to `true` (leave the others `false` or unset).

If you're trying to pick a specific GPU on a laptop with hybrid graphics, use **Windows Settings > System > Display > Graphics**. The old `FStringDebugGraphicsPreferredGPUName` flag is blocked.

</details>

<details>
<summary><strong>Graphics quality override vs. in-game slider</strong></summary>

`DFIntDebugFRMQualityLevelOverride` locks Roblox to a specific internal quality level (1 to 21). Note that recent Roblox updates also tie render distance to this value and disable the in-game graphics slider while it's active. Leave it out of your config if you want to adjust graphics in-game.

</details>

## Troubleshooting

- **My flags aren't doing anything:** Check that you didn't copy old flags from a pre-2025 guide. Only the 18 flags listed above work; anything else is ignored by the client. Also make sure your JSON has no trailing commas or syntax errors.
- **Black screen or crash on startup after changing renderer:** Some GPUs and drivers don't play nicely with Vulkan or OpenGL on Windows. Remove the `FFlagDebugGraphicsPrefer*` flag in Fishstrap's FastFlag editor (or delete `ClientAppSettings.json`) to fall back to DirectX 11.
- **In-game graphics slider is stuck:** Remove `DFIntDebugFRMQualityLevelOverride` from your FastFlags, or set it to `0`.
- **FPS cap keeps resetting:** Don't edit `GlobalBasicSettings_13.xml` while Roblox is open, because the client overwrites that file when it closes. Close Roblox first, then set your cap in Fishstrap.

## Safety and anti-cheat

Editing allowlisted flags in Fishstrap is safe and supported. Trying to force unlisted flags through workarounds carries a real risk of an account or hardware ban under Hyperion (Byfron):

- **Don't tamper with `IxpSettings.json`:** Editing or marking cache files read-only triggers anti-tamper checks.
- **Don't use memory editors or bypass tools:** Injecting blocked flags into process memory or using allowlist bypassers is treated as exploiting.

## Removed and blocked flags

If you're migrating from an older Bloxstrap or Fishstrap config, these popular flags no longer work:

| Flag | Status |
| :--- | :--- |
| `DFIntTaskSchedulerTargetFps` | Removed. Use Fishstrap's Global Basic Settings editor instead. |
| `FFlagTaskSchedulerLimitTargetFpsTo2402` | Removed. |
| `FFlagGameBasicSettingsFramerateCap5` | Removed. |
| `FStringDebugGraphicsPreferredGPUName` | Blocked. Set your preferred GPU in Windows Graphics settings. |
| `FFlagDebugDisableTelemetryEventIngest` | Blocked. |
| `FFlagDebugDisableTelemetryEphemeralCounter` | Blocked. |
| `FLogNetwork` | Blocked. |
| `DFFlagEnableRequestAsyncCompression` | Blocked. |
| `FFlagMovePreRender` | Blocked. |
| `FFlagDisablePostFx` | Blocked. |
| `FIntRenderShadowIntensity` | Blocked. |
| `FStringPartTexturePackTable2022` | Blocked. |
| `FFlagRenderCheckThreading` | Blocked. |

## Sources

Verified against live client data and official documentation as of **December 2026**:

- [Roblox DevForum: Allowlist for local client configuration via Fast Flags](https://devforum.roblox.com/t/allowlist-for-local-client-configuration-via-fast-flags/3966569)
- [Fishstrap GitHub repository](https://github.com/fishstrap/fishstrap)
- [MaximumADHD Roblox-FFlag-Tracker](https://github.com/MaximumADHD/Roblox-FFlag-Tracker)
