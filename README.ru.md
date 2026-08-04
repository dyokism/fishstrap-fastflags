<h1 align="center">Руководство по FastFlags Roblox для Fishstrap</h1>
<p align="center">Проверенные и разрешенные FastFlags для Fishstrap на Windows.</p>

<p align="center">
  <b>Traducciones / Translations:</b>
  <a href="README.md">English</a> |
  <a href="README.es.md">Español</a> |
  <a href="README.zh.md">简体中文</a> |
  <a href="README.ru.md">Русский</a> |
  <a href="README.id.md">Bahasa Indonesia</a> |
  <a href="README.pt.md">Português</a>
</p>

## Содержание

- [Что такое Fishstrap?](#что-такое-fishstrap)
- [Что такое FastFlags?](#что-такое-fastflags)
- [Подтвержденные активные FFlags](#подтвержденные-активные-fflags)
  - [Рендеринг и производительность](#рендеринг-и-производительность)
  - [Стабильность и VRAM](#стабильность-и-vram)
  - [Интерфейс и окна](#интерфейс-и-окна)
- [Пресеты конфигурации](#пресеты-конфигурации)
  - [Пресет 1: Низкий уровень / встроенная графика](#пресет-1-низкий-уровень--встроенная-графика)
  - [Пресет 2: Сбалансированный / средний уровень](#пресет-2-сбалансированный--средний-уровень)
  - [Пресет 3: Максимальная графика](#пресет-3-максимальная-графика)
- [Подробные темы](#подробные-темы)
- [Снятие ограничения FPS](#снятие-ограничения-fps)
- [Безопасность и риски античита](#безопасность-и-риски-античита)
- [Устаревшие FFlags](#устаревшие-fflags)
- [Отказ от ответственности и источники](#отказ-от-ответственности-и-источники)

## Что такое Fishstrap?

Fishstrap — это лаунчер Roblox для Windows, форк Bloxstrap. Включает редактор FastFlag, разблокировку FPS через Global Basic Settings (GBS), Discord Rich Presence, очистку кэша и переключение каналов.

Путь к конфигурационному файлу: `%UserProfile%\AppData\Local\Fishstrap\Modifications\ClientSettings\ClientAppSettings.json`

## Что такое FastFlags?

FastFlags (FFlags) — внутренние переменные движка Roblox. Roblox использует локальный список разрешенных флагов (allowlist): изменить можно только одобренные флаги. Флаги вне списка игнорируются.

> [!IMPORTANT]
> В руководстве указаны только флаги из действующего allowlist.

## Подтвержденные активные FFlags

### Рендеринг и производительность

Флаги для детализации геометрии, сглаживания, освещения и графических бэкендов.

| Имя флага | Тип | Диапазон | Назначение |
| :--- | :--- | :--- | :--- |
| `DFIntCSGLevelOfDetailSwitchingDistance` | int | `0` - `10000` | Порог расстояния для детализации CSG-моделей. Меньшие значения снижают детализацию ради FPS. |
| `DFIntCSGLevelOfDetailSwitchingDistanceL12` | int | `0` - `10000` | Расстояние детализации для качества графики 1–2. |
| `DFIntCSGLevelOfDetailSwitchingDistanceL23` | int | `0` - `10000` | Расстояние детализации для качества графики 2–3. |
| `DFIntCSGLevelOfDetailSwitchingDistanceL34` | int | `0` - `10000` | Расстояние детализации для качества графики 3–4. |
| `FIntDebugForceMSAASamples` | int | `1`, `2`, `4`, `8` | Задает выборку сглаживания DirectX MSAA. |
| `DFFlagDebugPauseVoxelizer` | bool | `true` / `false` | Отключает расчет воксельного освещения. |
| `FFlagDebugSkyGray` | bool | `true` / `false` | Делает скайбокс серым и убирает звезды. |
| `FFlagDebugGraphicsPreferVulkan` | bool | `true` / `false` | Принудительно включает Vulkan. |
| `FFlagDebugGraphicsPreferD3D11` | bool | `true` / `false` | Принудительно включает DirectX 11. |
| `FFlagDebugGraphicsPreferOpenGL` | bool | `true` / `false` | Принудительно включает OpenGL. |

### Стабильность и VRAM

Флаги для управления видеопамятью.

| Имя флага | Тип | Диапазон | Назначение |
| :--- | :--- | :--- | :--- |
| `DFFlagTextureQualityOverrideEnabled` | bool | `true` / `false` | Включает ручной выбор качества текстур. |
| `DFIntTextureQualityOverride` | int | `0` - `3` | Качество текстур: 0 (по умолчанию), 1 (низкое), 2 (среднее), 3 (максимальное). |

> [!WARNING]
> Установка `DFIntTextureQualityOverride` на `3` при VRAM 4 ГБ или менее может привести к сбою видеодрайвера. Используйте `1` или `2` при малом объеме VRAM.

### Интерфейс и окна

Флаги для масштабирования, анимации и полноэкранного режима.

| Имя флага | Тип | Диапазон | Назначение |
| :--- | :--- | :--- | :--- |
| `FFlagHandleAltEnterFullscreenManually` | bool | `true` / `false` | Передает управление полноэкранным режимом движку вместо Windows DWM. |
| `DFFlagDisableDPIScale` | bool | `true` / `false` | Отключает масштабирование DPI Windows для рендеринга 1:1. |
| `FIntGrassMovementReducedMotionFactor` | int | `0` - `100` | Анимация травы. `0` отключает движение травы. |

## Пресеты конфигурации

Примените эти пресеты в редакторе Fishstrap или сохраните в:

```
%UserProfile%\AppData\Local\Fishstrap\Modifications\ClientSettings\ClientAppSettings.json
```

### Пресет 1: Низкий уровень / встроенная графика

Для встроенных видеокарт (Intel UHD, Vega) или систем с VRAM менее 4 ГБ.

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

### Пресет 2: Сбалансированный / средний уровень

Для видеокарт среднего уровня (GTX 1650, RX 580) с 4–6 ГБ VRAM.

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

### Пресет 3: Максимальная графика

Для видеокарт с 8 ГБ+ VRAM (RTX 3060+, RX 6700 XT+).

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

## Подробные темы

<details>
<summary><strong>Геометрия и уровень детализации (LOD)</strong></summary>

Сложные CSG-модели нагружают ЦП и ГП на дальних расстояниях.

Снижение `DFIntCSGLevelOfDetailSwitchingDistance` включает упрощенную геометрию на расстоянии. Хитбоксы объектов не меняются.

Переменные уровней (`L12`, `L23`, `L34`) задают пороги расстояния для каждого уровня качества графики.

</details>

<details>
<summary><strong>Качество текстур и видеопамять</strong></summary>

Текстуры высокого разрешения могут выходить за пределы VRAM, из-за чего Windows переносит данные в ОЗУ.

Установите `DFFlagTextureQualityOverrideEnabled` в `true` и `DFIntTextureQualityOverride` в `1` или `2`, чтобы ограничить размер текстур.

</details>

<details>
<summary><strong>Масштабирование и полноэкранный режим</strong></summary>

**Полноэкранный режим:** `FFlagHandleAltEnterFullscreenManually` переключает обработку Alt+Enter с Windows DWM на движок игры.

**Масштабирование DPI:** `DFFlagDisableDPIScale` отключает масштабирование области просмотра в Windows, сохраняя нативное разрешение.

</details>

<details>
<summary><strong>Графические бэкенды</strong></summary>

Roblox по умолчанию использует DirectX 11. Настройки доступны в Fishstrap в разделе **FastFlags > Rendering and graphics**:

- Флаги рендерера (`FFlagDebugGraphicsPreferVulkan`, `FFlagDebugGraphicsPreferD3D11`, `FFlagDebugGraphicsPreferOpenGL`) включают нужный бэкенд.
- Выбор видеокарты выполняется в **Параметры Windows > Система > Дисплей > Графика**, так как `FStringDebugGraphicsPreferredGPUName` заблокирован.

</details>

## Снятие ограничения FPS

Флаг `DFIntTaskSchedulerTargetFps` удален из allowlist.

Настройка лимита FPS выполняется через редактор GBS в Fishstrap:

1. Откройте Fishstrap.
2. Перейдите в **Global Basic Settings**.
3. Укажите целевой FPS (или `0` для снятия лимита).
4. Запустите Roblox.

Это меняет файл `GlobalBasicSettings_13.xml` в папке appdata Roblox.

## Безопасность и риски античита

Изменение разрешенных флагов в `ClientAppSettings.json` безопасно. Попытки обхода списка разрешенных флагов могут привести к бану системами Hyperion (Byfron).

Риски:
- **Модификация кэша (`IxpSettings.json`):** Редактирование или блокировка файлов кэша фиксируется как вмешательство.
- **Изменение памяти:** Запись флагов напрямую в память процесса влечет автоматическую блокировку.
- **Обходные утилиты:** Софт для внедрения неразрешенных флагов расценивается как эксплойт.
- **Luau JIT (`FFlagLuauCodegen`):** Принудительное включение JIT через память активирует защиту от взлома.

## Устаревшие FFlags

Эти флаги удалены из allowlist и не работают в `ClientAppSettings.json`:

| Флаг | Статус |
| :--- | :--- |
| `DFIntTaskSchedulerTargetFps` | Удален. Используйте редактор GBS. |
| `FFlagTaskSchedulerLimitTargetFpsTo2402` | Удален. |
| `FFlagGameBasicSettingsFramerateCap5` | Удален. |
| `FFlagDebugDisableTelemetryEventIngest` | Заблокирован. |
| `FFlagDebugDisableTelemetryEphemeralCounter` | Заблокирован. |
| `FStringDebugGraphicsPreferredGPUName` | Заблокирован. Используйте настройки графики Windows. |
| `FLogNetwork` | Заблокирован. |
| `DFFlagEnableRequestAsyncCompression` | Заблокирован. |
| `FFlagMovePreRender` | Заблокирован. |
| `FFlagDisablePostFx` | Заблокирован. |
| `FIntRenderShadowIntensity` | Заблокирован. |
| `FStringPartTexturePackTable2022` | Заблокирован. |
| `FFlagRenderCheckThreading` | Заблокирован. |

## Отказ от ответственности и источники

Список разрешенных флагов устанавливается Roblox Corporation и может меняться с обновлениями клиента.

[Официальное объявление allowlist на Roblox DevForum](https://devforum.roblox.com/t/allowlist-for-local-client-configuration-via-fast-flags/3966569)
