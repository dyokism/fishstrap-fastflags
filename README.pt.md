<h1 align="center">Guia de Roblox FastFlags para Fishstrap</h1>
<p align="center">FastFlags verificadas, seguras e permitidas (allowlisted) para o cliente Fishstrap no Windows.</p>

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
> Este guia foi traduzido usando IA. Revisões ou contribuições humanas são bem-vindas para melhorar a qualidade. Sinta-se à vontade para abrir um Pull Request se encontrar algum erro!

---

## Sumário

- [O que é o Fishstrap?](#o-que-é-o-fishstrap)
- [O que são FastFlags?](#o-que-são-fastflags)
- [FFlags Ativas Confirmadas](#fflags-ativas-confirmadas)
  - [Renderização e Desempenho](#renderização-e-desempenho)
  - [Estabilidade e VRAM](#estabilidade-e-vram)
  - [Interface e Janelas](#interface-e-janelas)
- [Presets de Configuração](#presets-de-configuração)
  - [Preset 1: Low-End / Gráficos Integrados](#preset-1-low-end--gráficos-integrados)
  - [Preset 2: Equilibrado / Intermediário](#preset-2-equilibrado--intermediário)
  - [Preset 3: Fidelidade Gráfica Máxima](#preset-3-fidelidade-gráfica-máxima)
- [Tópicos Detalhados](#tópicos-detalhados)
- [Desbloqueio de Taxa de Quadros (FPS)](#desbloqueio-de-taxa-de-quadros-fps)
- [Riscos de Segurança e Anti-Cheat](#riscos-de-segurança-e-anti-cheat)
- [FFlags Obsoletas (Deprecated)](#fflags-obsoletas-deprecated)
- [Isenção de Responsabilidade e Fontes](#isenção-de-responsabilidade-e-fontes)

---

## O que é o Fishstrap?

[Fishstrap](https://git.fishstrap.app/fishstrap/fishstrap) é um bootstrapper e launcher em C# para o cliente nativo do Roblox no Windows 10/11. É um fork do Bloxstrap e fornece um editor de FastFlags integrado, um editor de Configurações Básicas Globais (GBS) para desbloqueio de FPS, Discord Rich Presence, limpeza automatizada de cache e troca de canal. O Fishstrap grava as configurações em `%UserProfile%\AppData\Local\Fishstrap\Modifications\ClientSettings\ClientAppSettings.json`.

## O que são FastFlags?

FastFlags (FFlags) são variáveis internas da engine do Roblox que controlam a renderização, interface, estabilidade e mais. Desde **29 de setembro de 2025**, o Roblox aplica uma lista de permissões (allowlist) rígida — apenas um pequeno subconjunto de flags pode ser substituído localmente por meio de arquivos de configuração. Qualquer flag que não esteja na lista de permissões é silenciosamente ignorada pelo cliente.

> [!IMPORTANT]
> Este guia cobre apenas as flags que estão **confirmadas na lista de permissões atual**. Flags de guias comunitários mais antigos podem não funcionar mais.

---

## FFlags Ativas Confirmadas

### Renderização e Desempenho

Essas flags controlam o nível de detalhes geométricos, anti-aliasing, iluminação e APIs de renderização.

| Nome da Flag | Tipo | Intervalo de Valores | O que faz |
| :--- | :--- | :--- | :--- |
| `DFIntCSGLevelOfDetailSwitchingDistance` | int | `0` - `10000` | Distância principal de corte de LOD para modelos CSG. Menor = melhor FPS. |
| `DFIntCSGLevelOfDetailSwitchingDistanceL12` | int | `0` - `10000` | Distância LOD para Qualidade Gráfica 1–2. |
| `DFIntCSGLevelOfDetailSwitchingDistanceL23` | int | `0` - `10000` | Distância LOD para Qualidade Gráfica 2–3. |
| `DFIntCSGLevelOfDetailSwitchingDistanceL34` | int | `0` - `10000` | Distância LOD para Qualidade Gráfica 3–4. |
| `FIntDebugForceMSAASamples` | int | `1`, `2`, `4`, `8` | Força o anti-aliasing DirectX MSAA (bordas mais suaves, custa taxa de preenchimento da GPU). |
| `DFFlagDebugPauseVoxelizer` | bool | `true` / `false` | Desativa a iluminação por voxels. |
| `FFlagDebugSkyGray` | bool | `true` / `false` | Altera a cor do skybox para cinza e remove estrelas atmosféricas. |
| `FFlagDebugGraphicsPreferVulkan` | bool | `true` / `false` | Prefere Vulkan para renderização. |
| `FFlagDebugGraphicsPreferD3D11` | bool | `true` / `false` | Prefere DirectX 11 para renderização. |
| `FFlagDebugGraphicsPreferOpenGL` | bool | `true` / `false` | Prefere OpenGL para renderização. |

### Estabilidade e VRAM

Essas flags ajudam a gerenciar a pressão sobre a memória de textura e evitam falhas em GPUs com VRAM limitada.

| Nome da Flag | Tipo | Intervalo de Valores | O que faz |
| :--- | :--- | :--- | :--- |
| `DFFlagTextureQualityOverrideEnabled` | bool | `true` / `false` | Habilita o controle manual sobre a resolução das texturas. |
| `DFIntTextureQualityOverride` | int | `0` - `3` | Define a qualidade das texturas (0 = mínima/padrão, 1 = baixa, 2 = média, 3 = máxima). |

> [!WARNING]
> Forçar `DFIntTextureQualityOverride` para `3` em GPUs com 4 GB de VRAM ou menos pode causar erros de dispositivo perdido do DirectX ou falhas. Use `2` ou `1` para estabilidade.

### Interface e Janelas

Essas flags afetam o comportamento de tela cheia, o dimensionamento da tela e a redução de movimento no Windows.

| Nome da Flag | Tipo | Intervalo de Valores | O que faz |
| :--- | :--- | :--- | :--- |
| `FFlagHandleAltEnterFullscreenManually` | bool | `true` / `false` | Controla se o cliente ou o Windows DWM gerencia as transições de tela cheia com Alt+Enter. Corrige micro-travamentos (micro-stuttering). |
| `DFFlagDisableDPIScale` | bool | `true` / `false` | Ignora o dimensionamento de tela do Windows (125%, 150%, etc.) para renderização nítida de 1:1 pixel em monitores com alto DPI. |
| `FIntGrassMovementReducedMotionFactor` | int | `0` - `100` | Controla a animação de ondulação da grama. `0` = completamente congelada / desativada. |

---

## Presets de Configuração

Você pode aplicar estes presets usando o editor de FastFlags integrado do Fishstrap, ou colá-los manualmente em:

```
%UserProfile%\AppData\Local\Fishstrap\Modifications\ClientSettings\ClientAppSettings.json
```

### Preset 1: Low-End / Gráficos Integrados

Para GPUs integradas (Intel UHD, Vega 8) ou GPUs dedicadas com menos de 4 GB de VRAM.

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

### Preset 2: Equilibrado / Intermediário

Para GPUs intermediárias (classe GTX 1650, RX 580) com 4–6 GB de VRAM. Bom equilíbrio entre visual e desempenho.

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

### Preset 3: Fidelidade Gráfica Máxima

Para sistemas de alto desempenho (RTX 3060+, RX 6700 XT+) com 8 GB+ de VRAM. Força o máximo de detalhes e anti-aliasing.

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
> Você pode misturar e combinar flags entre presets. Por exemplo, use as distâncias de LOD do preset Equilibrado com a qualidade de textura Máxima se sua GPU tiver VRAM suficiente, mas sofrer com a geometria.

---

## Tópicos Detalhados

<details>
<summary><strong>Nivel de Detalhe (LOD) & Dimensionamento Geométrico</strong></summary>

Os mapas do Roblox costumam usar uniões complexas de Geometria Sólida Construtiva (CSG). Renderizar esses objetos a longas distâncias sobrecarrega bastante tanto o processador (CPU) quanto a GPU.

Ao diminuir o valor de `DFIntCSGLevelOfDetailSwitchingDistance` (por exemplo, para `1000`), você força o jogo a trocar modelos complexos por versões de poucos polígonos mais perto da câmera. Isso melhora o FPS significativamente sem alterar as caixas de colisão física (hitboxes) — os objetos se comportam exatamente da mesma forma, apenas parecem mais simples de longe.

As variantes divididas por níveis (`L12`, `L23`, `L34`) permitem ajustar essa configuração por nível de qualidade gráfica, de modo que configurações de qualidade mais baixas apliquem a otimização de forma mais agressiva.

</details>

<details>
<summary><strong>Gerenciamento de VRAM & Qualidade de Textura</strong></summary>

Quando a engine solicita texturas de qualidade máxima, isso pode colocar uma carga pesada sobre a VRAM da sua GPU. No Windows, o driver do DirectX pode transferir o excesso de dados para a memória RAM do sistema, mas isso gera travamentos severos e riscos de erro do tipo "dispositivo DirectX perdido".

**A solução:** Defina `DFFlagTextureQualityOverrideEnabled` como `true` e `DFIntTextureQualityOverride` como `2` (média) ou `1` (baixa). Isso força a engine a solicitar texturas menores, mantendo o uso de VRAM sob controle.

</details>

<details>
<summary><strong>Tela Cheia & Escala de DPI no Windows</strong></summary>

**Tela cheia com Alt+Enter:** A flag `FFlagHandleAltEnterFullscreenManually` controla se a engine do Roblox ou o Windows Desktop Window Manager (DWM) lida com as transições de tela cheia. Definir isso como `true` permite que a engine gerencie isso diretamente, o que pode corrigir micro-travamentos e atrasos na resposta (input lag) causados por conflitos na swap chain do DirectX.

**Escala de DPI:** Se você utiliza o dimensionamento de tela do Windows (125%, 150%, etc.), a interface do Roblox pode parecer borrada. Definir `DFFlagDisableDPIScale` como `true` força o cliente a renderizar com base na grade nativa de pixels do monitor, proporcionando uma interface nítida. Note que os elementos da interface podem parecer menores em monitores 4K.

</details>

<details>
<summary><strong>API Gráfica: Vulkan e Modos de Renderização</strong></summary>

O cliente do Roblox para Windows roda em **DirectX 11** por padrão. No entanto, o Fishstrap fornece um menu suspenso **"Rendering mode"** na seção **FastFlags > Rendering and Graphics**, permitindo aos usuários selecionar **Vulkan**, **DirectX 11** ou **OpenGL**.

- **Seleção de Modo de Renderização:** Alternar as flags de renderizador (`FFlagDebugGraphicsPreferVulkan`, `FFlagDebugGraphicsPreferD3D11`, `FFlagDebugGraphicsPreferOpenGL`) força o backend da engine do Roblox. O Vulkan pode oferecer menor uso de memória e redução de micro-stuttering em GPUs e drivers suportados.
- **Nota sobre Roblox Studio:** O Vulkan pode apresentar problemas de estabilidade no Roblox Studio.

A seleção da placa de vídeo deve ser configurada através de **Configurações do Windows > Sistema > Tela > Elementos Gráficos**, e não por FFlags como `FStringDebugGraphicsPreferredGPUName` (que é bloqueada).

</details>

---

## Desbloqueio de Taxa de Quadros (FPS)

A FastFlag `DFIntTaskSchedulerTargetFps` não funciona mais — ela foi removida da lista de permissões. O Fishstrap fornece um **editor de Configurações Básicas Globais (GBS)** integrado para realizar esse desbloqueio com segurança.

### Usando o Editor GBS do Fishstrap:

1. Abra o Fishstrap.
2. Navegue até a seção de **Global Basic Settings**.
3. Defina o limite de FPS desejado (por exemplo, `144`, `240`) ou digite `0` para desbloquear totalmente.
4. Inicie o Roblox pelo Fishstrap.

> [!NOTE]
> O editor GBS grava as informações diretamente no arquivo `GlobalBasicSettings_13.xml` no diretório de dados do aplicativo Roblox. Este é o único método seguro e suportado para alterar o limite de quadros por segundo após a implementação da lista de permissões.

---

## Riscos de Segurança e Anti-Cheat

O Roblox utiliza a tecnologia anti-cheat Hyperion (Byfron). Configurar FFlags permitidas pelo Fishstrap ou pelo arquivo `ClientAppSettings.json` é totalmente seguro. No entanto, tentar burlar a lista de permissões não é.

> [!CAUTION]
> As ações a seguir apresentam um alto risco de **banimento permanente da conta ou do hardware (HWID ban)**. Não tente realizá-las.

- **Manipulação de arquivos de cache (`IxpSettings.json`):** Injetar flags não autorizadas em arquivos de cache e travá-los como somente leitura é detectado como adulteração pelo Hyperion.
- **Edição de memória:** Utilizar ferramentas para forçar a ativação de flags bloqueadas (como alteração do compasso de física por meio da flag `DFIntTimestepArbiterThresholdCFLThou` ou modificação de texturas para obter vantagens de visão por trás de paredes) ativa banimentos automáticos.
- **Programas de desvio da lista de permissões:** Qualquer programa que grave dados diretamente na memória do processo do cliente para burlar o filtro de FFlags é classificado como um exploit.
- **Injeção de Luau JIT (`FFlagLuauCodegen`):** Habilitar o compilador JIT do Luau através de desvios na memória aciona a detecção anti-tamper do Hyperion.

---

## FFlags Obsoletas (Deprecated)

As flags a seguir costumam ser encontradas em guias antigos, mas **não estão mais na lista de permissões**. Adicioná-las ao arquivo `ClientAppSettings.json` terá efeito zero — elas serão ignoradas de forma silenciosa.

| Flag | Por que está obsoleta |
| :--- | :--- |
| `DFIntTaskSchedulerTargetFps` | Substituída pelo editor GBS do Fishstrap. |
| `FFlagTaskSchedulerLimitTargetFpsTo2402` | Removida da lista de permissões. |
| `FFlagGameBasicSettingsFramerateCap5` | Removida da lista de permissões. |
| `FFlagDebugDisableTelemetryEventIngest` | Bloqueio de envio de telemetria foi impedido. |
| `FFlagDebugDisableTelemetryEphemeralCounter` | Bloqueio de envio de telemetria foi impedido. |
| `FStringDebugGraphicsPreferredGPUName` | A seleção da GPU deve ser feita através das configurações do Windows. |
| `FLogNetwork` | O registro de tráfego de rede foi bloqueado. |
| `DFFlagEnableRequestAsyncCompression` | Substituição da compressão de rede foi bloqueada. |
| `FFlagMovePreRender` | Flags de manipulação de threads foram bloqueadas. |
| `FFlagDisablePostFx` | A remoção de pós-processamento foi bloqueada (vantagem competitiva). |
| `FIntRenderShadowIntensity` | A modificação da intensidade das sombras foi bloqueada. |
| `FStringPartTexturePackTable2022` | Pacotes de texturas personalizados foram bloqueados. |
| `FFlagRenderCheckThreading` | Flags de diagnóstico de processamento em threads foram bloqueadas. |

---

## Isenção de Responsabilidade e Fontes

> [!NOTE]
> A lista de permissões de FFlags é mantida pela Roblox Corporation e pode ser alterada a qualquer momento em futuras atualizações do cliente. Este guia é preciso até **julho de 2026**. Sempre verifique com a fonte oficial antes de implantar configurações.

**Fonte Oficial:** [Allowlist for local client configuration via Fast Flags — Roblox DevForum](https://devforum.roblox.com/t/allowlist-for-local-client-configuration-via-fast-flags/3966569)
