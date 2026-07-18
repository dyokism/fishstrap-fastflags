<h1 align="center">Roblox Fishstrap FastFlags 指南</h1>
<p align="center">适用于 Windows 上的 Fishstrap 客户端的已验证、安全且在白名单中的 FastFlags。</p>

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

> [!NOTE]
> 本指南已使用 AI 进行翻译。欢迎人工审阅或贡献以提高质量。如果您发现任何错误，请随时开一个 Pull Request！

---

## 目录

- [什么是 Fishstrap？](#什么是-fishstrap)
- [什么是 FastFlags？](#什么是-fastflags)
- [已确认活跃的 FFlags](#已确认活跃的-fflags)
  - [渲染与性能](#渲染与性能)
  - [稳定性与 VRAM](#稳定性与-vram)
  - [界面与窗口](#界面与窗口)
- [配置预设](#配置预设)
  - [预设 1：低配 / 集成显卡](#预设-1低配--集成显卡)
  - [预设 2：均衡 / 中端配置](#预设-2均衡--中端配置)
  - [预设 3：极致画质](#预设-3极致画质)
- [深入探讨](#深入探讨)
- [帧率解锁](#帧率解锁)
- [安全与反作弊风险](#安全与反作弊风险)
- [已废弃的 FFlags](#已废弃的-fflags)
- [免责声明与来源](#免责声明与来源)

---

## 什么是 Fishstrap？

[Fishstrap](https://git.fishstrap.app/fishstrap/fishstrap) 是一个基于 C# 的 Windows 10/11 原生 Roblox 客户端的引导程序和启动器。它是 Bloxstrap 的分支，并提供了内置的 FastFlag 编辑器、用于解锁帧率的全局基础设置（GBS）编辑器、Discord Rich Presence、自动清理缓存和频道切换功能。Fishstrap 将配置文件写入 `%UserProfile%\AppData\Local\Fishstrap\Modifications\ClientSettings\ClientAppSettings.json`。

## 什么是 FastFlags？

FastFlags (FFlags) 是 Roblox 引擎的内部变量，用于控制渲染、界面、稳定性和其他功能。自 **2025年9月29日**起，Roblox 开始强制执行严格的白名单制度——仅有一小部分 FFlags 可以通过本地配置文件进行覆盖。任何不在白名单中的 Flag 都会被客户端静默忽略。

> [!IMPORTANT]
> 本指南仅涵盖**已确认存在于当前白名单中**的 Flag。来自旧版社区指南的 Flag 可能已失效。

---

## 已确认活跃的 FFlags

### 渲染与性能

这些 Flag 在 DirectX 11/12 后端上控制几何体细节、抗锯齿和草地渲染距离。

| Flag 名称 | 类型 | 取值范围 | 功能说明 |
| :--- | :--- | :--- | :--- |
| `DFIntCSGLevelOfDetailSwitchingDistance` | int | `0` - `10000` | CSG 模型的主 LOD 剔除距离。越低 = 帧率（FPS）越高。 |
| `DFIntCSGLevelOfDetailSwitchingDistanceL12` | int | `0` - `10000` | 图形质量 1–2 的 LOD 距离。 |
| `DFIntCSGLevelOfDetailSwitchingDistanceL23` | int | `0` - `10000` | 图形质量 2–3 的 LOD 距离。 |
| `DFIntCSGLevelOfDetailSwitchingDistanceL34` | int | `0` - `10000` | 图形质量 3–4 的 LOD 距离。 |
| `FIntDebugForceMSAASamples` | int | `1`, `2`, `4`, `8` | 强制开启 DirectX MSAA 多重采样抗锯齿（边缘更平滑，但会消耗 GPU 填充率）。 |
| `FIntGrassMovementReducedMotionFactor` | int | `0` - `100` | 控制草地摆动动画。`0` = 完全静止。 |

### 稳定性与 VRAM

这些 Flag 有助于管理纹理内存压力，并防止在显存（VRAM）有限的 GPU 上发生崩溃。

| Flag 名称 | 类型 | 取值范围 | 功能说明 |
| :--- | :--- | :--- | :--- |
| `DFFlagTextureQualityOverrideEnabled` | bool | `true` / `false` | 启用纹理分辨率的手动控制。 |
| `DFIntTextureQualityOverride` | int | `1` - `3` | 设置纹理质量（1 = 低，2 = 中，3 = 最高）。 |

> [!WARNING]
> 在显存为 4GB 或更低的 GPU 上将 `DFIntTextureQualityOverride` 强制设为 `3` 可能会导致 DirectX 设备丢失错误或崩溃。请使用 `2` 或 `1` 以确保稳定性。

### 界面与窗口

这些 Flag 影响 Windows 上的全屏行为和显示缩放。

| Flag 名称 | 类型 | 取值范围 | 功能说明 |
| :--- | :--- | :--- | :--- |
| `FFlagHandleAltEnterFullscreenManually` | bool | `true` / `false` | 控制由客户端还是 Windows DWM（桌面窗口管理器）处理 Alt+Enter 的全屏切换。解决微卡顿（micro-stuttering）问题。 |
| `DFFlagDisableDPIScale` | bool | `true` / `false` | 忽略 Windows 显示缩放设置（125%、150% 等），在像素密度（DPI）较高的显示器上实现清晰的 1:1 像素渲染。 |

---

## 配置预设

您可以使用 Fishstrap 内置的 FastFlag 编辑器来应用这些预设，或者手动将它们粘贴到：

```
%UserProfile%\AppData\Local\Fishstrap\Modifications\ClientSettings\ClientAppSettings.json
```

### 预设 1：低配 / 集成显卡

适用于集成显卡（Intel UHD、Vega 8）或显存少于 4GB 的独立显卡。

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

### 预设 2：均衡 / 中端配置

适用于具有 4–6GB 显存的中端显卡（如 GTX 1650、RX 580 级别）。在画面与性能之间取得良好平衡。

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

### 预设 3：极致画质

适用于配备 8GB+ 显存的高端系统（如 RTX 3060+、RX 6700 XT+）。强制开启最高细节和抗锯齿。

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
> 您可以跨预设混合使用各个 Flag。例如，如果您的 GPU 显存充足但渲染几何体较为吃力，可以在极致纹理质量的基础上搭配均衡预设的 LOD 距离。

---

## 深入探讨

<details>
<summary><strong>细节层次（LOD）与几何体缩放</strong></summary>

Roblox 地图通常使用复杂的构造实体几何（CSG）联合体。远距离渲染这些物体会给 CPU 和 GPU 带来沉重负担。

通过调低 `DFIntCSGLevelOfDetailSwitchingDistance`（例如设为 `1000`），可以强制游戏在离相机较近处就将复杂模型替换为低多边形版本。这能在不改变物理碰撞箱的前提下显著提升帧率——物体表现依旧相同，只是在远处看起来更简单。

分层变体（`L12`、`L23`、`L34`）允许您针对每个图形质量级别进行微调，从而在较低的画质设置下进行更激进的剔除。

</details>

<details>
<summary><strong>显存（VRAM）与纹理质量管理</strong></summary>

当引擎请求最高质量纹理时，可能会对显卡显存造成巨大压力。在 Windows 上，DirectX 驱动程序可能会将溢出的数据转入系统内存（RAM），但这会导致严重的卡顿和潜在的“设备丢失”错误。

**解决方法**：将 `DFFlagTextureQualityOverrideEnabled` 设为 `true` 并将 `DFIntTextureQualityOverride` 设为 `2`（中）或 `1`（低）。这会强制引擎请求更小的纹理，保持显存使用在可控范围内。

</details>

<details>
<summary><strong>Windows 上的全屏与 DPI 缩放</strong></summary>

**Alt+Enter 全屏**：`FFlagHandleAltEnterFullscreenManually` 控制是由 Roblox 引擎还是 Windows 桌面窗口管理器 (DWM) 来处理全屏切换。将此项设为 `true` 可让引擎直接管理全屏，从而解决由于 DirectX 交换链（swap chain）冲突导致的微卡顿和输入延迟。

**DPI 缩放**：如果您使用了 Windows 显示缩放设置（125%、150% 等），Roblox 的界面可能会显得模糊。将 `DFFlagDisableDPIScale` 设为 `true` 会强制客户端以显示器的原生像素网格渲染，为您提供清晰的界面。请注意，在 4K 显示器上界面元素可能会显得较小。

</details>

<details>
<summary><strong>图形 API：Vulkan 与渲染模式</strong></summary>

Windows 端的 Roblox 客户端默认在 **DirectX 11** 上运行。不过，Fishstrap 在 **FastFlags > Rendering and Graphics** 下提供了一个 **"Rendering mode"** 下拉菜单，允许用户选择 **Vulkan**。

- **Roblox Player 客户端：** 在受支持的硬件和 GPU 驱动程序上，Vulkan 可以流畅运行，相比 DirectX 11 具有更低的内存占用和减少微卡顿（micro-stuttering）的效果。
- **Roblox Studio 与兼容性：** Vulkan 在 Roblox Studio 中经常遇到显存分配错误和崩溃问题。此外，`FFlagDebugGraphicsPreferVulkan` 未获得 Roblox 官方服务器白名单允许，这意味着 GUI 选项可能会被客户端静默忽略，或在不受支持的设备上引发崩溃。

显卡选择必须通过 **Windows 设置 > 系统 > 屏幕 > 显示卡** 来管理，而不能通过像 `FStringDebugGraphicsPreferredGPUName` 这样的 FFlags（该 Flag 同样被白名单拦截）来设置。

</details>

---

## 帧率解锁

FastFlag `DFIntTaskSchedulerTargetFps` 已不再起作用——它已被移出白名单。Fishstrap 提供了一个内置的**全局基础设置（GBS）编辑器**来安全地处理这一需求。

### 使用 Fishstrap 的 GBS 编辑器：

1. 打开 Fishstrap。
2. 导航到 **Global Basic Settings**（全局基础设置）部分。
3. 设置您期望的帧率限制（例如 `144`、`240`），或输入 `0` 来解锁帧率。
4. 通过 Fishstrap 启动 Roblox。

> [!NOTE]
> GBS 编辑器会直接写入 Roblox 应用数据目录下的 `GlobalBasicSettings_13.xml`。这是白名单实施后，唯一安全且受支持的更改帧率上限的方法。

---

## 安全与反作弊风险

Roblox 使用 Hyperion (Byfron) 反作弊系统。通过 Fishstrap 或 `ClientAppSettings.json` 配置白名单内的 FFlags 是完全安全的。尝试绕过白名单则不安全。

> [!CAUTION]
> 以下行为存在**永久封禁账号或封锁硬件**的高风险。请勿尝试。

- **缓存文件篡改（`IxpSettings.json`）**：在缓存文件中注入未授权的 Flag 并将其锁定为只读会被 Hyperion 检测为篡改。
- **内存编辑**：使用工具强制加载未允许的 Flag（例如，通过 `DFIntTimestepArbiterThresholdCFLThou` 进行物理时间步长修改，或通过修改纹理来实现透视）会触发自动封禁。
- **白名单绕过程序（例如 Voidstrap）**：任何直接写入客户端进程内存以规避 FFlag 过滤器均被归类为外挂。
- **Luau JIT 注入（`FFlagLuauCodegen`）**：通过内存绕过启用 Luau JIT 编译器会触发 Hyperion 的防篡改检测。

---

## 已废弃的 FFlags

以下 Flag 在较旧的指南中十分常见，但**它们已不在白名单中**。将它们添加到 `ClientAppSettings.json` 中没有任何效果——它们会被静默忽略。

| Flag | 原因说明 |
| :--- | :--- |
| `DFIntTaskSchedulerTargetFps` | 已被 Fishstrap 的 GBS 编辑器取代。 |
| `FFlagTaskSchedulerLimitTargetFpsTo2402` | 已从白名单中移除。 |
| `FFlagGameBasicSettingsFramerateCap5` | 已从白名单中移除。 |
| `FFlagDebugDisableTelemetryEventIngest` | 遥测抑制已被拦截。 |
| `FFlagDebugDisableTelemetryEphemeralCounter` | 遥测抑制已被拦截。 |
| `FFlagDebugGraphicsPreferVulkan` | 可在 Fishstrap GUI 中选择；在特定 GPU 的 Player 客户端上可能流畅运行，但在 Studio 中经常崩溃且未获官方白名单允许。 |
| `FStringDebugGraphicsPreferredGPUName` | 显卡选择必须通过 Windows 设置进行。 |
| `FLogNetwork` | 网络日志记录已被拦截。 |
| `DFFlagEnableRequestAsyncCompression` | 网络压缩覆盖已被拦截。 |
| `FFlagMovePreRender` | 线程操作相关的 Flag 已被拦截。 |
| `FFlagDisablePostFx` | 禁用后处理已被拦截（涉及竞技优势）。 |
| `FIntRenderShadowIntensity` | 阴影强度覆盖已被拦截。 |
| `FStringPartTexturePackTable2022` | 自定义材质包已被拦截。 |
| `FFlagRenderCheckThreading` | 诊断线程相关的 Flag 已被拦截。 |

---

## 免责声明与来源

> [!NOTE]
> FFlag 白名单由 Roblox Corporation 维护，并且可能会随着未来的客户端更新而随时更改。本指南在 **2026年7月** 之前准确无误。在部署配置之前，请务必向官方渠道进行核实。

**官方来源：** [Allowlist for local client configuration via Fast Flags — Roblox DevForum](https://devforum.roblox.com/t/allowlist-for-local-client-configuration-via-fast-flags/3966569)
