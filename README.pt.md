<h1 align="center">Guia de FastFlags do Roblox para o Fishstrap</h1>
<p align="center">FastFlags verificadas e na allowlist para Fishstrap no Windows.</p>

<p align="center">
  <b>Traduções / Translations:</b>
  <a href="README.md">English</a> |
  <a href="README.es.md">Español</a> |
  <a href="README.zh.md">简体中文</a> |
  <a href="README.ru.md">Русский</a> |
  <a href="README.id.md">Bahasa Indonesia</a> |
  <a href="README.pt.md">Português</a>
</p>

## Sumário

- [O que é o Fishstrap?](#o-que-é-o-fishstrap)
- [O que são FastFlags?](#o-que-são-fastflags)
- [FFlags ativas confirmadas](#fflags-ativas-confirmadas)
  - [Renderização e desempenho](#renderização-e-desempenho)
  - [Estabilidade e VRAM](#estabilidade-e-vram)
  - [Interface e janela](#interface-e-janela)
- [Presets de configuração](#presets-de-configuração)
  - [Preset 1: Entrada / gráficos integrados](#preset-1-entrada--gráficos-integrados)
  - [Preset 2: Equilibrado / intermediário](#preset-2-equilibrado--intermediário)
  - [Preset 3: Fidelidade gráfica máxima](#preset-3-fidelidade-gráfica-máxima)
- [Tópicos detalhados](#tópicos-detalhados)
- [Desbloqueio de framerate](#desbloqueio-de-framerate)
- [Segurança e riscos de anti-cheat](#segurança-e-riscos-de-anti-cheat)
- [FFlags obsoletas](#fflags-obsoletas)
- [Aviso legal e fontes](#aviso-legal-e-fontes)

## O que é o Fishstrap?

O Fishstrap é um launcher do Roblox para Windows, baseado no Bloxstrap. Possui editor de FastFlags, desbloqueador de FPS via Global Basic Settings (GBS), Discord Rich Presence, limpeza de cache e seleção de canal.

Caminho do arquivo: `%UserProfile%\AppData\Local\Fishstrap\Modifications\ClientSettings\ClientAppSettings.json`

## O que são FastFlags?

FastFlags (FFlags) são variáveis internas do motor do Roblox. O Roblox aplica uma allowlist local: apenas flags aprovadas podem ser alteradas em arquivos de configuração. Flags fora da lista são ignoradas.

> [!IMPORTANT]
> Este guia contém apenas flags confirmadas na allowlist.

## FFlags ativas confirmadas

### Renderização e desempenho

Flags para detalhamento de geometria, anti-aliasing, iluminação e backends de renderização.

| Nome da Flag | Tipo | Intervalo de Valores | Função |
| :--- | :--- | :--- | :--- |
| `DFIntCSGLevelOfDetailSwitchingDistance` | int | `0` - `10000` | Distância limite para troca de detalhe em modelos CSG. Valores menores reduzem detalhes para aumentar FPS. |
| `DFIntCSGLevelOfDetailSwitchingDistanceL12` | int | `0` - `10000` | Distância de detalhe para Qualidade Gráfica 1–2. |
| `DFIntCSGLevelOfDetailSwitchingDistanceL23` | int | `0` - `10000` | Distância de detalhe para Qualidade Gráfica 2–3. |
| `DFIntCSGLevelOfDetailSwitchingDistanceL34` | int | `0` - `10000` | Distância de detalhe para Qualidade Gráfica 3–4. |
| `FIntDebugForceMSAASamples` | int | `1`, `2`, `4`, `8` | Define amostras de anti-aliasing DirectX MSAA. |
| `DFFlagDebugPauseVoxelizer` | bool | `true` / `false` | Desativa cálculos de iluminação voxel. |
| `FFlagDebugSkyGray` | bool | `true` / `false` | Altera o céu para cinza sólido e remove estrelas. |
| `FFlagDebugGraphicsPreferVulkan` | bool | `true` / `false` | Força o renderizador Vulkan. |
| `FFlagDebugGraphicsPreferD3D11` | bool | `true` / `false` | Força o renderizador DirectX 11. |
| `FFlagDebugGraphicsPreferOpenGL` | bool | `true` / `false` | Força o renderizador OpenGL. |

### Estabilidade e VRAM

Flags para consumo de memória de textura.

| Nome da Flag | Tipo | Intervalo de Valores | Função |
| :--- | :--- | :--- | :--- |
| `DFFlagTextureQualityOverrideEnabled` | bool | `true` / `false` | Ativa o controle manual da resolução de textura. |
| `DFIntTextureQualityOverride` | int | `0` - `3` | Define a resolução da textura: 0 (padrão), 1 (baixa), 2 (média), 3 (máxima). |

> [!WARNING]
> Definir `DFIntTextureQualityOverride` para `3` em GPUs com 4GB de VRAM ou menos pode causar travamento do driver. Use `1` ou `2` em GPUs com pouca VRAM.

### Interface e janela

Flags para escala de tela, animação e modo tela cheia.

| Nome da Flag | Tipo | Intervalo de Valores | Função |
| :--- | :--- | :--- | :--- |
| `FFlagHandleAltEnterFullscreenManually` | bool | `true` / `false` | Usa o motor do jogo em vez do Windows DWM para tela cheia com Alt+Enter. |
| `DFFlagDisableDPIScale` | bool | `true` / `false` | Desativa a escala DPI do Windows para renderização nativa 1:1. |
| `FIntGrassMovementReducedMotionFactor` | int | `0` - `100` | Define a animação da grama. `0` desativa o movimento. |

## Presets de configuração

Aplique no editor do Fishstrap ou salve diretamente em:

```
%UserProfile%\AppData\Local\Fishstrap\Modifications\ClientSettings\ClientAppSettings.json
```

### Preset 1: Entrada / gráficos integrados

Para GPUs integradas (Intel UHD, Vega) ou GPUs com menos de 4GB VRAM.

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

### Preset 2: Equilibrado / intermediário

Para GPUs intermediárias (GTX 1650, RX 580) com 4–6GB VRAM.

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

### Preset 3: Fidelidade gráfica máxima

Para GPUs com 8GB+ VRAM (RTX 3060+, RX 6700 XT+).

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

## Tópicos detalhados

<details>
<summary><strong>Escala de geometria e nível de detalhe (LOD)</strong></summary>

Modelos CSG complexos aumentam o uso de CPU e GPU a longas distâncias.

Reduzir `DFIntCSGLevelOfDetailSwitchingDistance` força geometria simplificada à distância. Hitboxes físicas não mudam.

As variáveis em camadas (`L12`, `L23`, `L34`) ajustam os limites de distância por nível de qualidade gráfica.

</details>

<details>
<summary><strong>Qualidade de textura e gestão de VRAM</strong></summary>

Texturas de alta resolução podem exceder a VRAM disponível, fazendo o Windows mover dados para a memória RAM.

Defina `DFFlagTextureQualityOverrideEnabled` como `true` e `DFIntTextureQualityOverride` como `1` ou `2` para manter o consumo dentro do limite da VRAM.

</details>

<details>
<summary><strong>Escala de exibição e tela cheia</strong></summary>

**Tela cheia:** `FFlagHandleAltEnterFullscreenManually` transfere a gestão da tela cheia do Windows DWM para o motor do jogo.

**Escala DPI:** `DFFlagDisableDPIScale` impede o Windows de redimensionar o viewport, mantendo a resolução nativa.

</details>

<details>
<summary><strong>Backends de renderização</strong></summary>

O Roblox usa DirectX 11 por padrão no Windows. O Fishstrap oferece opções em **FastFlags > Rendering and graphics**:

- As flags de renderizador (`FFlagDebugGraphicsPreferVulkan`, `FFlagDebugGraphicsPreferD3D11`, `FFlagDebugGraphicsPreferOpenGL`) forçam um backend específico.
- A GPU deve ser selecionada em **Configurações do Windows > Sistema > Exibição > Gráficos**, pois `FStringDebugGraphicsPreferredGPUName` está bloqueada.

</details>

## Desbloqueio de framerate

A flag `DFIntTaskSchedulerTargetFps` foi removida da allowlist.

Ajuste o limite de FPS pelo editor GBS do Fishstrap:

1. Abra o Fishstrap.
2. Vá em **Global Basic Settings**.
3. Defina o valor de FPS (ou `0` para ilimitado).
4. Inicie o Roblox.

Isso altera o arquivo `GlobalBasicSettings_13.xml` no diretório appdata do Roblox.

## Segurança e riscos de anti-cheat

Configurar flags da allowlist em `ClientAppSettings.json` é seguro. Tentar burlar a lista gera risco de banimento no Hyperion (Byfron).

Riscos:
- **Manipulação de cache (`IxpSettings.json`):** Editar ou bloquear arquivos de cache ativa a detecção de adulteração.
- **Modificação de memória:** Injetar flags na memória do processo gera bloqueio automático.
- **Utilitários de bypass:** Programas para injetar flags não permitidas são considerados exploits.
- **Luau JIT (`FFlagLuauCodegen`):** Forçar JIT via memória dispara o sistema anti-tamper.

## FFlags obsoletas

Estas flags não estão mais na allowlist e não funcionam no `ClientAppSettings.json`:

| Flag | Status |
| :--- | :--- |
| `DFIntTaskSchedulerTargetFps` | Removida. Use o editor GBS. |
| `FFlagTaskSchedulerLimitTargetFpsTo2402` | Removida. |
| `FFlagGameBasicSettingsFramerateCap5` | Removida. |
| `FFlagDebugDisableTelemetryEventIngest` | Bloqueada. |
| `FFlagDebugDisableTelemetryEphemeralCounter` | Bloqueada. |
| `FStringDebugGraphicsPreferredGPUName` | Bloqueada. Use as Configurações de Gráficos do Windows. |
| `FLogNetwork` | Bloqueada. |
| `DFFlagEnableRequestAsyncCompression` | Bloqueada. |
| `FFlagMovePreRender` | Bloqueada. |
| `FFlagDisablePostFx` | Bloqueada. |
| `FIntRenderShadowIntensity` | Bloqueada. |
| `FStringPartTexturePackTable2022` | Bloqueada. |
| `FFlagRenderCheckThreading` | Bloqueada. |

## Aviso legal e fontes

As regras da allowlist são definidas pela Roblox Corporation e podem mudar com atualizações do cliente.

[Comunicado de allowlist no Roblox DevForum](https://devforum.roblox.com/t/allowlist-for-local-client-configuration-via-fast-flags/3966569)
