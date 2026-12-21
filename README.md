# Parhelio Wii U Builders

Standalone, cross-platform **Bring-Your-Own-Assets (BYOA)** desktop applications and headless CLI tools for building Parhelio Wii U ports locally from your own legally owned game copies. Built with **Rust**, **Tauri v2**, and **React 19 / TypeScript**.

- **Downloads (GitHub Releases):** [github.com/Nikita56792/parhelio-builders/releases](https://github.com/Nikita56792/parhelio-builders/releases)
- **Websites:** [parhelio.ru](https://parhelio.ru) · [global.parhelio.ru](https://global.parhelio.ru)
- **All-in-One App:** Looking for a single desktop app that combines all four builders? See **[Parhelio Launcher](https://github.com/Nikita56792/parhelio-launcher)**.

---

## Standalone Builders (`v1.5.2`)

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

- **GitHub Releases (`v1.5.2`):** [https://github.com/Nikita56792/parhelio-builders/releases/tag/v1.5.2](https://github.com/Nikita56792/parhelio-builders/releases/tag/v1.5.2)
- **Official mirrors & guides:** [https://parhelio.ru](https://parhelio.ru) · [https://global.parhelio.ru](https://global.parhelio.ru)

### Verified `v1.5.2` Standalone GUI Installers (`SHA-256`)

| Builder | Platform | File | Size | SHA-256 |
| :--- | :--- | :--- | :--- | :--- |
| **ACNH Wii U Builder** | macOS (`arm64`) | `ACNH-WiiU-Builder-1.5.2-macos-arm64.dmg` | `6.21 MiB` (`6,506,773 B`) | `1702bc9e1a91a7d7df3b620d911a3e8554ed07ffec1d0f6ad3ce38b89d048e00` |
| **ACNH Wii U Builder** | Windows (`x64`) | `ACNH-WiiU-Builder-1.5.2-windows-x64.exe` | `5.03 MiB` (`5,277,357 B`) | `9d9d68f678570ff49cdc612357e74e2b12f091300359b2b9b5279ec2dbb6078c` |
| **ACNH Wii U Builder** | Linux (`.AppImage`) | `ACNH-WiiU-Builder-1.5.2-linux-x64.AppImage` | `81.44 MiB` (`85,400,056 B`) | `8fa08c444ab910ad3f1ed5e4883ab516a97fd1bbb5285a2b7bfb864904d636b5` |
| **ACNH Wii U Builder** | Linux (`.deb`) | `ACNH-WiiU-Builder-1.5.2-linux-x64.deb` | `6.98 MiB` (`7,317,138 B`) | `f226071a756691ea4c0cc84d24fcd8b79ee9fb1d3d253c1301541a70a466e259` |
| **Minecraft Wii U Builder** | macOS (`arm64`) | `Minecraft-WiiU-Builder-1.5.2-macos-arm64.dmg` | `6.24 MiB` (`6,540,592 B`) | `71cb4896aa745aa4d597ff12441fd4a6bf3b2886f1b1f60a6ef8ffe085394757` |
| **Minecraft Wii U Builder** | Windows (`x64`) | `Minecraft-WiiU-Builder-1.5.2-windows-x64.exe` | `5.03 MiB` (`5,279,303 B`) | `fd87dfb55ede8e6c0af758fa2d58b5c9af5261d232bbe027085d2d29d5f44bd8` |
| **Minecraft Wii U Builder** | Linux (`.AppImage`) | `Minecraft-WiiU-Builder-1.5.2-linux-x64.AppImage` | `81.44 MiB` (`85,400,056 B`) | `19042204cf60cdf7a87e7f155dc1f16931f6e73cd7fd29a38136737c65fb8f0e` |
| **Minecraft Wii U Builder** | Linux (`.deb`) | `Minecraft-WiiU-Builder-1.5.2-linux-x64.deb` | `6.98 MiB` (`7,319,764 B`) | `506fb8da9df9d069d007a898339f90fc4de624c71a938831bbdfd5761efc3f3b` |
| **Buckshot Roulette Wii U Builder** | macOS (`arm64`) | `Buckshot-Roulette-WiiU-Builder-1.5.2-macos-arm64.dmg` | `6.24 MiB` (`6,540,625 B`) | `9f29a6e840e843fa4e054483b7f0aa938679833e53a157fc7e8a3ea712131b01` |
| **Buckshot Roulette Wii U Builder** | Windows (`x64`) | `Buckshot-Roulette-WiiU-Builder-1.5.2-windows-x64.exe` | `5.04 MiB` (`5,280,984 B`) | `4a84898407c4cbb94fa4ae9db830c053228ee3496a3d2d156849498fcc195b72` |
| **Buckshot Roulette Wii U Builder** | Linux (`.AppImage`) | `Buckshot-Roulette-WiiU-Builder-1.5.2-linux-x64.AppImage` | `81.44 MiB` (`85,400,056 B`) | `a1c69a9341749ebd92a3c7f2c5e732cad326fdb593a4dd139c31b4555052644b` |
| **Buckshot Roulette Wii U Builder** | Linux (`.deb`) | `Buckshot-Roulette-WiiU-Builder-1.5.2-linux-x64.deb` | `6.98 MiB` (`7,319,734 B`) | `a9ea11ef98fab7c588c5049e566e38adb3fe0f8e3e563f77cbd47f0970453e07` |
| **Slime Rancher Wii U Builder** | macOS (`arm64`) | `Slime-Rancher-WiiU-Builder-1.5.2-macos-arm64.dmg` | `6.24 MiB` (`6,540,708 B`) | `b8ab2e57f6d6997542b5254c4f6b54221bd9aea1f97e79659feecb4c3af1a666` |
| **Slime Rancher Wii U Builder** | Windows (`x64`) | `Slime-Rancher-WiiU-Builder-1.5.2-windows-x64.exe` | `5.03 MiB` (`5,278,937 B`) | `b5c49cd5f073bc922cbffdb5762284c69598e776c503b68033b652ae4fd9d98c` |
| **Slime Rancher Wii U Builder** | Linux (`.AppImage`) | `Slime-Rancher-WiiU-Builder-1.5.2-linux-x64.AppImage` | `81.44 MiB` (`85,400,056 B`) | `f6b70a2c9f274a63514afa10e151eadce44fe8e8372df41431cd876ae10dd1d0` |
| **Slime Rancher Wii U Builder** | Linux (`.deb`) | `Slime-Rancher-WiiU-Builder-1.5.2-linux-x64.deb` | `6.98 MiB` (`7,319,786 B`) | `a356266725896fe04d4f838b4472a150fedd0a6a2de327d756be69ce715d7a5b` |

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
