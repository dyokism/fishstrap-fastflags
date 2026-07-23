<h1 align="center">Руководство по Roblox FastFlags для Fishstrap</h1>
<p align="center">Проверенные, безопасные и разрешенные (allowlisted) FastFlags для клиента Fishstrap на Windows.</p>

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
> Это руководство было переведено с помощью ИИ. Приветствуются ручные проверки или вклад для улучшения качества. Не стесняйтесь открывать Pull Request, если обнаружите какие-либо ошибки!

---

## Содержание

- [Что такое Fishstrap?](#что-то-такое-fishstrap)
- [Что такое FastFlags?](#что-такое-fastflags)
- [Подтвержденные активные FFlags](#подтвержденные-активные-fflags)
  - [Рендеринг и производительность](#рендеринг-и-производительность)
  - [Стабильность и VRAM](#стабильность-и-vram)
  - [Интерфейс и окна](#интерфейс-и-окна)
- [Пресеты конфигурации](#пресеты-конфигурации)
  - [Пресет 1: Низкие настройки / Встроенная графика](#пресет-1-низкие-настройки--встроенная-графика)
  - [Пресет 2: Сбалансированный / Средний уровень](#пресет-2-сбалансированный--средний-уровень)
  - [Пресет 3: Максимальное качество графики](#пресет-3-максимальное-качество-графики)
- [Подробные темы](#подробные-темы)
- [Разблокировка частоты кадров (FPS)](#разблокировка-частоты-кадров-fps)
- [Риски безопасности и античит](#риски-безопасности-и-античит)
- [Устаревшие FFlags](#устаревшие-fflags)
- [Отказ от ответственности и источники](#отказ-от-ответственности-и-источники)

---

## Что такое Fishstrap?

[Fishstrap](https://git.fishstrap.app/fishstrap/fishstrap) — это бутстраппер и загрузчик на базе C# для официального клиента Roblox на Windows 10/11. Он является форком Bloxstrap и предоставляет встроенный редактор FastFlags, редактор глобальных базовых настроек (GBS) для разблокировки частоты кадров, Discord Rich Presence, автоматическую очистку кэша и переключение каналов. Fishstrap записывает конфигурацию в `%UserProfile%\AppData\Local\Fishstrap\Modifications\ClientSettings\ClientAppSettings.json`.

## Что такое FastFlags?

FastFlags (FFlags) — это внутренние переменные движка Roblox, управляющие рендерингом, интерфейсом, стабильностью и многим другим. С **29 сентября 2025 года** Roblox ввел строгий белый список (allowlist) — локально через файлы конфигурации можно переопределить лишь небольшую часть флагов. Любой флаг, не входящий в этот список, автоматически игнорируется клиентом.

> [!IMPORTANT]
> Это руководство содержит только те флаги, которые **подтверждены в текущем белом списке**. Флаги из старых руководств сообщества могут больше не работать.

---

## Подтвержденные активные FFlags

### Рендеринг и производительность

Эти флаги управляют детализацией геометрии, сглаживанием, освещением и графическими API.

| Имя флага | Тип | Диапазон значений | Что делает |
| :--- | :--- | :--- | :--- |
| `DFIntCSGLevelOfDetailSwitchingDistance` | int | `0` - `10000` | Главное расстояние отсечения LOD для CSG моделей. Меньше = лучше FPS. |
| `DFIntCSGLevelOfDetailSwitchingDistanceL12` | int | `0` - `10000` | Расстояние LOD для качества графики 1–2. |
| `DFIntCSGLevelOfDetailSwitchingDistanceL23` | int | `0` - `10000` | Расстояние LOD для качества графики 2–3. |
| `DFIntCSGLevelOfDetailSwitchingDistanceL34` | int | `0` - `10000` | Расстояние LOD для качества графики 3–4. |
| `FIntDebugForceMSAASamples` | int | `1`, `2`, `4`, `8` | Принудительно включает сглаживание DirectX MSAA (более сглаженные края, нагружает GPU). |
| `DFFlagDebugPauseVoxelizer` | bool | `true` / `false` | Отключает воксельное освещение. |
| `FFlagDebugSkyGray` | bool | `true` / `false` | Переопределяет цвет скайбокса на серый и удаляет атмосферные звезды. |
| `FFlagDebugGraphicsPreferVulkan` | bool | `true` / `false` | Предпочитает Vulkan для рендеринга. |
| `FFlagDebugGraphicsPreferD3D11` | bool | `true` / `false` | Предпочитает DirectX 11 для рендеринга. |
| `FFlagDebugGraphicsPreferOpenGL` | bool | `true` / `false` | Предпочитает OpenGL для рендеринга. |

### Стабильность и VRAM

Эти флаги помогают управлять потреблением памяти текстур и предотвращают сбои на видеокартах с ограниченным объемом видеопамяти (VRAM).

| Имя флага | Тип | Диапазон значений | Что делает |
| :--- | :--- | :--- | :--- |
| `DFFlagTextureQualityOverrideEnabled` | bool | `true` / `false` | Включает ручное управление разрешением текстур. |
| `DFIntTextureQualityOverride` | int | `0` - `3` | Устанавливает качество текстур (0 = самое низкое/по умолчанию, 1 = низкое, 2 = среднее, 3 = максимальное). |

> [!WARNING]
> Принудительная установка `DFIntTextureQualityOverride` в значение `3` на видеокартах с 4 ГБ VRAM или меньше может привести к ошибкам потери устройства DirectX или сбоям. Используйте `2` или `1` для стабильности.

### Интерфейс и окна

Эти флаги влияют на поведение полноэкранного режима, масштабирование экрана и снижение движения в Windows.

| Имя флага | Тип | Диапазон значений | Что делает |
| :--- | :--- | :--- | :--- |
| `FFlagHandleAltEnterFullscreenManually` | bool | `true` / `false` | Определяет, управляет ли переходом в полноэкранный режим по Alt+Enter сам клиент или Windows DWM. Устраняет микрофризы (micro-stuttering). |
| `DFFlagDisableDPIScale` | bool | `true` / `false` | Игнорирует масштабирование дисплея Windows (125%, 150% и т. д.) для четкого рендеринга пикселей 1:1 на мониторах с высоким разрешением (DPI). |
| `FIntGrassMovementReducedMotionFactor` | int | `0` - `100` | Управляет анимацией покачивания травы. `0` = полностью неподвижна / отключена. |

---

## Пресеты конфигурации

Вы можете применить эти пресеты с помощью встроенного редактора FastFlags в Fishstrap или вручную скопировать их в:

```
%UserProfile%\AppData\Local\Fishstrap\Modifications\ClientSettings\ClientAppSettings.json
```

### Пресет 1: Низкие настройки / Встроенная графика

Для встроенных видеокарт (Intel UHD, Vega 8) или дискретных видеокарт с объемом видеопамяти менее 4 ГБ.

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

### Пресет 2: Сбалансированный / Средний уровень

Для видеокарт среднего уровня (класса GTX 1650, RX 580) с 4–6 ГБ видеопамяти. Хороший баланс между графикой и производительностью.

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

### Пресет 3: Максимальное качество графики

Для мощных систем (RTX 3060+, RX 6700 XT+) с 8 ГБ+ видеопамяти. Включает максимальную детализацию и сглаживание.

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
> Вы можете комбинировать флаги из разных пресетов. Например, использовать сбалансированное расстояние LOD с максимальным качеством текстур, если у вашей видеокарты достаточно видеопамяти, но возникают проблемы с геометрией.

---

## Подробные темы

<details>
<summary><strong>Уровень детализации (LOD) и масштабирование геометрии</strong></summary>

Карты в Roblox часто используют сложные модели CSG (Constructive Solid Geometry). Рендеринг этих моделей на большом расстоянии создает значительную нагрузку как на CPU, так и на GPU.

Уменьшая `DFIntCSGLevelOfDetailSwitchingDistance` (например, до `1000`), вы заставляете игру заменять сложные модели на низкополигональные версии ближе к камере. Это значительно увеличивает частоту кадров, не меняя физические хитбоксы столкновений — объекты ведут себя так же, но выглядят проще издалека.

Разделение на уровни (`L12`, `L23`, `L34`) позволяет точно настроить параметры для каждого уровня качества графики, чтобы при более низких настройках оптимизация была более агрессивной.

</details>

<details>
<summary><strong>Управление VRAM и качеством текстур</strong></summary>

Когда движок запрашивает текстуры максимального качества, это может создать сильную нагрузку на видеопамять (VRAM) вашей видеокарты. В Windows драйвер DirectX может переносить избыточные данные в системную оперативную память (RAM), но это вызывает серьезные задержки и возможные ошибки «устройство потеряно».

**Решение:** Установите `DFFlagTextureQualityOverrideEnabled` в значение `true`, а `DFIntTextureQualityOverride` в значение `2` (среднее) или `1` (низкое). Это заставит движок запрашивать текстуры меньшего размера, удерживая потребление видеопамяти в пределах нормы.

</details>

<details>
<summary><strong>Полноэкранный режим и масштабирование DPI в Windows</strong></summary>

**Полноэкранный режим Alt+Enter:** Флаг `FFlagHandleAltEnterFullscreenManually` определяет, управляет ли переходами в полноэкранный режим движок Roblox или диспетчер окон рабочего стола Windows (DWM). Установка значения `true` позволяет движку управлять этим напрямую, что может устранить микрофризы и задержку ввода, вызванные конфликтами цепочки буферов (swap chain) DirectX.

**Масштабирование DPI:** Если вы используете масштабирование экрана в Windows (125%, 150% и т. д.), интерфейс Roblox может выглядеть размытым. Установка значения `true` для флага `DFFlagDisableDPIScale` принудительно заставляет клиент выполнять рендеринг на основе физических пикселей монитора, делая интерфейс четким. Обратите внимание, что элементы интерфейса могут казаться меньше на 4K-мониторах.

</details>

<details>
<summary><strong>Графический API: Vulkan и режимы рендеринга</strong></summary>

Windows-клиент Roblox по умолчанию работает на **DirectX 11**. Однако Fishstrap предоставляет выпадающее меню **"Rendering mode"** в разделе **FastFlags > Rendering and Graphics**, позволяющее выбрать **Vulkan**, **DirectX 11** или **OpenGL**.

- **Выбор режима рендеринга:** Переключение флагов рендерера (`FFlagDebugGraphicsPreferVulkan`, `FFlagDebugGraphicsPreferD3D11`, `FFlagDebugGraphicsPreferOpenGL`) принудительно задает бэкенд движка Roblox. Vulkan может обеспечить более низкое потребление памяти и уменьшение микрофризов на поддерживаемых видеокартах и драйверах.
- **Замечание о Roblox Studio:** Vulkan может испытывать проблемы со стабильностью в Roblox Studio.

Выбор видеокарты должен осуществляться через **Параметры Windows > Система > Дисплей > Графика**, а не через FFlags, такие как `FStringDebugGraphicsPreferredGPUName` (который заблокирован).

</details>

---

## Разблокировка частоты кадров (FPS)

Флаг FastFlag `DFIntTaskSchedulerTargetFps` больше не работает — он был удален из белого списка. Fishstrap предоставляет встроенный **редактор глобальных базовых настроек (GBS)** для безопасного управления этим параметром.

### Использование редактора GBS в Fishstrap:

1. Откройте Fishstrap.
2. Перейдите в раздел **Global Basic Settings** (Глобальные базовые настройки).
3. Установите желаемый лимит кадров (например, `144`, `240`) или `0` для полной разблокировки.
4. Запустите Roblox через Fishstrap.

> [!NOTE]
> Редактор GBS записывает данные напрямую в файл `GlobalBasicSettings_13.xml` в папке данных приложения Roblox. Это единственный безопасный и поддерживаемый метод изменения лимита частоты кадров после введения белого списка.

---

## Риски безопасности и античит

Roblox использует античит-систему Hyperion (Byfron). Настройка разрешенных FFlags через Fishstrap или `ClientAppSettings.json` абсолютно безопасна. Попытки обойти белый список небезопасны.

> [!CAUTION]
> Следующие действия несут высокий риск **перманентного бана аккаунта или блокировки по железу**. Не пытайтесь их выполнять.

- **Манипуляции с файлом кэша (`IxpSettings.json`):** Внедрение несанкционированных флагов в файлы кэша и установка атрибута «только для чтения» обнаруживается Hyperion как взлом.
- **Редактирование памяти:** Использование инструментов для принудительной загрузки запрещенных флагов (например, манипуляция физическим шагом времени через `DFIntTimestepArbiterThresholdCFLThou` или обход текстур для валлхаков) активирует автоматическую блокировку.
- **Программы обхода белого списка:** Любая программа, записывающая данные непосредственно в память процесса клиента для обхода фильтра FFlag, классифицируется как эксплойт.
- **Инъекция Luau JIT (`FFlagLuauCodegen`):** Включение JIT-компилятора Luau через обход памяти активирует обнаружение взлома Hyperion.

---

## Устаревшие FFlags

Следующие флаги часто встречаются в старых руководствах, но **больше не входят в белый список**. Добавление их в `ClientAppSettings.json` не дает никакого эффекта — они просто игнорируются клиентом.

| Флаг | Почему устарел |
| :--- | :--- |
| `DFIntTaskSchedulerTargetFps` | Заменен редактором GBS в Fishstrap. |
| `FFlagTaskSchedulerLimitTargetFpsTo2402` | Удален из белого списка. |
| `FFlagGameBasicSettingsFramerateCap5` | Удален из белого списка. |
| `FFlagDebugDisableTelemetryEventIngest` | Блокировка отправки телеметрии запрещена. |
| `FFlagDebugDisableTelemetryEphemeralCounter` | Блокировка отправки телеметрии запрещена. |
| `FStringDebugGraphicsPreferredGPUName` | Выбор видеокарты должен производиться через настройки Windows. |
| `FLogNetwork` | Сетевое логирование заблокировано. |
| `DFFlagEnableRequestAsyncCompression` | Переопределение сжатия сетевого трафика заблокировано. |
| `FFlagMovePreRender` | Флаги управления потоками заблокированы. |
| `FFlagDisablePostFx` | Отключение постобработки заблокировано (дает игровое преимущество). |
| `FIntRenderShadowIntensity` | Переопределение интенсивности теней заблокировано. |
| `FStringPartTexturePackTable2022` | Пользовательские паки текстур заблокированы. |
| `FFlagRenderCheckThreading` | Флаги диагностики потоков заблокированы. |

---

## Отказ от ответственности и источники

> [!NOTE]
> Белый список FFlag поддерживается корпорацией Roblox и может измениться в любое время с выходом обновлений клиента. Эта информация актуальна на **июль 2026 года**. Всегда сверяйтесь с официальным источником перед изменением конфигурации.

**Официальный источник:** [Allowlist for local client configuration via Fast Flags — Roblox DevForum](https://devforum.roblox.com/t/allowlist-for-local-client-configuration-via-fast-flags/3966569)
