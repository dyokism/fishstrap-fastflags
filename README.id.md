<h1 align="center">Panduan FastFlags Roblox untuk Fishstrap</h1>
<p align="center">FastFlags terverifikasi dan masuk allowlist untuk Fishstrap di Windows.</p>

<p align="center">
  <b>Traducciones / Translations:</b>
  <a href="README.md">English</a> |
  <a href="README.es.md">Español</a> |
  <a href="README.zh.md">简体中文</a> |
  <a href="README.ru.md">Русский</a> |
  <a href="README.id.md">Bahasa Indonesia</a> |
  <a href="README.pt.md">Português</a>
</p>

## Daftar isi

- [Apa itu Fishstrap?](#apa-itu-fishstrap)
- [Apa itu FastFlags?](#apa-itu-fastflags)
- [FFlags aktif yang terkonfirmasi](#fflags-aktif-yang-terkonfirmasi)
  - [Rendering & performa](#rendering--performa)
  - [Stabilitas & VRAM](#stabilitas--vram)
  - [UI & jendela](#ui--jendela)
- [Preset konfigurasi](#preset-konfigurasi)
  - [Preset 1: Kelas bawah / grafis terintegrasi](#preset-1-kelas-bawah--grafis-terintegrasi)
  - [Preset 2: Seimbang / kelas menengah](#preset-2-seimbang--kelas-menengah)
  - [Preset 3: Kualitas grafis maksimal](#preset-3-kualitas-grafis-maksimal)
- [Topik mendalam](#topik-mendalam)
- [Membuka batas framerate](#membuka-batas-framerate)
- [Keamanan & risiko anti-cheat](#keamanan--risiko-anti-cheat)
- [FFlags yang usang](#fflags-yang-usang)
- [Penyangkalan & sumber](#penyangkalan--sumber)

## Apa itu Fishstrap?

Fishstrap adalah launcher Windows untuk Roblox, forked dari Bloxstrap. Fiturnya meliputi editor FastFlag, pembuka batas framerate via Global Basic Settings (GBS), Discord Rich Presence, pembersihan cache, dan pergantian channel.

Lokasi file konfigurasi: `%UserProfile%\AppData\Local\Fishstrap\Modifications\ClientSettings\ClientAppSettings.json`

## Apa itu FastFlags?

FastFlags (FFlags) adalah variabel internal engine Roblox. Roblox menerapkan allowlist lokal: hanya flag yang disetujui yang dapat diubah melalui file konfigurasi. Flag di luar allowlist akan diabaikan.

> [!IMPORTANT]
> Panduan ini hanya mencantumkan flag yang terkonfirmasi masuk allowlist.

## FFlags aktif yang terkonfirmasi

### Rendering & performa

Flag untuk detail geometri, anti-aliasing, pencahayaan, dan backend rendering.

| Nama Flag | Tipe | Rentang Nilai | Fungsi |
| :--- | :--- | :--- | :--- |
| `DFIntCSGLevelOfDetailSwitchingDistance` | int | `0` - `10000` | Ambang jarak detail model CSG. Nilai lebih rendah mengurangi detail geometri untuk FPS lebih tinggi. |
| `DFIntCSGLevelOfDetailSwitchingDistanceL12` | int | `0` - `10000` | Jarak detail untuk Kualitas Grafis 1–2. |
| `DFIntCSGLevelOfDetailSwitchingDistanceL23` | int | `0` - `10000` | Jarak detail untuk Kualitas Grafis 2–3. |
| `DFIntCSGLevelOfDetailSwitchingDistanceL34` | int | `0` - `10000` | Jarak detail untuk Kualitas Grafis 3–4. |
| `FIntDebugForceMSAASamples` | int | `1`, `2`, `4`, `8` | Menentukan sampel anti-aliasing DirectX MSAA. |
| `DFFlagDebugPauseVoxelizer` | bool | `true` / `false` | Menonaktifkan kalkulasi pencahayaan voxel. |
| `FFlagDebugSkyGray` | bool | `true` / `false` | Mengubah warna skybox menjadi abu-abu polos dan menghapus bintang. |
| `FFlagDebugGraphicsPreferVulkan` | bool | `true` / `false` | Memaksa penggunaan renderer Vulkan. |
| `FFlagDebugGraphicsPreferD3D11` | bool | `true` / `false` | Memaksa penggunaan renderer DirectX 11. |
| `FFlagDebugGraphicsPreferOpenGL` | bool | `true` / `false` | Memaksa penggunaan renderer OpenGL. |

### Stabilitas & VRAM

Flag untuk penggunaan memori tekstur.

| Nama Flag | Tipe | Rentang Nilai | Fungsi |
| :--- | :--- | :--- | :--- |
| `DFFlagTextureQualityOverrideEnabled` | bool | `true` / `false` | Mengaktifkan pengaturan manual resolusi tekstur. |
| `DFIntTextureQualityOverride` | int | `0` - `3` | Mengatur resolusi tekstur: 0 (default), 1 (rendah), 2 (sedang), 3 (maksimal). |

> [!WARNING]
> Mengatur `DFIntTextureQualityOverride` ke `3` pada GPU dengan VRAM 4GB atau kurang dapat menyebabkan crash driver. Gunakan `1` atau `2` untuk hardware VRAM rendah.

### UI & jendela

Flag untuk skala tampilan, animasi gerakan, dan mode layar penuh.

| Nama Flag | Tipe | Rentang Nilai | Fungsi |
| :--- | :--- | :--- | :--- |
| `FFlagHandleAltEnterFullscreenManually` | bool | `true` / `false` | Menggunakan engine alih-alih Windows DWM untuk sakelar layar penuh Alt+Enter. |
| `DFFlagDisableDPIScale` | bool | `true` / `false` | Menonaktifkan skala DPI Windows untuk rendering piksel 1:1. |
| `FIntGrassMovementReducedMotionFactor` | int | `0` - `100` | Mengatur skala animasi gerakan rumput. `0` menonaktifkan animasi rumput. |

## Preset konfigurasi

Terapkan preset ini di editor FastFlag Fishstrap atau simpan langsung ke:

```
%UserProfile%\AppData\Local\Fishstrap\Modifications\ClientSettings\ClientAppSettings.json
```

### Preset 1: Kelas bawah / grafis terintegrasi

Untuk GPU terintegrasi (Intel UHD, Vega) atau GPU diskret di bawah 4GB VRAM.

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

### Preset 2: Seimbang / kelas menengah

Untuk GPU kelas menengah (GTX 1650, RX 580) dengan VRAM 4–6GB.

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

### Preset 3: Kualitas grafis maksimal

Untuk GPU dengan VRAM 8GB+ (RTX 3060+, RX 6700 XT+).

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

## Topik mendalam

<details>
<summary><strong>Penskalaan geometri dan level of detail (LOD)</strong></summary>

Model CSG kompleks meningkatkan beban CPU dan GPU pada jarak rendisi jauh.

Menurunkan `DFIntCSGLevelOfDetailSwitchingDistance` memaksa geometri lebih sederhana pada jarak jauh. Hitbox fisik tidak berubah.

Variabel bertingkat (`L12`, `L23`, `L34`) mengatur ambang jarak per tingkat kualitas grafis.

</details>

<details>
<summary><strong>Kualitas tekstur dan manajemen VRAM</strong></summary>

Tekstur resolusi tinggi dapat melebihi kapasitas memori GPU, memaksa Windows memindahkan data tekstur ke RAM sistem.

Atur `DFFlagTextureQualityOverrideEnabled` ke `true` dan `DFIntTextureQualityOverride` ke `1` atau `2` untuk membatasi ukuran tekstur agar tetap dalam batas VRAM.

</details>

<details>
<summary><strong>Skala tampilan dan layar penuh</strong></summary>

**Mode layar penuh:** `FFlagHandleAltEnterFullscreenManually` mengalihkan penanganan layar penuh Alt+Enter dari Windows DWM ke engine.

**Skala DPI:** `DFFlagDisableDPIScale` menghentikan Windows dari menskalakan viewport, menjaga resolusi tampilan asli.

</details>

<details>
<summary><strong>Backend renderer</strong></summary>

Roblox menggunakan DirectX 11 secara default di Windows. Fishstrap menyediakan opsi renderer di bawah **FastFlags > Rendering and graphics**:

- Flag renderer (`FFlagDebugGraphicsPreferVulkan`, `FFlagDebugGraphicsPreferD3D11`, `FFlagDebugGraphicsPreferOpenGL`) memaksa backend tertentu.
- Pemilihan GPU harus diatur di **Pengaturan Windows > Sistem > Tampilan > Grafis**, karena `FStringDebugGraphicsPreferredGPUName` diblokir.

</details>

## Membuka batas framerate

Flag `DFIntTaskSchedulerTargetFps` telah dihapus dari allowlist.

Atur target FPS menggunakan editor GBS Fishstrap:

1. Buka Fishstrap.
2. Buka **Global Basic Settings**.
3. Atur nilai target FPS (atau `0` untuk tanpa batas).
4. Jalankan Roblox.

Langkah ini mengubah file `GlobalBasicSettings_13.xml` langsung di direktori app data Roblox.

## Keamanan & risiko anti-cheat

Mengubah flag yang ada di allowlist dalam `ClientAppSettings.json` diperbolehkan. Memintas allowlist berisiko pemblokiran akun/perangkat di bawah Hyperion (Byfron).

Risiko:
- **Manipulasi file cache (`IxpSettings.json`):** Mengedit atau mengunci file cache memicu deteksi manipulasi.
- **Modifikasi memori:** Menulis flag langsung ke memori proses memicu deteksi otomatis.
- **Utilitas bypass:** Software untuk menyuntikkan flag yang tidak disetujui dianggap sebagai exploit.
- **Luau JIT (`FFlagLuauCodegen`):** Memaksa flag JIT via modifikasi memori memicu deteksi anti-tamper.

## FFlags yang usang

Flag ini tidak lagi ada di allowlist dan tidak berpengaruh dalam `ClientAppSettings.json`:

| Flag | Status |
| :--- | :--- |
| `DFIntTaskSchedulerTargetFps` | Dihapus. Gunakan editor GBS. |
| `FFlagTaskSchedulerLimitTargetFpsTo2402` | Dihapus. |
| `FFlagGameBasicSettingsFramerateCap5` | Dihapus. |
| `FFlagDebugDisableTelemetryEventIngest` | Diblokir. |
| `FFlagDebugDisableTelemetryEphemeralCounter` | Diblokir. |
| `FStringDebugGraphicsPreferredGPUName` | Diblokir. Gunakan Pengaturan Grafis Windows. |
| `FLogNetwork` | Diblokir. |
| `DFFlagEnableRequestAsyncCompression` | Diblokir. |
| `FFlagMovePreRender` | Diblokir. |
| `FFlagDisablePostFx` | Diblokir. |
| `FIntRenderShadowIntensity` | Diblokir. |
| `FStringPartTexturePackTable2022` | Diblokir. |
| `FFlagRenderCheckThreading` | Diblokir. |

## Penyangkalan & sumber

Aturan allowlist ditentukan oleh Roblox Corporation dan dapat berubah antar pembaruan klien.

[Pengumuman allowlist Roblox DevForum](https://devforum.roblox.com/t/allowlist-for-local-client-configuration-via-fast-flags/3966569)
