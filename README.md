# Parhelio Wii U Builders

Standalone, cross-platform **Bring-Your-Own-Assets (BYOA)** desktop applications and headless CLI tools for building Parhelio Wii U ports locally from your own legally owned game copies. Built with **Rust**, **Tauri v2**, and **React 19 / TypeScript**.

- **Downloads (GitHub Releases):** [github.com/Nikita56792/parhelio-builders/releases](https://github.com/Nikita56792/parhelio-builders/releases)
- **Websites:** [parhelio.ru](https://parhelio.ru) · [global.parhelio.ru](https://global.parhelio.ru)
- **All-in-One App:** Looking for a single desktop app that combines all four builders? See **[Parhelio Launcher](https://github.com/Nikita56792/parhelio-launcher)**.

---

## Standalone Builders (`v1.5.3`)

Each game has its own dedicated lightweight desktop GUI (**macOS Apple Silicon `.dmg`**, **Windows x64 `.exe`**, **Linux x64 `.AppImage` & `.deb`**) and zero-dependency headless CLI binary:

| Builder | GUI Package Prefix | CLI Binary | Accepted Source Copy (BYOA) | Output Formats | Wii U Key Required? | Port Source Code & Gameplay |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **ACNH Wii U Builder** | `ACNH-WiiU-Builder` | `acnh-wiiu-builder` | Legal Nintendo Switch v1.0.0 dump (`NSP` / `XCI` / `NSZ` / `XCZ` / `NCA` / folder / `.zip` / `.7z`) | WUP Installer folder or unpacked folder | Optional (`otp.bin` for WUP; none for unpacked) | [acnh-wiiu-recomp](https://github.com/Nikita56792/acnh-wiiu-recomp) · [Gameplay](https://www.youtube.com/watch?v=qVywyFRl4sI) |
| **Minecraft Wii U Builder** | `Minecraft-WiiU-Builder` | `parhelio-minecraft-builder` | Legal Wii U Base + Update v688 dump (EUR / USA / JPN — `.wua`, `.wud`/`.wux`, WUP, or unpacked folder) | `.wuhb` (Aroma), WUP Installer folder, or unpacked folder | Only if decrypting encrypted dumps / packing WUP | [minecraft-wiiu-dualscreen](https://github.com/Nikita56792/minecraft-wiiu-dualscreen) |
| **Buckshot Roulette Wii U Builder** | `Buckshot-Roulette-WiiU-Builder` | `parhelio-buckshot-builder` | Legal PC copy (Steam / itch.io — `.pck`, macOS `.app`, game folder, `.zip`, `.7z`) | `.wuhb` (Aroma), WUP Installer folder, or unpacked folder | **No** | [buckshot-roulette-wiiu](https://github.com/Nikita56792/buckshot-roulette-wiiu) · [Gameplay](https://www.youtube.com/watch?v=1WbnEluv--U) |
| **Slime Rancher Wii U Builder** | `Slime-Rancher-WiiU-Builder` | `parhelio-slime-builder` | Legal PC copy (Steam / GOG Inno Setup `.exe` / Epic — game folder, macOS `.app`, `.zip`, `.7z`) | WUP Installer folder or unpacked folder | **No** | [slime-rancher-wiiu-port](https://github.com/Nikita56792/slime-rancher-wiiu-port) · [Gameplay](https://www.youtube.com/watch?v=jZNtVjceTlU) |

### 1. ACNH Wii U Builder (`ACNH-WiiU-Builder` / `acnh-wiiu-builder`)
- Builds **Animal Crossing: New Horizons** (`Wave W.10.5-safe-nolog`) locally from your own legal Nintendo Switch v1.0.0 dump (`NSP`, `XCI`, `NSZ`, `XCZ`, `NCA`, extracted folder, `.zip`, or `.7z`) into an installable **WUP** package or **unpacked** folder (`code/`, `content/`, `meta/`).
- Supports fast `update-runtime` refreshes (~10 seconds) once the game build cache is populated, plus automatic removable Wii U SD card detection and safe eject.
- **Port repository:** [https://github.com/Nikita56792/acnh-wiiu-recomp](https://github.com/Nikita56792/acnh-wiiu-recomp) · **Gameplay video:** [YouTube](https://www.youtube.com/watch?v=qVywyFRl4sI)

### 2. Minecraft Wii U Builder (`Minecraft-WiiU-Builder` / `parhelio-minecraft-builder`)
- Builds **Minecraft: Wii U Edition DualScreen** (TV 1080p AMD CAS + GamePad 480p independent dual-screen co-op, scaled touch UI, Core 2 AX audio) from your own legal Wii U **Base + Update v688** dump (EUR `AUMP`, USA `AUME`, or JPN `AUMJ`).
- Produces a **100% reproducible** `.wuhb` (Aroma), WUP Installer folder, or unpacked folder by applying a clean patch pack and splicing retail GX2/FFL shaders directly from your own dump locally.
- **Port repository:** [https://github.com/Nikita56792/minecraft-wiiu-dualscreen](https://github.com/Nikita56792/minecraft-wiiu-dualscreen)

### 3. Buckshot Roulette Wii U Builder (`Buckshot-Roulette-WiiU-Builder` / `parhelio-buckshot-builder`)
- Builds **Buckshot Roulette Wii U** (native C++20/GX2 runtime, TV + GamePad local 1v1 multiplayer, AMD CAS post-processing, AX IMA-ADPCM audio) from your own legal PC copy (Steam or itch.io — `.pck`, `.app`, folder, `.zip`, or `.7z`).
- Outputs `.wuhb`, WUP Installer folder, or unpacked folder with **no Wii U Common Key or `otp.bin` required**.
- **Port repository:** [https://github.com/Nikita56792/buckshot-roulette-wiiu](https://github.com/Nikita56792/buckshot-roulette-wiiu) · **Gameplay video:** [YouTube](https://www.youtube.com/watch?v=1WbnEluv--U)

### 4. Slime Rancher Wii U Builder (`Slime-Rancher-WiiU-Builder` / `parhelio-slime-builder`)
- Builds **Slime Rancher Wii U** (`v46`, HD + live interactive GamePad map) from your own legal PC copy (Steam, GOG Inno Setup `.exe` installer, Epic, macOS `.app`, folder, `.zip`, or `.7z`).
- Outputs an installable WUP Installer folder or unpacked folder (Cemu / Loadiine) with **no Wii U Common Key or `otp.bin` required**.
- **Port repository:** [https://github.com/Nikita56792/slime-rancher-wiiu-port](https://github.com/Nikita56792/slime-rancher-wiiu-port) · **Gameplay video:** [YouTube](https://www.youtube.com/watch?v=jZNtVjceTlU)

---

## What's New in `v1.5.3`

- **Slime Rancher Wii U `v46` Boot Reliability Update (`962,473,700 B`, SHA-256 `689e5550dec6df1a79d957f883085ed529e6e8f1d5b9f1d6e325ec7da1044c94`):**
  - Fixed an intermittent infinite boot hang (~2 min+ freeze) after the Monomi Park logo on real Wii U hardware caused by `splashFadeInWaitTime = 0.0f` triggering `0.0f / 0.0f = NaN` in `CompanyLogoScene::Update()` State 5 when `Time.deltaTime == 0.0f` (`vSyncCount = 0`). Now uses `0.01f`.
  - Fixed the missing "Slime Rancher" title logo on the loading screen by presenting 3 VSync-paced frames (`WaitStandaloneStartSplashFrame`) in `StandaloneStart` before synchronous `MainMenu` loading starts.
- **Preserves all `v1.5.2` fixes & hardening:** ACNH Error `157-9999` / `meta/bootMovie.h264` validator + 8 GB SD card support (`4 GiB` / `128 MiB` overwrite floor), Minecraft DualScreen canonical WUP FST ordering + mandatory `meta/*` check + uncached read-back verification, Buckshot Roulette & Slime Rancher `F_NOCACHE` Pass-2 SD read-back SHA-256 verification, automatic macOS `._*` / `.DS_Store` scrubbing, and Wii U Common Key (`otp.bin` / `keys.txt`) auto-discovery.

---

## Prebuilt Releases

Prebuilt desktop installers (`.dmg`, `.exe`, `.AppImage`, `.deb`), standalone CLI binaries, and `SHA256SUMS.txt` are published on:

- **GitHub Releases (`v1.5.3`):** [https://github.com/Nikita56792/parhelio-builders/releases/tag/v1.5.3](https://github.com/Nikita56792/parhelio-builders/releases/tag/v1.5.3)
- **Official mirrors & guides:** [https://parhelio.ru](https://parhelio.ru) · [https://global.parhelio.ru](https://global.parhelio.ru)

### Verified `v1.5.3` Standalone GUI Installers (`SHA-256`)

| Builder | Platform | File | Size | SHA-256 |
| :--- | :--- | :--- | :--- | :--- |
| **ACNH Wii U Builder** | macOS (`arm64`) | `ACNH-WiiU-Builder-1.5.3-macos-arm64.dmg` | `6.21 MiB` (`6,506,645 B`) | `ecfca0c0e872bc4734d36a0ed70dcd6ecd2d5a9354ee9628aee35cb1c68dda1d` |
| **ACNH Wii U Builder** | Windows (`x64`) | `ACNH-WiiU-Builder-1.5.3-windows-x64.exe` | `5.03 MiB` (`5,276,320 B`) | `40383493adfc65fe942fadcccc68d7135fc0cf88027ac1c890312838048953f7` |
| **ACNH Wii U Builder** | Linux (`.AppImage`) | `ACNH-WiiU-Builder-1.5.3-linux-x64.AppImage` | `81.44 MiB` (`85,395,960 B`) | `87304501856cd4bb83555228c3ec64466b69fa912ab3d8f507b1e135c4dfb84e` |
| **ACNH Wii U Builder** | Linux (`.deb`) | `ACNH-WiiU-Builder-1.5.3-linux-x64.deb` | `6.98 MiB` (`7,319,456 B`) | `7ebe6f18c671a86c705169e5a6526efd25aac7b666fdbf0ec131aac1970577d5` |
| **Minecraft Wii U Builder** | macOS (`arm64`) | `Minecraft-WiiU-Builder-1.5.3-macos-arm64.dmg` | `6.21 MiB` (`6,509,016 B`) | `4b401224bd73a8ba3e0d547fd7d0ab4033cc94444a63f23e9dc3624d8392a138` |
| **Minecraft Wii U Builder** | Windows (`x64`) | `Minecraft-WiiU-Builder-1.5.3-windows-x64.exe` | `5.03 MiB` (`5,277,552 B`) | `588c2a6ea6352d8cbcd776b409c61271aaf178f5ed57a7fb587be171cf457871` |
| **Minecraft Wii U Builder** | Linux (`.AppImage`) | `Minecraft-WiiU-Builder-1.5.3-linux-x64.AppImage` | `81.44 MiB` (`85,400,056 B`) | `98efbc25273189f5a08803ab0c7622e772abf49c2f42fe79ce68260e6542931b` |
| **Minecraft Wii U Builder** | Linux (`.deb`) | `Minecraft-WiiU-Builder-1.5.3-linux-x64.deb` | `6.98 MiB` (`7,322,170 B`) | `9b2ec8bd4c8554f7c95c4a353fa2e021eaa8c056199daa1cc5067639d6e62082` |
| **Buckshot Roulette Wii U Builder** | macOS (`arm64`) | `Buckshot-Roulette-WiiU-Builder-1.5.3-macos-arm64.dmg` | `6.21 MiB` (`6,508,869 B`) | `13fad2d7dfece31d15ce33d072d560b53c3ebeff42e5be2972b0c28e34e6aa7d` |
| **Buckshot Roulette Wii U Builder** | Windows (`x64`) | `Buckshot-Roulette-WiiU-Builder-1.5.3-windows-x64.exe` | `5.03 MiB` (`5,276,932 B`) | `e675882fd1938a6fdb56be7ad6e80ad0142bab0f9f46684006109c7664b17c3b` |
| **Buckshot Roulette Wii U Builder** | Linux (`.AppImage`) | `Buckshot-Roulette-WiiU-Builder-1.5.3-linux-x64.AppImage` | `81.44 MiB` (`85,400,056 B`) | `105bc280b5683219beb33c45181454143e5e5064a40ea225032e0a24b15bc85f` |
| **Buckshot Roulette Wii U Builder** | Linux (`.deb`) | `Buckshot-Roulette-WiiU-Builder-1.5.3-linux-x64.deb` | `6.98 MiB` (`7,322,000 B`) | `311a5860bfe86c815b08ff5e3b377d257dd705bb80ad56a4695b5b12e02107e2` |
| **Slime Rancher Wii U Builder** | macOS (`arm64`) | `Slime-Rancher-WiiU-Builder-1.5.3-macos-arm64.dmg` | `6.21 MiB` (`6,509,026 B`) | `d12f170dffffda28890c2e210d36deec8ff861f1f3b48bd7195df97b02ad6714` |
| **Slime Rancher Wii U Builder** | Windows (`x64`) | `Slime-Rancher-WiiU-Builder-1.5.3-windows-x64.exe` | `5.03 MiB` (`5,276,466 B`) | `d81f61b54444b75fc0dec8b69caea199b732b3f79f0cf74c357d1cfcc531ad2c` |
| **Slime Rancher Wii U Builder** | Linux (`.AppImage`) | `Slime-Rancher-WiiU-Builder-1.5.3-linux-x64.AppImage` | `81.44 MiB` (`85,400,056 B`) | `67c5a3b744429ffb0338fc8c1469c4af491efc629c123a77f9499337e3ef0bab` |
| **Slime Rancher Wii U Builder** | Linux (`.deb`) | `Slime-Rancher-WiiU-Builder-1.5.3-linux-x64.deb` | `6.98 MiB` (`7,322,204 B`) | `47a49da26366a8c679099c9f4d6bc6bb686538d651bae6d2fe29b6ef459e20d1` |

> **Want all four builders in one app?** Download **[Parhelio Launcher](https://github.com/Nikita56792/parhelio-launcher)** instead.

---

## Building from Source

### Prerequisites

- **Node.js 22+** and **npm**
- **Rust stable toolchain** (`rustup`, Rust 1.88+)
- **Linux (Debian/Ubuntu)** Tauri v2 system libraries:
  ```bash
  sudo apt-get update
  sudo apt-get install -y \
    libwebkit2gtk-4.1-dev \
    libgtk-3-dev \
    libayatana-appindicator3-dev \
    librsvg2-dev \
    libxdo-dev \
    libssl-dev \
    pkg-config \
    patchelf \
    squashfs-tools
  ```
- Set `VCPKGRS_DISABLE=1` when building Rust crates (especially on Windows/Linux) so bundled static `zlib`/`bzip2` builds cleanly without probing host vcpkg.

### Install Frontend Dependencies

```bash
npm ci
```

### Build Individual Frontend Bundles

```bash
npm run build:acnh
npm run build:minecraft
npm run build:buckshot
npm run build:slime
```

### Build Desktop GUI Installers (Tauri v2)

```bash
# 1. ACNH Wii U Builder
VCPKGRS_DISABLE=1 npx tauri build --config src-tauri/tauri.acnh.conf.json

# 2. Minecraft Wii U Builder
VCPKGRS_DISABLE=1 npx tauri build --config src-tauri/tauri.minecraft.conf.json

# 3. Buckshot Roulette Wii U Builder
VCPKGRS_DISABLE=1 npx tauri build --config src-tauri/tauri.buckshot.conf.json

# 4. Slime Rancher Wii U Builder
VCPKGRS_DISABLE=1 npx tauri build --config src-tauri/tauri.slime.conf.json
```

*(Equivalent npm shortcuts: `npm run tauri:acnh`, `npm run tauri:minecraft`, `npm run tauri:buckshot`, `npm run tauri:slime`.)*

### Build All 4 Headless CLI Binaries

The standalone CLI binaries are gated behind the `cli-bins` Cargo feature with `--no-default-features` so they compile with zero GUI/WebView dependencies:

```bash
VCPKGRS_DISABLE=1 cargo build --manifest-path src-tauri/Cargo.toml \
  --release --no-default-features --features cli-bins --bins
```

This outputs the following binaries into `src-tauri/target/release/`:

- `acnh-wiiu-builder` — Animal Crossing: New Horizons standalone CLI
- `parhelio-minecraft-builder` — Minecraft: Wii U Edition DualScreen standalone CLI
- `parhelio-buckshot-builder` — Buckshot Roulette standalone CLI
- `parhelio-slime-builder` — Slime Rancher standalone CLI
- `parhelio-byoa-cli` — Multi-game BYOA CLI (`--game minecraft-wiiu | buckshot-roulette | slime-rancher`)

### CLI Quick Examples

```bash
# ACNH: inspect a Switch v1.0.0 dump and build an unpacked folder or WUP package
acnh-wiiu-builder inspect /path/to/acnh_v100.nsp --json
acnh-wiiu-builder build --source /path/to/acnh_v100.nsp --target ./out-acnh --mode decrypt

# Minecraft DualScreen: build a reproducible .wuhb (or --format wup / decrypted)
parhelio-minecraft-builder --input /path/to/Minecraft.wua --format wuhb --output ./out-minecraft

# Buckshot Roulette: build .wuhb from your legal PC copy (no Wii U key required)
parhelio-buckshot-builder --input "/path/to/Buckshot Roulette" --format wuhb --output ./out-buckshot

# Slime Rancher: build WUP or decrypted folder from your legal PC copy (no Wii U key required)
parhelio-slime-builder --input "/path/to/Slime Rancher" --format wup --output ./out-slime
```

### Run Tests & Checks

```bash
# TypeScript + Vite build check for all frontends
npm run build && npm run build:acnh && npm run build:minecraft && npm run build:buckshot && npm run build:slime

# Rust compile & unit tests (GUI core + headless CLI binaries)
VCPKGRS_DISABLE=1 cargo check --manifest-path src-tauri/Cargo.toml
VCPKGRS_DISABLE=1 cargo test --manifest-path src-tauri/Cargo.toml --lib
VCPKGRS_DISABLE=1 cargo test --manifest-path src-tauri/Cargo.toml --no-default-features --features cli-bins --bins
```

---

## Repository Layout

- `src/` — Shared React 19 / TypeScript UI, standalone entrypoints (`StandaloneAcnhApp.tsx`, `StandaloneGameApp.tsx`), BYOA wizard, and 6-language localization (`ru`, `en`, `de`, `fr`, `es`, `ja`).
- `src-tauri/` — Rust core (`acnh_builder/`, `byoa/`, `decrypt.rs`, `drives.rs`, `catalog.rs`, `mirrors.rs`), Tauri configs (`tauri.{acnh,minecraft,buckshot,slime}.conf.json`), and standalone CLI binaries (`src-tauri/src/bin/`).
- `shared/` — Shared catalog schema validator and UI helpers.
- `public/` — Embedded fallback `launcher-catalog.json`, icons, and cover artwork.
- `byoa-packs/` — Clean-room BYOA metadata manifests, checksums, declarative Wii U overrides, GLSL shader sources, and patch-pack build/audit scripts (no copyrighted assets or binary blobs).

---

## Legal Notice & BYOA Disclaimer

- **Bring Your Own Assets (BYOA) Only:** This repository and its releases do **not** contain, bundle, or distribute any copyrighted game assets, ROMs, ISOs, NSP/XCI dumps, Wii U Common Keys, cryptographic keys, or prebuilt WUP/WUHB game packages.
- You must supply your own legally obtained copy of each game to build a Wii U package locally on your machine.
- This project is an independent open-source homebrew utility and is not affiliated with, endorsed by, or sponsored by Nintendo Co., Ltd., Mojang AB, 4J Studios, Mike Klubnika, CRITICAL REFLEX, or Monomi Park. All trademarks belong to their respective owners.

## License

Licensed under the [MIT License](LICENSE).
