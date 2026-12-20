# Parhelio Wii U Builders

Standalone, cross-platform **Bring-Your-Own-Assets (BYOA)** desktop applications and headless CLI tools for building Parhelio Wii U ports locally from your own legally owned game copies. Built with **Rust**, **Tauri v2**, and **React 19 / TypeScript**.

- **Downloads (GitHub Releases):** [github.com/Nikita56792/parhelio-builders/releases](https://github.com/Nikita56792/parhelio-builders/releases)
- **Websites:** [parhelio.ru](https://parhelio.ru) · [global.parhelio.ru](https://global.parhelio.ru)
- **All-in-One App:** Looking for a single desktop app that combines all four builders? See **[Parhelio Launcher](https://github.com/Nikita56792/parhelio-launcher)**.

---

## Standalone Builders (`v1.5.1`)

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
- Builds **Slime Rancher Wii U** (HD + live interactive GamePad map) from your own legal PC copy (Steam, GOG Inno Setup `.exe` installer, Epic, macOS `.app`, folder, `.zip`, or `.7z`).
- Outputs an installable WUP Installer folder or unpacked folder (Cemu / Loadiine) with **no Wii U Common Key or `otp.bin` required**.
- **Port repository:** [https://github.com/Nikita56792/slime-rancher-wiiu-port](https://github.com/Nikita56792/slime-rancher-wiiu-port) · **Gameplay video:** [YouTube](https://www.youtube.com/watch?v=jZNtVjceTlU)

---

## Prebuilt Releases

Prebuilt desktop installers (`.dmg`, `.exe`, `.AppImage`, `.deb`), standalone CLI binaries, and `SHA256SUMS.txt` are published on:

- **GitHub Releases (`v1.5.1`):** [https://github.com/Nikita56792/parhelio-builders/releases/tag/v1.5.1](https://github.com/Nikita56792/parhelio-builders/releases/tag/v1.5.1)
- **Official mirrors & guides:** [https://parhelio.ru](https://parhelio.ru) · [https://global.parhelio.ru](https://global.parhelio.ru)

### Verified `v1.5.1` Standalone GUI Installers (`SHA-256`)

| Builder | Platform | File | Size | SHA-256 |
| :--- | :--- | :--- | :--- | :--- |
| **ACNH Wii U Builder** | macOS (`arm64`) | `ACNH-WiiU-Builder-1.5.1-macos-arm64.dmg` | `6.18 MiB` (`6,478,324 B`) | `9292a8469fc57a5bfdd0e9912b6969ce8b556d50a9c7ed25bb5271d03d4174e2` |
| **ACNH Wii U Builder** | Windows (`x64`) | `ACNH-WiiU-Builder-1.5.1-windows-x64.exe` | `4.99 MiB` (`5,230,325 B`) | `579a113fff57d3bc0f3a648864dcce1da019c93180c4de6acf81745d862a47ae` |
| **ACNH Wii U Builder** | Linux (`.AppImage`) | `ACNH-WiiU-Builder-1.5.1-linux-x64.AppImage` | `81.39 MiB` (`85,338,616 B`) | `f75f9c00d30093a24928965b232c307112d441dbe9d11066c4c5deb1f8949a51` |
| **ACNH Wii U Builder** | Linux (`.deb`) | `ACNH-WiiU-Builder-1.5.1-linux-x64.deb` | `6.92 MiB` (`7,260,990 B`) | `982ffea7e2c74726cd2af4425aae70d788d4e02d3671e962a41635a2cb5fe2ae` |
| **Minecraft Wii U Builder** | macOS (`arm64`) | `Minecraft-WiiU-Builder-1.5.1-macos-arm64.dmg` | `6.18 MiB` (`6,478,907 B`) | `e65285272b34a2b90971a657cdb44d44292eb0a81d3b00771defe3e5fab1f1e3` |
| **Minecraft Wii U Builder** | Windows (`x64`) | `Minecraft-WiiU-Builder-1.5.1-windows-x64.exe` | `4.99 MiB` (`5,227,223 B`) | `9263f72b1e529bfd18b43d57d4a2e7d1b03afc3b810e42450019f3e8611ec47b` |
| **Minecraft Wii U Builder** | Linux (`.AppImage`) | `Minecraft-WiiU-Builder-1.5.1-linux-x64.AppImage` | `81.39 MiB` (`85,338,616 B`) | `a89eec875ae7672cba823698c20bac9116e0e52399f74b2e6a777e018981d65d` |
| **Minecraft Wii U Builder** | Linux (`.deb`) | `Minecraft-WiiU-Builder-1.5.1-linux-x64.deb` | `6.93 MiB` (`7,261,806 B`) | `23793a657a0f1953544d2b5a024cf48a6de3794388f2f203c47b4eeb579a28d0` |
| **Buckshot Roulette Wii U Builder** | macOS (`arm64`) | `Buckshot-Roulette-WiiU-Builder-1.5.1-macos-arm64.dmg` | `6.18 MiB` (`6,478,871 B`) | `f1232082bba392ea0ce5da95eb030183b86439392819c124b6e154a1a1470839` |
| **Buckshot Roulette Wii U Builder** | Windows (`x64`) | `Buckshot-Roulette-WiiU-Builder-1.5.1-windows-x64.exe` | `4.99 MiB` (`5,229,940 B`) | `37c4ce51b9a43f604f10e469f04da91721046f9d78f28fe07eddbd519b24677d` |
| **Buckshot Roulette Wii U Builder** | Linux (`.AppImage`) | `Buckshot-Roulette-WiiU-Builder-1.5.1-linux-x64.AppImage` | `81.39 MiB` (`85,338,616 B`) | `f17790efdde2d10ce81ad43adf6fa9d5bad9b3d8701396b95f3939f44a7eb6fa` |
| **Buckshot Roulette Wii U Builder** | Linux (`.deb`) | `Buckshot-Roulette-WiiU-Builder-1.5.1-linux-x64.deb` | `6.93 MiB` (`7,261,696 B`) | `b10ebb4d8eda78d6e0f4598f5bf5f06c67d601aa772cd37738f420b6629472ae` |
| **Slime Rancher Wii U Builder** | macOS (`arm64`) | `Slime-Rancher-WiiU-Builder-1.5.1-macos-arm64.dmg` | `6.18 MiB` (`6,478,922 B`) | `d23cfefccb83491ac6216da2d255dfa031afa7b90a6ed7a25ea08d53cf4dc24d` |
| **Slime Rancher Wii U Builder** | Windows (`x64`) | `Slime-Rancher-WiiU-Builder-1.5.1-windows-x64.exe` | `4.99 MiB` (`5,230,711 B`) | `1de3e6fede900ca76af3c18fdded81e436469e686aa8ae0bf3e466d715b2d122` |
| **Slime Rancher Wii U Builder** | Linux (`.AppImage`) | `Slime-Rancher-WiiU-Builder-1.5.1-linux-x64.AppImage` | `81.39 MiB` (`85,338,616 B`) | `659734c08981920340c879b3fa7cbfd58466ffaf09f7b251525281383e862cdf` |
| **Slime Rancher Wii U Builder** | Linux (`.deb`) | `Slime-Rancher-WiiU-Builder-1.5.1-linux-x64.deb` | `6.93 MiB` (`7,261,700 B`) | `0b59c3cf300b60fa46cdf44836dd13d8529389b3a49a9d3b850947ad6feef5fd` |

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
