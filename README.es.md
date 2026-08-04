<h1 align="center">Guía de FastFlags de Roblox para Fishstrap</h1>
<p align="center">FastFlags verificados y en lista de permitidos para Fishstrap en Windows.</p>

<p align="center">
  <b>Traducciones / Translations:</b>
  <a href="README.md">English</a> |
  <a href="README.es.md">Español</a> |
  <a href="README.zh.md">简体中文</a> |
  <a href="README.ru.md">Русский</a> |
  <a href="README.id.md">Bahasa Indonesia</a> |
  <a href="README.pt.md">Português</a>
</p>

## Tabla de contenidos

- [¿Qué es Fishstrap?](#qué-es-fishstrap)
- [¿Qué son las FastFlags?](#qué-son-las-fastflags)
- [FFlags activas confirmadas](#fflags-activas-confirmadas)
  - [Renderizado y rendimiento](#renderizado-y-rendimiento)
  - [Estabilidad y VRAM](#estabilidad-y-vram)
  - [Interfaz y ventana](#interfaz-y-ventana)
- [Presets de configuración](#presets-de-configuración)
  - [Preset 1: Gama baja / gráficos integrados](#preset-1-gama-baja--gráficos-integrados)
  - [Preset 2: Equilibrado / gama media](#preset-2-equilibrado--gama-media)
  - [Preset 3: Máxima fidelidad gráfica](#preset-3-máxima-fidelidad-gráfica)
- [Temas detallados](#temas-detallados)
- [Desbloqueo de framerate](#desbloqueo-de-framerate)
- [Seguridad y riesgos de anti-cheat](#seguridad-y-riesgos-de-anti-cheat)
- [FFlags obsoletas](#fflags-obsoletas)
- [Aviso legal y fuentes](#aviso-legal-y-fuentes)

## ¿Qué es Fishstrap?

Fishstrap es un lanzador para Roblox en Windows, basado en Bloxstrap. Incluye un editor de FastFlags, desbloqueo de FPS mediante Global Basic Settings (GBS), Discord Rich Presence, limpieza de caché y cambio de canal.

Ruta de configuración: `%UserProfile%\AppData\Local\Fishstrap\Modifications\ClientSettings\ClientAppSettings.json`

## ¿Qué son las FastFlags?

Las FastFlags (FFlags) son variables internas del motor de Roblox. Roblox aplica una lista de permitidos local: solo las flags aprobadas se pueden modificar en archivos de configuración. Las flags no permitidas se ignoran.

> [!IMPORTANT]
> Esta guía incluye únicamente flags confirmadas en la lista de permitidos.

## FFlags activas confirmadas

### Renderizado y rendimiento

Flags para detalle de geometría, anti-aliasing, iluminación y motores de renderizado.

| Nombre de Flag | Tipo | Rango de Valores | Función |
| :--- | :--- | :--- | :--- |
| `DFIntCSGLevelOfDetailSwitchingDistance` | int | `0` - `10000` | Umbral de distancia para cambio de detalle en modelos CSG. Valores más bajos reducen detalle para ganar FPS. |
| `DFIntCSGLevelOfDetailSwitchingDistanceL12` | int | `0` - `10000` | Distancia de detalle para Calidad Gráfica 1–2. |
| `DFIntCSGLevelOfDetailSwitchingDistanceL23` | int | `0` - `10000` | Distancia de detalle para Calidad Gráfica 2–3. |
| `DFIntCSGLevelOfDetailSwitchingDistanceL34` | int | `0` - `10000` | Distancia de detalle para Calidad Gráfica 3–4. |
| `FIntDebugForceMSAASamples` | int | `1`, `2`, `4`, `8` | Ajusta las muestras de anti-aliasing DirectX MSAA. |
| `DFFlagDebugPauseVoxelizer` | bool | `true` / `false` | Desactiva los cálculos de iluminación voxel. |
| `FFlagDebugSkyGray` | bool | `true` / `false` | Cambia el cielo a gris sólido y elimina las estrellas. |
| `FFlagDebugGraphicsPreferVulkan` | bool | `true` / `false` | Fuerza el renderizador Vulkan. |
| `FFlagDebugGraphicsPreferD3D11` | bool | `true` / `false` | Fuerza el renderizador DirectX 11. |
| `FFlagDebugGraphicsPreferOpenGL` | bool | `true` / `false` | Fuerza el renderizador OpenGL. |

### Estabilidad y VRAM

Flags para el uso de memoria de textura.

| Nombre de Flag | Tipo | Rango de Valores | Función |
| :--- | :--- | :--- | :--- |
| `DFFlagTextureQualityOverrideEnabled` | bool | `true` / `false` | Activa el control manual de resolución de texturas. |
| `DFIntTextureQualityOverride` | int | `0` - `3` | Define la resolución de textura: 0 (predeterminado), 1 (baja), 2 (media), 3 (máxima). |

> [!WARNING]
> Establecer `DFIntTextureQualityOverride` en `3` en GPUs con 4GB de VRAM o menos puede causar fallos del controlador. Usa `1` o `2` en hardware de baja VRAM.

### Interfaz y ventana

Flags para escala de pantalla, movimiento y modo pantalla completa.

| Nombre de Flag | Tipo | Rango de Valores | Función |
| :--- | :--- | :--- | :--- |
| `FFlagHandleAltEnterFullscreenManually` | bool | `true` / `false` | Usa el motor en lugar de Windows DWM para la pantalla completa con Alt+Enter. |
| `DFFlagDisableDPIScale` | bool | `true` / `false` | Desactiva el escalado DPI de Windows para renderizar a resolución nativa 1:1. |
| `FIntGrassMovementReducedMotionFactor` | int | `0` - `100` | Escala de animación del césped. `0` desactiva la animación. |

## Presets de configuración

Aplica estos presets en el editor de Fishstrap o guárdalos en:

```
%UserProfile%\AppData\Local\Fishstrap\Modifications\ClientSettings\ClientAppSettings.json
```

### Preset 1: Gama baja / gráficos integrados

Para GPUs integradas (Intel UHD, Vega) o GPUs dedicadas con menos de 4GB VRAM.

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

### Preset 2: Equilibrado / gama media

Para GPUs de gama media (GTX 1650, RX 580) con 4–6GB VRAM.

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

### Preset 3: Máxima fidelidad gráfica

Para GPUs con 8GB+ VRAM (RTX 3060+, RX 6700 XT+).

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

## Temas detallados

<details>
<summary><strong>Escalado de geometría y nivel de detalle (LOD)</strong></summary>

Modelos CSG complejos aumentan la carga de CPU y GPU a distancias lejanas.

Reducir `DFIntCSGLevelOfDetailSwitchingDistance` fuerza geometría más simple a distancia. Las cajas de colisión no cambian.

Las variables por niveles (`L12`, `L23`, `L34`) ajustan la distancia según la calidad gráfica.

</details>

<details>
<summary><strong>Calidad de textura y gestión de VRAM</strong></summary>

Texturas de alta resolución pueden superar la VRAM disponible, haciendo que Windows mueva datos a la RAM del sistema.

Define `DFFlagTextureQualityOverrideEnabled` en `true` y `DFIntTextureQualityOverride` en `1` o `2` para limitar el tamaño de las texturas.

</details>

<details>
<summary><strong>Escalado de pantalla y pantalla completa</strong></summary>

**Pantalla completa:** `FFlagHandleAltEnterFullscreenManually` pasa la gestión del modo pantalla completa de Windows DWM al motor del juego.

**Escalado DPI:** `DFFlagDisableDPIScale` evita que Windows escale el viewport, manteniendo resolución nativa.

</details>

<details>
<summary><strong>Motores de renderizado</strong></summary>

Roblox usa DirectX 11 por defecto en Windows. Fishstrap permite elegir opciones en **FastFlags > Rendering and graphics**:

- Las flags de renderizador (`FFlagDebugGraphicsPreferVulkan`, `FFlagDebugGraphicsPreferD3D11`, `FFlagDebugGraphicsPreferOpenGL`) fuerzan un motor específico.
- La GPU debe elegirse en **Configuración de Windows > Sistema > Pantalla > Gráficos**, ya que `FStringDebugGraphicsPreferredGPUName` está bloqueada.

</details>

## Desbloqueo de framerate

La flag `DFIntTaskSchedulerTargetFps` fue eliminada de la lista de permitidos.

Ajusta el límite de FPS desde el editor GBS de Fishstrap:

1. Abre Fishstrap.
2. Ve a **Global Basic Settings**.
3. Define los FPS objetivo (o `0` para ilimitado).
4. Inicia Roblox.

Esto modifica `GlobalBasicSettings_13.xml` en la carpeta de appdata de Roblox.

## Seguridad y riesgos de anti-cheat

Configurar flags permitidas en `ClientAppSettings.json` es seguro. Intentar eludir la lista implica riesgo de sanción por Hyperion (Byfron).

Riesgos:
- **Modificación de archivos caché (`IxpSettings.json`):** Bloquear o editar archivos caché activa la detección de alteración.
- **Modificación de memoria:** Escribir flags directamente en la memoria del proceso activa bloqueos automáticos.
- **Herramientas de elusión:** Programas para inyectar flags no permitidas se consideran exploits.
- **Luau JIT (`FFlagLuauCodegen`):** Forzar JIT mediante memoria activa el sistema anti-alteración.

## FFlags obsoletas

Estas flags ya no están en la lista de permitidos y no tienen efecto en `ClientAppSettings.json`:

| Flag | Estado |
| :--- | :--- |
| `DFIntTaskSchedulerTargetFps` | Eliminada. Usa el editor GBS. |
| `FFlagTaskSchedulerLimitTargetFpsTo2402` | Eliminada. |
| `FFlagGameBasicSettingsFramerateCap5` | Eliminada. |
| `FFlagDebugDisableTelemetryEventIngest` | Bloqueada. |
| `FFlagDebugDisableTelemetryEphemeralCounter` | Bloqueada. |
| `FStringDebugGraphicsPreferredGPUName` | Bloqueada. Usa la Configuración de gráficos de Windows. |
| `FLogNetwork` | Bloqueada. |
| `DFFlagEnableRequestAsyncCompression` | Bloqueada. |
| `FFlagMovePreRender` | Bloqueada. |
| `FFlagDisablePostFx` | Bloqueada. |
| `FIntRenderShadowIntensity` | Bloqueada. |
| `FStringPartTexturePackTable2022` | Bloqueada. |
| `FFlagRenderCheckThreading` | Bloqueada. |

## Aviso legal y fuentes

Las reglas de la lista de permitidos son gestionadas por Roblox Corporation y cambian con las actualizaciones del cliente.

[Anuncio de la lista de permitidos en Roblox DevForum](https://devforum.roblox.com/t/allowlist-for-local-client-configuration-via-fast-flags/3966569)
