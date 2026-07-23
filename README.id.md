<h1 align="center">Panduan FastFlags Roblox untuk Fishstrap</h1>
<p align="center">FastFlags yang terverifikasi, aman, dan masuk allowlist untuk Fishstrap di Windows.</p>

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

## Daftar Isi

- [Apa itu Fishstrap?](#apa-itu-fishstrap)
- [Apa itu FastFlags?](#apa-itu-fastflags)
- [FFlags Aktif yang Terkonfirmasi](#fflags-aktif-yang-terkonfirmasi)
  - [Rendering & Performa](#rendering--performa)
  - [Stabilitas & VRAM](#stabilitas--vram)
  - [UI & Jendela](#ui--jendela)
- [Preset Konfigurasi](#preset-konfigurasi)
  - [Preset 1: Kelas Bawah (Low-End) / Grafis Terintegrasi](#preset-1-kelas-bawah-low-end--grafis-terintegrasi)
  - [Preset 2: Seimbang (Balanced) / Kelas Menengah (Mid-Range)](#preset-2-seimbang-balanced--kelas-menengah-mid-range)
  - [Preset 3: Kualitas Grafis Maksimal](#preset-3-kualitas-grafis-maksimal)
- [Topik Mendalam](#topik-mendalam)
- [Membuka Batas Framerate (FPS)](#membuka-batas-framerate-fps)
- [Keamanan & Risiko Anti-Cheat](#keamanan--risiko-anti-cheat)
- [FFlags yang Usang (Deprecated)](#fflags-yang-usang-deprecated)
- [Pernyataan Penyangkalan (Disclaimer) & Sumber](#pernyataan-penyangkalan-disclaimer--sumber)

---

## Apa itu Fishstrap?

[Fishstrap](https://git.fishstrap.app/fishstrap/fishstrap) adalah bootstrapper dan peluncur (launcher) berbasis C# untuk klien Roblox native pada Windows 10/11. Aplikasi ini merupakan fork dari Bloxstrap dan menyediakan editor FastFlag bawaan, editor Global Basic Settings (GBS) untuk membuka batas framerate, Discord Rich Presence, pembersihan cache otomatis, dan pergantian saluran (channel). Fishstrap menulis konfigurasi ke `%UserProfile%\AppData\Local\Fishstrap\Modifications\ClientSettings\ClientAppSettings.json`.

## Apa itu FastFlags?

FastFlags (FFlags) adalah variabel internal engine Roblox yang mengontrol rendering, UI, stabilitas, dan banyak lagi. Sejak **29 September 2025**, Roblox menerapkan allowlist yang ketat — hanya sebagian kecil flag yang dapat diubah secara lokal melalui file konfigurasi. Flag apa pun yang tidak ada dalam allowlist akan diabaikan secara diam-diam oleh klien.

> [!IMPORTANT]
> Panduan ini hanya mencakup flag yang **terkonfirmasi ada di dalam allowlist saat ini**. Flag dari panduan komunitas yang lebih lama mungkin tidak berfungsi lagi.

---

## FFlags Aktif yang Terkonfirmasi

### Rendering & Performa

Flag ini mengontrol detail geometri, anti-aliasing, pencahayaan, dan API rendering.

| Nama Flag | Tipe | Rentang Nilai | Fungsi / Kegunaan |
| :--- | :--- | :--- | :--- |
| `DFIntCSGLevelOfDetailSwitchingDistance` | int | `0` - `10000` | Jarak master culling LOD untuk model CSG. Semakin rendah = FPS semakin baik. |
| `DFIntCSGLevelOfDetailSwitchingDistanceL12` | int | `0` - `10000` | Jarak LOD untuk Kualitas Grafis 1–2. |
| `DFIntCSGLevelOfDetailSwitchingDistanceL23` | int | `0` - `10000` | Jarak LOD untuk Kualitas Grafis 2–3. |
| `DFIntCSGLevelOfDetailSwitchingDistanceL34` | int | `0` - `10000` | Jarak LOD untuk Kualitas Grafis 3–4. |
| `FIntDebugForceMSAASamples` | int | `1`, `2`, `4`, `8` | Memaksa anti-aliasing DirectX MSAA (tepi lebih halus, membebani GPU). |
| `DFFlagDebugPauseVoxelizer` | bool | `true` / `false` | Menonaktifkan pencahayaan voxel. |
| `FFlagDebugSkyGray` | bool | `true` / `false` | Mengubah warna skybox menjadi abu-abu. |
| `FFlagDebugGraphicsPreferVulkan` | bool | `true` / `false` | Memprioritaskan Vulkan untuk rendering. |
| `FFlagDebugGraphicsPreferD3D11` | bool | `true` / `false` | Memprioritaskan DirectX 11 untuk rendering. |
| `FFlagDebugGraphicsPreferOpenGL` | bool | `true` / `false` | Memprioritaskan OpenGL untuk rendering. |

### Stabilitas & VRAM

Flag ini membantu mengelola tekanan memori tekstur dan mencegah crash pada GPU dengan VRAM terbatas.

| Nama Flag | Tipe | Rentang Nilai | Fungsi / Kegunaan |
| :--- | :--- | :--- | :--- |
| `DFFlagTextureQualityOverrideEnabled` | bool | `true` / `false` | Mengaktifkan kontrol manual atas resolusi tekstur. |
| `DFIntTextureQualityOverride` | int | `0` - `3` | Mengatur kualitas tekstur (0 = terendah/default, 1 = rendah, 2 = sedang, 3 = maksimal). |

> [!WARNING]
> Memaksa `DFIntTextureQualityOverride` ke `3` pada GPU dengan VRAM 4GB atau kurang dapat menyebabkan kesalahan perangkat DirectX hilang (device lost) atau crash. Gunakan `2` or `1` untuk stabilitas.

### UI & Jendela

Flag ini memengaruhi perilaku layar penuh (fullscreen), penskalaan tampilan, dan kenyamanan gerakan pada Windows.

| Nama Flag | Tipe | Rentang Nilai | Fungsi / Kegunaan |
| :--- | :--- | :--- | :--- |
| `FFlagHandleAltEnterFullscreenManually` | bool | `true` / `false` | Mengontrol apakah klien atau Windows DWM yang menangani transisi layar penuh Alt+Enter. Memperbaiki micro-stuttering. |
| `DFFlagDisableDPIScale` | bool | `true` / `false` | Mengabaikan penskalaan tampilan Windows (125%, 150%, dll.) untuk rendering piksel 1:1 yang tajam pada monitor dengan DPI tinggi. |
| `FIntGrassMovementReducedMotionFactor` | int | `0` - `100` | Mengontrol animasi lambaian rumput. `0` = benar-benar beku / dinonaktifkan. |

---

## Preset Konfigurasi

Anda dapat menerapkan preset ini menggunakan editor FastFlag bawaan Fishstrap, atau menempelkannya secara manual ke:

```
%UserProfile%\AppData\Local\Fishstrap\Modifications\ClientSettings\ClientAppSettings.json
```

### Preset 1: Kelas Bawah (Low-End)

Untuk GPU terintegrasi (Intel UHD, Vega 8) or GPU diskret dengan VRAM kurang dari 4GB.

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

### Preset 2: Seimbang (Balanced)

Untuk GPU kelas menengah (seperti GTX 1650, RX 580) dengan VRAM 4–6GB. Keseimbangan yang baik antara visual dan performa.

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

### Preset 3: Kualitas Grafis Maksimal

Untuk sistem kelas atas (RTX 3060+, RX 6700 XT+) dengan VRAM 8GB+. Memaksa detail maksimal dan anti-aliasing.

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
> Anda dapat mencampur dan mencocokkan flag di antara berbagai preset. Contohnya, gunakan jarak LOD Seimbang dengan kualitas tekstur Maksimal jika GPU Anda memiliki cukup VRAM tetapi kesulitan dengan geometri.

---

## Topik Mendalam

<details>
<summary><strong>Level of Detail (LOD) & Penskalaan Geometri</strong></summary>

Peta Roblox sering kali menggunakan union Constructive Solid Geometry (CSG) yang kompleks. Merender ini pada jarak jauh memberikan beban berat baik pada CPU maupun GPU.

Dengan menurunkan `DFIntCSGLevelOfDetailSwitchingDistance` (misalnya ke `1000`), Anda memaksa game untuk menukar model yang kompleks dengan versi poligonal rendah (low-polygon) yang lebih dekat dengan kamera. Ini secara signifikan meningkatkan framerate tanpa mengubah hitbox tabrakan fisik — objek tetap berperilaku sama, hanya terlihat lebih sederhana dari jauh.

Varian bertingkat (`L12`, `L23`, `L34`) memungkinkan Anda menyempurnakan ini per tingkat kualitas grafis, sehingga pengaturan kualitas yang lebih rendah melakukan culling secara lebih agresif.

</details>

<details>
<summary><strong>Manajemen VRAM & Kualitas Tekstur</strong></summary>

Ketika engine meminta tekstur kualitas maksimal, ia dapat memberikan tekanan berat pada VRAM GPU Anda. Di Windows, driver DirectX dapat memindahkan data berlebih ke RAM sistem, tetapi hal ini menyebabkan patah-patah (stuttering) yang parah dan potensi kesalahan "device lost".

**Solusinya:** Atur `DFFlagTextureQualityOverrideEnabled` ke `true` dan `DFIntTextureQualityOverride` ke `2` (sedang) atau `1` (rendah). Ini memaksa engine untuk meminta tekstur yang lebih kecil, menjaga penggunaan VRAM tetap terkendali.

</details>

<details>
<summary><strong>Layar Penuh & Penskalaan DPI di Windows</strong></summary>

**Layar Penuh Alt+Enter:** Flag `FFlagHandleAltEnterFullscreenManually` mengontrol apakah engine Roblox atau Windows Desktop Window Manager (DWM) yang menangani transisi layar penuh. Mengatur ini ke `true` memungkinkan engine mengelolanya secara langsung, yang dapat memperbaiki micro-stuttering dan latensi input yang disebabkan oleh konflik swap chain DirectX.

**Penskalaan DPI:** Jika Anda menggunakan penskalaan tampilan Windows (125%, 150%, dll.), UI Roblox mungkin tampak buram. Mengatur `DFFlagDisableDPIScale` ke `true` memaksa klien untuk merender pada grid piksel asli monitor, memberikan antarmuka yang tajam. Perhatikan bahwa elemen UI mungkin tampak lebih kecil pada monitor 4K.

</details>

<details>
<summary><strong>API Grafis: Vulkan & Mode Rendering</strong></summary>

Klien Roblox Windows berjalan pada **DirectX 11** secara default. Namun, Fishstrap menyediakan menu dropdown **"Rendering mode"** di bawah **FastFlags > Rendering and Graphics**, memungkinkan pengguna untuk memilih **Vulkan**, **DirectX 11**, atau **OpenGL**.

- **Pemilihan Mode Rendering:** Mengatur flag renderer (`FFlagDebugGraphicsPreferVulkan`, `FFlagDebugGraphicsPreferD3D11`, `FFlagDebugGraphicsPreferOpenGL`) memaksa backend engine Roblox. Vulkan dapat memberikan penggunaan memori yang lebih rendah serta mengurangi micro-stuttering pada GPU dan driver yang didukung.
- **Catatan Roblox Studio:** Vulkan mungkin mengalami masalah stabilitas di Roblox Studio.

Pemilihan GPU harus dikelola melalui **Pengaturan Windows > Sistem > Tampilan > Grafis**, bukan melalui FFlags seperti `FStringDebugGraphicsPreferredGPUName` (yang diblokir).

</details>

---

## Membuka Batas Framerate (FPS)

FastFlag `DFIntTaskSchedulerTargetFps` tidak lagi berfungsi — flag ini telah dihapus dari allowlist. Fishstrap menyediakan **editor Global Basic Settings (GBS)** bawaan untuk menangani hal ini dengan aman.

### Menggunakan Editor GBS Fishstrap:

1. Buka Fishstrap.
2. Navigasi ke bagian **Global Basic Settings**.
3. Atur target framerate yang Anda inginkan (misalnya `144`, `240`) atau `0` untuk membuka batas (uncap).
4. Jalankan Roblox melalui Fishstrap.

> [!NOTE]
> Editor GBS menulis langsung ke `GlobalBasicSettings_13.xml` di folder app data Roblox. Ini adalah satu-satunya metode yang aman dan didukung untuk mengubah batas framerate setelah allowlist diterapkan.

---

## Keamanan & Risiko Anti-Cheat

Roblox menggunakan sistem anti-cheat Hyperion (Byfron). Mengonfigurasi FFlags yang masuk allowlist melalui Fishstrap atau `ClientAppSettings.json` sepenuhnya aman. Memaksa allowlist tidaklah aman.

> [!CAUTION]
> Tindakan ini membawa risiko tinggi terkena blokir (ban) akun atau perangkat keras secara permanen. Jangan mencobanya.

- **Manipulasi file cache (`IxpSettings.json`):** Menyuntikkan flag tidak resmi ke dalam file cache dan mengunci file menjadi baca-saja (read-only) akan terdeteksi sebagai modifikasi ilegal oleh Hyperion.
- **Pengeditan memori:** Menggunakan alat (tools) untuk memaksa memuat flag yang tidak diizinkan (misalnya manipulasi cara kerja game via `DFIntTimestepArbiterThresholdCFLThou`, atau bypass tekstur untuk wallhack) akan memicu pemblokiran otomatis.
- **Program pemintas allowlist:** Program apa pun yang menulis langsung ke memori proses klien untuk menghindari filter FFlag diklasifikasikan sebagai exploit.
- **Injeksi Luau JIT (`FFlagLuauCodegen`):** Mengaktifkan compiler Luau JIT melalui pemintas memori akan memicu deteksi anti-tamper Hyperion.

---

## FFlags yang Usang

Flag berikut biasanya ditemukan dalam panduan yang lebih lama tetapi tidak lagi ada dalam allowlist. Menambahkannya ke `ClientAppSettings.json` tidak akan memberikan efek apa pun — flag tersebut diabaikan secara diam-diam.

| Flag | Alasan Ditinggalkan |
| :--- | :--- |
| `DFIntTaskSchedulerTargetFps` | Digantikan oleh editor GBS Fishstrap. |
| `FFlagTaskSchedulerLimitTargetFpsTo2402` | Dihapus dari allowlist. |
| `FFlagGameBasicSettingsFramerateCap5` | Dihapus dari allowlist. |
| `FFlagDebugDisableTelemetryEventIngest` | Penekanan telemetri diblokir. |
| `FFlagDebugDisableTelemetryEphemeralCounter` | Penekanan telemetri diblokir. |
| `FStringDebugGraphicsPreferredGPUName` | Pemilihan GPU harus dilakukan melalui Pengaturan Windows. |
| `FLogNetwork` | Pencatatan log jaringan diblokir. |
| `DFFlagEnableRequestAsyncCompression` | Pengabaian kompresi jaringan diblokir. |
| `FFlagMovePreRender` | Flag manipulasi thread diblokir. |
| `FFlagDisablePostFx` | Penghapusan post-processing diblokir (memberikan keuntungan kompetitif). |
| `FIntRenderShadowIntensity` | Pengabaian intensitas bayangan diblokir. |
| `FStringPartTexturePackTable2022` | Paket tekstur kustom diblokir. |
| `FFlagRenderCheckThreading` | Flag diagnosis thread diblokir. |

---

## Pernyataan Penyangkalan (Disclaimer) & Sumber

> [!NOTE]
> Allowlist FFlag dikelola oleh Roblox Corporation dan dapat berubah kapan saja seiring dengan pembaruan klien di masa mendatang. Panduan ini akurat per **Juli 2026**. Selalu verifikasi dengan sumber resmi sebelum menerapkan konfigurasi.

**Sumber Resmi:** [Allowlist for local client configuration via Fast Flags — Roblox DevForum](https://devforum.roblox.com/t/allowlist-for-local-client-configuration-via-fast-flags/3966569)
