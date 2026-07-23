<h1 align="center">Guía de Roblox FastFlags para Fishstrap</h1>
<p align="center">FastFlags verificadas, seguras y permitidas (allowlisted) para el cliente Fishstrap en Windows.</p>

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
> Esta guía ha sido traducida utilizando IA. Las revisiones o contribuciones humanas son bienvenidas para mejorar la calidad. ¡No dudes en abrir un Pull Request si encuentras algún error!

---

## Tabla de Contenidos

- [¿Qué es Fishstrap?](#qué-es-fishstrap)
- [¿Qué son las FastFlags?](#qué-son-las-fastflags)
- [FFlags activas confirmadas](#fflags-activas-confirmadas)
  - [Renderizado y Rendimiento](#renderizado-y-rendimiento)
  - [Estabilidad y VRAM](#estabilidad-y-vram)
  - [Interfaz de usuario y Ventanas](#interfaz-de-usuario-y-ventanas)
- [Ajustes preestablecidos de configuración](#ajustes-preestablecidos-de-configuración)
  - [Ajuste preestablecido 1: Gama baja / Gráficos integrados](#ajuste-preestablecido-1-gama-baja--gráficos-integrados)
  - [Ajuste preestablecido 2: Equilibrado / Gama media](#ajuste-preestablecido-2-equilibrado--gama-media)
  - [Ajuste preestablecido 3: Fidelidad gráfica máxima](#ajuste-preestablecido-3-fidelidad-gráfica-máxima)
- [Temas detallados](#temas-detallados)
- [Desbloqueo de FPS](#desbloqueo-de-fps)
- [Riesgos de seguridad y antitrampas](#riesgos-de-seguridad-y-antitrampas)
- [FFlags obsoletas](#fflags-obsoletas)
- [Descargo de responsabilidad y fuentes](#descargo-de-responsabilidad-y-fuentes)

---

## ¿Qué es Fishstrap?

[Fishstrap](https://git.fishstrap.app/fishstrap/fishstrap) es un instalador y lanzador basado en C# para el cliente nativo de Roblox en Windows 10/11. Es una bifurcación (fork) de Bloxstrap y proporciona un editor de FastFlags integrado, un editor de Configuración Básica Global (GBS) para desbloquear la tasa de fotogramas, Discord Rich Presence, limpieza automatizada de caché y cambio de canal. Fishstrap escribe las configuraciones en `%UserProfile%\AppData\Local\Fishstrap\Modifications\ClientSettings\ClientAppSettings.json`.

## ¿Qué son las FastFlags?

Las FastFlags (FFlags) son variables internas del motor de Roblox que controlan el renderizado, la interfaz de usuario, la estabilidad y más. Desde el **29 de septiembre de 2025**, Roblox aplica una lista de permitidos (allowlist) estricta: solo se puede invalidar un pequeño subconjunto de flags localmente mediante archivos de configuración. Cualquier flag que no esté en la lista de permitidos es ignorada silenciosamente por el cliente.

> [!IMPORTANT]
> Esta guía solo cubre las flags que se **confirma que están en la lista de permitidos actual**. Es posible que las flags de guías comunitarias más antiguas ya no funcionen.

---

## FFlags activas confirmadas

### Renderizado y Rendimiento

Estas flags controlan el detalle de la geometría, el suavizado de bordes (anti-aliasing), la iluminación y las API de renderizado.

| Nombre de la Flag | Tipo | Rango de valores | Qué hace |
| :--- | :--- | :--- | :--- |
| `DFIntCSGLevelOfDetailSwitchingDistance` | int | `0` - `10000` | Distancia de corte LOD principal para modelos CSG. Menor = mejor FPS. |
| `DFIntCSGLevelOfDetailSwitchingDistanceL12` | int | `0` - `10000` | Distancia LOD para Calidad Gráfica 1–2. |
| `DFIntCSGLevelOfDetailSwitchingDistanceL23` | int | `0` - `10000` | Distancia LOD para Calidad Gráfica 2–3. |
| `DFIntCSGLevelOfDetailSwitchingDistanceL34` | int | `0` - `10000` | Distancia LOD para Calidad Gráfica 3–4. |
| `FIntDebugForceMSAASamples` | int | `1`, `2`, `4`, `8` | Fuerza el suavizado de bordes DirectX MSAA (bordes más suaves, cuesta tasa de relleno de la GPU). |
| `DFFlagDebugPauseVoxelizer` | bool | `true` / `false` | Desactiva la iluminación por vóxeles. |
| `FFlagDebugSkyGray` | bool | `true` / `false` | Cambia el color del skybox a gris y elimina las estrellas atmosféricas. |
| `FFlagDebugGraphicsPreferVulkan` | bool | `true` / `false` | Prefiere Vulkan para el renderizado. |
| `FFlagDebugGraphicsPreferD3D11` | bool | `true` / `false` | Prefiere DirectX 11 para el renderizado. |
| `FFlagDebugGraphicsPreferOpenGL` | bool | `true` / `false` | Prefiere OpenGL para el renderizado. |

### Estabilidad y VRAM

Estas flags ayudan a gestionar la presión de la memoria de texturas y evitan fallos en GPU con VRAM limitada.

| Nombre de la Flag | Tipo | Rango de valores | Qué hace |
| :--- | :--- | :--- | :--- |
| `DFFlagTextureQualityOverrideEnabled` | bool | `true` / `false` | Permite el control manual sobre la resolución de las texturas. |
| `DFIntTextureQualityOverride` | int | `0` - `3` | Establece la calidad de las texturas (0 = la más baja/predeterminada, 1 = baja, 2 = media, 3 = máxima). |

> [!WARNING]
> Forzar `DFIntTextureQualityOverride` a `3` en GPU con 4 GB de VRAM o menos puede causar errores de dispositivo perdido de DirectX o cuelgues. Use `2` o `1` para mayor estabilidad.

### Interfaz de usuario y Ventanas

Estas flags afectan al comportamiento de la pantalla completa, al escalado de pantalla y a la reducción de movimiento en Windows.

| Nombre de la Flag | Tipo | Rango de valores | Qué hace |
| :--- | :--- | :--- | :--- |
| `FFlagHandleAltEnterFullscreenManually` | bool | `true` / `false` | Controla si el cliente o el DWM de Windows maneja las transiciones de pantalla completa Alt+Enter. Corrige micro-tirones (micro-stuttering). |
| `DFFlagDisableDPIScale` | bool | `true` / `false` | Ignora el escalado de pantalla de Windows (125%, 150%, etc.) para un renderizado nítido de píxeles 1:1 en monitores de alta densidad de píxeles (DPI). |
| `FIntGrassMovementReducedMotionFactor` | int | `0` - `100` | Controla la animación del movimiento del césped. `0` = completamente congelado / desactivado. |

---

## Ajustes preestablecidos de configuración

Puede aplicar estos ajustes preestablecidos utilizando el editor de FastFlags integrado en Fishstrap, o pegarlos manualmente en:

```
%UserProfile%\AppData\Local\Fishstrap\Modifications\ClientSettings\ClientAppSettings.json
```

### Ajuste preestablecido 1: Gama baja / Gráficos integrados

Para GPU integradas (Intel UHD, Vega 8) o GPU dedicadas con menos de 4 GB de VRAM.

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

### Ajuste preestablecido 2: Equilibrado / Gama media

Para GPU de gama media (clase GTX 1650, RX 580) con 4–6 GB de VRAM. Buen equilibrio entre gráficos y rendimiento.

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

### Ajuste preestablecido 3: Fidelidad gráfica máxima

Para sistemas de gama alta (RTX 3060+, RX 6700 XT+) con 8 GB+ de VRAM. Fuerza el máximo detalle y suavizado de bordes.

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
> Puede mezclar y combinar flags entre los ajustes preestablecidos. Por ejemplo, use las distancias LOD equilibradas con la calidad de textura máxima si su GPU tiene suficiente VRAM pero tiene problemas con la geometría.

---

## Temas detallados

<details>
<summary><strong>Nivel de detalle (LOD) y escalado de geometría</strong></summary>

Las mapas de Roblox a menudo usan uniones complejas de geometría sólida constructiva (CSG). Renderizar estas a grandes distancias supone una gran carga tanto para la CPU como para la GPU.

Al reducir `DFIntCSGLevelOfDetailSwitchingDistance` (por ejemplo, a `1000`), fuerza al juego a intercambiar modelos complejos por versiones de pocos polígonos más cerca de la cámara. Esto aumenta significativamente la tasa de fotogramas sin cambiar las cajas de colisión físicas: los objetos se comportan de la misma manera, solo que se ven más simples desde lejos.

Las variantes escalonadas (`L12`, `L23`, `L34`) le permiten ajustar esto por nivel de calidad gráfica, de modo que los ajustes de calidad más bajos descartan geometría de forma más agresiva.

</details>

<details>
<summary><strong>Gestión de la calidad de texturas y VRAM</strong></summary>

Cuando el motor solicita texturas de calidad máxima, puede ejercer una gran presión sobre la VRAM de su GPU. En Windows, el controlador de DirectX puede desbordar el exceso de datos en la RAM del sistema, pero esto provoca tirones graves y posibles errores de "dispositivo perdido".

**La solución:** Establezca `DFFlagTextureQualityOverrideEnabled` en `true` y `DFIntTextureQualityOverride` en `2` (medio) o `1` (bajo). Esto obliga al motor a solicitar texturas más pequeñas, manteniendo el uso de VRAM bajo control.

</details>

<details>
<summary><strong>Pantalla completa y escalado de DPI en Windows</strong></summary>

**Pantalla completa con Alt+Enter:** La flag `FFlagHandleAltEnterFullscreenManually` controla si el motor de Roblox o el Administrador de ventanas del escritorio (DWM) de Windows maneja las transiciones de pantalla completa. Establecer esto en `true` permite que el motor las gestione directamente, lo que puede corregir los micro-tirones y la latencia de entrada causados por conflictos en la cadena de intercambio (swap chain) de DirectX.

**Escalado de DPI:** Si utiliza el escalado de pantalla de Windows (125%, 150%, etc.), la interfaz de usuario de Roblox puede aparecer borrosa. Establecer `DFFlagDisableDPIScale` en `true` obliga al cliente a renderizar en la cuadrícula de píxeles nativa del monitor, lo que proporciona una interfaz nítida. Tenga en cuenta que los elementos de la interfaz pueden aparecer más pequeños en monitores 4K.

</details>

<details>
<summary><strong>API gráfica: Vulkan y modos de renderizado</strong></summary>

El cliente de Roblox para Windows se ejecuta en **DirectX 11** de forma predeterminada. Sin embargo, Fishstrap proporciona un menú desplegable **"Rendering mode"** en **FastFlags > Rendering and Graphics**, que permite seleccionar **Vulkan**, **DirectX 11** o **OpenGL**.

- **Selección de modo de renderizado:** Alternar las flags de renderizado (`FFlagDebugGraphicsPreferVulkan`, `FFlagDebugGraphicsPreferD3D11`, `FFlagDebugGraphicsPreferOpenGL`) fuerza el backend del motor Roblox. Vulkan puede ofrecer un menor uso de memoria y reducir los micro-tirones en GPU y controladores compatibles.
- **Nota sobre Roblox Studio:** Vulkan puede experimentar problemas de estabilidad en Roblox Studio.

La selección de la GPU debe gestionarse a través de **Configuración de Windows > Sistema > Pantalla > Gráficos**, no a través de FFlags como `FStringDebugGraphicsPreferredGPUName` (que está bloqueada).

</details>

---

## Desbloqueo de FPS

La FastFlag `DFIntTaskSchedulerTargetFps` ya no funciona; se eliminó de la lista de permitidos. Fishstrap proporciona un **editor de Configuración Básica Global (GBS)** integrado para manejar esto de manera segura.

### Uso del editor GBS de Fishstrap:

1. Abra Fishstrap.
2. Navegue a la sección **Global Basic Settings** (Configuración básica global).
3. Establezca el límite de tasa de fotogramas deseado (por ejemplo, `144`, `240`) o `0` para desbloquearlo.
4. Inicie Roblox a través de Fishstrap.

> [!NOTE]
> El editor GBS escribe directamente en `GlobalBasicSettings_13.xml` en el directorio de datos de la aplicación Roblox. Este es el único método seguro y compatible para cambiar el límite de la tasa de fotogramas después de la lista de permitidos.

---

## Riesgos de seguridad y antitrampas

Roblox utiliza el sistema antitrampas Hyperion (Byfron). Configurar FFlags permitidas a través de Fishstrap o `ClientAppSettings.json` es completamente seguro. Intentar eludir la lista de permitidos no lo es.

> [!CAUTION]
> Las siguientes acciones conllevan un alto riesgo de **baneos permanentes de cuenta o de hardware**. No las intente.

- **Manipulación del archivo de caché (`IxpSettings.json`):** Inyectar flags no autorizadas en archivos de caché y bloquearlos como de solo lectura es detectado como manipulación por Hyperion.
- **Edición de memoria:** El uso de herramientas para forzar la carga de flags no permitidas (por ejemplo, manipulación del intervalo de tiempo de física a través de `DFIntTimestepArbiterThresholdCFLThou`, o desvíos de texturas para wallhacks) activa baneos automatizados.
- **Programas de elusión de la lista de permitidos:** Cualquier programa que escriba directamente en la memoria del proceso del cliente para eludir el filtro de FFlags se clasifica como un exploit.
- **Inyección Luau JIT (`FFlagLuauCodegen`):** Habilitar el compilador Luau JIT mediante elusiones de memoria activa la detección de manipulación de Hyperion.

---

## FFlags obsoletas

Las siguientes flags se encuentran comúnmente en guías más antiguas, pero **ya no están en la lista de permitidos**. Agregarlas a `ClientAppSettings.json` no tiene ningún efecto: el cliente las ignora silenciosamente.

| Flag | Por qué está obsoleta |
| :--- | :--- |
| `DFIntTaskSchedulerTargetFps` | Reemplazada por el editor GBS de Fishstrap. |
| `FFlagTaskSchedulerLimitTargetFpsTo2402` | Eliminada de la lista de permitidos. |
| `FFlagGameBasicSettingsFramerateCap5` | Eliminada de la lista de permitidos. |
| `FFlagDebugDisableTelemetryEventIngest` | La supresión de telemetría está bloqueada. |
| `FFlagDebugDisableTelemetryEphemeralCounter` | La supresión de telemetría está bloqueada. |
| `FStringDebugGraphicsPreferredGPUName` | La selección de GPU debe realizarse a través de la configuración de Windows. |
| `FLogNetwork` | El registro de red está bloqueado. |
| `DFFlagEnableRequestAsyncCompression` | Las invalidaciones de compresión de red están bloqueadas. |
| `FFlagMovePreRender` | Las flags de manipulación de hilos están bloqueadas. |
| `FFlagDisablePostFx` | La eliminación del postprocesamiento está bloqueada (ventaja competitiva). |
| `FIntRenderShadowIntensity` | Las invalidaciones de la intensidad de las sombras están bloqueadas. |
| `FStringPartTexturePackTable2022` | Los paquetes de texturas personalizados están bloqueados. |
| `FFlagRenderCheckThreading` | Las flags de diagnóstico de hilos están bloqueadas. |

---

## Descargo de responsabilidad y fuentes

> [!NOTE]
> La lista de permitidos de FFlags es mantenida por Roblox Corporation y puede cambiar en cualquier momento con futuras actualizaciones del cliente. Esta guía es precisa a fecha de **julio de 2026**. Verifique siempre con la fuente oficial antes de implementar configuraciones.

**Fuente oficial:** [Allowlist for local client configuration via Fast Flags — Roblox DevForum](https://devforum.roblox.com/t/allowlist-for-local-client-configuration-via-fast-flags/3966569)
