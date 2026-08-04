<h1 align="center">Fishstrap Roblox FastFlags 指南</h1>
<p align="center">适用于 Windows 上 Fishstrap 的已验证白名单 FastFlags。</p>

<p align="center">
  <b>Traducciones / Translations:</b>
  <a href="README.md">English</a> |
  <a href="README.es.md">Español</a> |
  <a href="README.zh.md">简体中文</a> |
  <a href="README.ru.md">Русский</a> |
  <a href="README.id.md">Bahasa Indonesia</a> |
  <a href="README.pt.md">Português</a>
</p>

## 目录

- [什么是 Fishstrap？](#什么是-fishstrap)
- [什么是 FastFlags？](#什么是-fastflags)
- [已确认有效的 FFlags](#已确认有效的-fflags)
  - [渲染与性能](#渲染与性能)
  - [稳定性与显存](#稳定性与显存)
  - [界面与窗口](#界面与窗口)
- [配置预设](#配置预设)
  - [预设 1：低配 / 集成显卡](#预设-1低配--集成显卡)
  - [预设 2：平衡 / 中端配置](#预设-2平衡--中端配置)
  - [预设 3：最高画质](#预设-3最高画质)
- [进阶说明](#进阶说明)
- [帧率解锁](#帧率解锁)
- [安全与反作弊风险](#安全与反作弊风险)
- [已废弃的 FFlags](#已废弃的-fflags)
- [免责声明与来源](#免责声明与来源)

## 什么是 Fishstrap？

Fishstrap 是一款基于 Bloxstrap 开发的 Windows 版 Roblox 启动器。包含 FastFlag 编辑器、通过 Global Basic Settings (GBS) 解锁帧率、Discord 丰富状态显示、缓存清理和通道切换功能。

配置文件路径：%UserProfile%\AppData\Local\Fishstrap\Modifications\ClientSettings\ClientAppSettings.json

## 什么是 FastFlags？

FastFlags (FFlags) 是 Roblox 引擎内部变量。Roblox 执行本地白名单限制：仅在允许列表中的 flag 才能通过配置文件修改。未列出的 flag 将被客户端忽略。

> [!IMPORTANT]
> 本指南仅包含目前在白名单中的 flag。

## 已确认有效的 FFlags

### 渲染与性能

控制几何细节、抗锯齿、照明和渲染后端的 flag。

| Flag 名称 | 类型 | 取值范围 | 说明 |
| :--- | :--- | :--- | :--- |
| `DFIntCSGLevelOfDetailSwitchingDistance` | int | `0` - `10000` | CSG 模型细节切换距离门限。较低数值可降低远景几何细节以提升 FPS。 |
| `DFIntCSGLevelOfDetailSwitchingDistanceL12` | int | `0` - `10000` | 画质 1–2 级时的细节切换距离。 |
| `DFIntCSGLevelOfDetailSwitchingDistanceL23` | int | `0` - `10000` | 画质 2–3 级时的细节切换距离。 |
| `DFIntCSGLevelOfDetailSwitchingDistanceL34` | int | `0` - `10000` | 画质 3–4 级时的细节切换距离。 |
| `FIntDebugForceMSAASamples` | int | `1`, `2`, `4`, `8` | 强制设置 DirectX MSAA 抗锯齿采样数。 |
| `DFFlagDebugPauseVoxelizer` | bool | `true` / `false` | 禁用体素照明计算。 |
| `FFlagDebugSkyGray` | bool | `true` / `false` | 将天空背景更改为纯灰色并移除星星。 |
| `FFlagDebugGraphicsPreferVulkan` | bool | `true` / `false` | 强制使用 Vulkan 渲染器。 |
| `FFlagDebugGraphicsPreferD3D11` | bool | `true` / `false` | 强制使用 DirectX 11 渲染器。 |
| `FFlagDebugGraphicsPreferOpenGL` | bool | `true` / `false` | 强制使用 OpenGL 渲染器。 |

### 稳定性与显存

控制纹理内存占用的 flag。

| Flag 名称 | 类型 | 取值范围 | 说明 |
| :--- | :--- | :--- | :--- |
| `DFFlagTextureQualityOverrideEnabled` | bool | `true` / `false` | 启用手动纹理分辨率覆盖。 |
| `DFIntTextureQualityOverride` | int | `0` - `3` | 设置纹理分辨率：0 (默认), 1 (低), 2 (中), 3 (高)。 |

> [!WARNING]
> 在 4GB 或更低显存的显卡上将 `DFIntTextureQualityOverride` 设为 `3` 可能引发驱动崩溃。低显存显卡请使用 `1` 或 `2`。

### 界面与窗口

控制显示缩放、草地动画和全屏模式的 flag。

| Flag 名称 | 类型 | 取值范围 | 说明 |
| :--- | :--- | :--- | :--- |
| `FFlagHandleAltEnterFullscreenManually` | bool | `true` / `false` | 使用游戏引擎替代 Windows DWM 处理 Alt+Enter 全屏切换。 |
| `DFFlagDisableDPIScale` | bool | `true` / `false` | 禁用 Windows DPI 缩放以保持 1:1 像素渲染。 |
| `FIntGrassMovementReducedMotionFactor` | int | `0` - `100` | 草地摆动动画比例。设置为 `0` 可禁用草地动画。 |

## 配置预设

在 Fishstrap 的 FastFlag 编辑器中应用，或直接保存至：

```
%UserProfile%\AppData\Local\Fishstrap\Modifications\ClientSettings\ClientAppSettings.json
```

### 预设 1：低配 / 集成显卡

适用于集成显卡 (Intel UHD, Vega) 或显存小于 4GB 的独立显卡。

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

### 预设 2：平衡 / 中端配置

适用于 4–6GB 显存的中端显卡 (GTX 1650, RX 580 级别)。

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

### 预设 3：最高画质

适用于 8GB+ 显存的高级显卡 (RTX 3060+, RX 6700 XT+)。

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

## 进阶说明

<details>
<summary><strong>几何缩放与细节层级 (LOD)</strong></summary>

复杂 CSG 模型在远距离渲染时会增加 CPU 与 GPU 负担。

调低 `DFIntCSGLevelOfDetailSwitchingDistance` 可强制远距离渲染简化几何体。物理碰撞箱保持不变。

分级变量 (`L12`, `L23`, `L34`) 用于按画质等级控制距离门限。

</details>

<details>
<summary><strong>纹理质量与显存管理</strong></summary>

高分辨率纹理容易超出显存容量，导致 Windows 将纹理数据交换至系统内存。

将 `DFFlagTextureQualityOverrideEnabled` 设为 `true`，并将 `DFIntTextureQualityOverride` 设为 `1` 或 `2`，可限制纹理大小以节省显存。

</details>

<details>
<summary><strong>显示缩放与全屏设置</strong></summary>

**全屏模式：** `FFlagHandleAltEnterFullscreenManually` 将 Alt+Enter 全屏切换的处理权由 Windows DWM 移交给游戏引擎。

**DPI 缩放：** `DFFlagDisableDPIScale` 阻止 Windows 对视口进行缩放，保持显示器原生分辨率。

</details>

<details>
<summary><strong>渲染后端</strong></summary>

Windows 版 Roblox 默认使用 DirectX 11。可在 Fishstrap 的 **FastFlags > Rendering and graphics** 中配置渲染器：

- 渲染器 flag (`FFlagDebugGraphicsPreferVulkan`, `FFlagDebugGraphicsPreferD3D11`, `FFlagDebugGraphicsPreferOpenGL`) 用于强制指定后端。
- 显卡选择须在 **Windows 设置 > 系统 > 显示 > 图形** 中完成，`FStringDebugGraphicsPreferredGPUName` 已被禁用。

</details>

## 帧率解锁

`DFIntTaskSchedulerTargetFps` 已从允许列表中移除。

请使用 Fishstrap 的 GBS 编辑器解锁或限制帧率：

1. 打开 Fishstrap。
2. 进入 **Global Basic Settings**。
3. 设置目标 FPS 极值（`0` 表示不设限）。
4. 启动 Roblox。

该操作将直接修改 Roblox 数据目录中的 `GlobalBasicSettings_13.xml` 文件。

## 安全与反作弊风险

在 `ClientAppSettings.json` 中配置允许列表内的 flag 是安全的。绕过白名单将面临 Hyperion (Byfron) 的封禁风险。

风险操作：
- **缓存文件篡改 (`IxpSettings.json`)：** 修改或只读锁定缓存文件会被判定为篡改行为。
- **内存修改：** 直接向进程内存写入 flag 会触发自动封禁。
- **绕过工具：** 用于注入非白名单 flag 的程序会被判定为外挂。
- **Luau JIT (`FFlagLuauCodegen`)：** 尝试通过内存修改开启 JIT 会触发反篡改检测。

## 已废弃的 FFlags

以下 flag 已不在白名单中，写入 `ClientAppSettings.json` 无效：

| Flag | 状态 |
| :--- | :--- |
| `DFIntTaskSchedulerTargetFps` | 已移除。请使用 GBS 编辑器。 |
| `FFlagTaskSchedulerLimitTargetFpsTo2402` | 已移除。 |
| `FFlagGameBasicSettingsFramerateCap5` | 已移除。 |
| `FFlagDebugDisableTelemetryEventIngest` | 已禁用。 |
| `FFlagDebugDisableTelemetryEphemeralCounter` | 已禁用。 |
| `FStringDebugGraphicsPreferredGPUName` | 已禁用。请在 Windows 图形设置中配置。 |
| `FLogNetwork` | 已禁用。 |
| `DFFlagEnableRequestAsyncCompression` | 已禁用。 |
| `FFlagMovePreRender` | 已禁用。 |
| `FFlagDisablePostFx` | 已禁用。 |
| `FIntRenderShadowIntensity` | 已禁用。 |
| `FStringPartTexturePackTable2022` | 已禁用。 |
| `FFlagRenderCheckThreading` | 已禁用。 |

## 免责声明与来源

白名单规则由 Roblox Corporation 维护，可能在客户端更新中变更。

[Roblox DevForum 白名单公告](https://devforum.roblox.com/t/allowlist-for-local-client-configuration-via-fast-flags/3966569)
