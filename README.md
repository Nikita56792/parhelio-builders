# Parhelio Wii U Builders

Standalone, cross-platform **Bring-Your-Own-Assets (BYOA)** desktop applications and headless CLI tools for building Parhelio Wii U ports locally from your own legally owned game copies. Built with **Rust**, **Tauri v2**, and **React 19 / TypeScript**.

- **Downloads (GitHub Releases):** [github.com/Nikita56792/parhelio-builders/releases](https://github.com/Nikita56792/parhelio-builders/releases)
- **Websites:** [parhelio.ru](https://parhelio.ru) · [global.parhelio.ru](https://global.parhelio.ru)
- **All-in-One App:** Looking for a single desktop app that combines all four builders? See **[Parhelio Launcher](https://github.com/Nikita56792/parhelio-launcher)**.

---

## Standalone Builders (`v1.5.0`)

Each game has its own dedicated lightweight desktop GUI (**macOS Apple Silicon `.dmg`**, **Windows x64 `.exe`**, **Linux x64 `.AppImage` & `.deb`**) and zero-dependency headless CLI binary:

| Builder | GUI Package Prefix | CLI Binary | Accepted Source Copy (BYOA) | Output Formats | Wii U Key Required? | Port Source Code |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **ACNH Wii U Builder** | `ACNH-WiiU-Builder` | `acnh-wiiu-builder` | Legal Nintendo Switch v1.0.0 dump (`NSP` / `XCI` / `NSZ` / `XCZ` / `NCA` / folder / `.zip` / `.7z`) | WUP Installer folder or unpacked folder | Optional (`otp.bin` for WUP; none for unpacked) | [acnh-wiiu-recomp](https://github.com/Nikita56792/acnh-wiiu-recomp) |
| **Minecraft Wii U Builder** | `Minecraft-WiiU-Builder` | `parhelio-minecraft-builder` | Legal Wii U Base + Update v688 dump (EUR / USA / JPN — `.wua`, `.wud`/`.wux`, WUP, or unpacked folder) | `.wuhb` (Aroma), WUP Installer folder, or unpacked folder | Only if decrypting encrypted dumps / packing WUP | [minecraft-wiiu-dualscreen](https://github.com/Nikita56792/minecraft-wiiu-dualscreen) |
| **Buckshot Roulette Wii U Builder** | `Buckshot-Roulette-WiiU-Builder` | `parhelio-buckshot-builder` | Legal PC copy (Steam / itch.io — `.pck`, macOS `.app`, game folder, `.zip`, `.7z`) | `.wuhb` (Aroma), WUP Installer folder, or unpacked folder | **No** | [buckshot-roulette-wiiu](https://github.com/Nikita56792/buckshot-roulette-wiiu) |
| **Slime Rancher Wii U Builder** | `Slime-Rancher-WiiU-Builder` | `parhelio-slime-builder` | Legal PC copy (Steam / GOG Inno Setup `.exe` / Epic — game folder, macOS `.app`, `.zip`, `.7z`) | WUP Installer folder or unpacked folder | **No** | [slime-rancher-wiiu-port](https://github.com/Nikita56792/slime-rancher-wiiu-port) |

### 1. ACNH Wii U Builder (`ACNH-WiiU-Builder` / `acnh-wiiu-builder`)
- Builds **Animal Crossing: New Horizons** (`Wave W.10.4-safe-nolog`) locally from your own legal Nintendo Switch v1.0.0 dump (`NSP`, `XCI`, `NSZ`, `XCZ`, `NCA`, extracted folder, `.zip`, or `.7z`) into an installable **WUP** package or **unpacked** folder (`code/`, `content/`, `meta/`).
- Supports fast `update-runtime` refreshes (~10 seconds) once the game build cache is populated, plus automatic removable Wii U SD card detection and safe eject.
- **Port repository:** [https://github.com/Nikita56792/acnh-wiiu-recomp](https://github.com/Nikita56792/acnh-wiiu-recomp)

### 2. Minecraft Wii U Builder (`Minecraft-WiiU-Builder` / `parhelio-minecraft-builder`)
- Builds **Minecraft: Wii U Edition DualScreen** (TV 1080p AMD CAS + GamePad 480p independent dual-screen co-op, scaled touch UI, Core 2 AX audio) from your own legal Wii U **Base + Update v688** dump (EUR `AUMP`, USA `AUME`, or JPN `AUMJ`).
- Produces a **100% reproducible** `.wuhb` (Aroma), WUP Installer folder, or unpacked folder by applying a clean patch pack and splicing retail GX2/FFL shaders directly from your own dump locally.
- **Port repository:** [https://github.com/Nikita56792/minecraft-wiiu-dualscreen](https://github.com/Nikita56792/minecraft-wiiu-dualscreen)

### 3. Buckshot Roulette Wii U Builder (`Buckshot-Roulette-WiiU-Builder` / `parhelio-buckshot-builder`)
- Builds **Buckshot Roulette Wii U** (native C++20/GX2 runtime, TV + GamePad local 1v1 multiplayer, AMD CAS post-processing, AX IMA-ADPCM audio) from your own legal PC copy (Steam or itch.io — `.pck`, `.app`, folder, `.zip`, or `.7z`).
- Outputs `.wuhb`, WUP Installer folder, or unpacked folder with **no Wii U Common Key or `otp.bin` required**.
- **Port repository:** [https://github.com/Nikita56792/buckshot-roulette-wiiu](https://github.com/Nikita56792/buckshot-roulette-wiiu)

### 4. Slime Rancher Wii U Builder (`Slime-Rancher-WiiU-Builder` / `parhelio-slime-builder`)
- Builds **Slime Rancher Wii U** (HD + live interactive GamePad map) from your own legal PC copy (Steam, GOG Inno Setup `.exe` installer, Epic, macOS `.app`, folder, `.zip`, or `.7z`).
- Outputs an installable WUP Installer folder or unpacked folder (Cemu / Loadiine) with **no Wii U Common Key or `otp.bin` required**.
- **Port repository:** [https://github.com/Nikita56792/slime-rancher-wiiu-port](https://github.com/Nikita56792/slime-rancher-wiiu-port)

---

## Prebuilt Releases

Prebuilt desktop installers (`.dmg`, `.exe`, `.AppImage`, `.deb`), standalone CLI binaries, and `SHA256SUMS.txt` are published on:

- **GitHub Releases (`v1.5.0`):** [https://github.com/Nikita56792/parhelio-builders/releases/tag/v1.5.0](https://github.com/Nikita56792/parhelio-builders/releases/tag/v1.5.0)
- **Official mirrors & guides:** [https://parhelio.ru](https://parhelio.ru) · [https://global.parhelio.ru](https://global.parhelio.ru)

### Verified `v1.5.0` Standalone GUI Installers (`SHA-256`)

| Builder | Platform | File | Size | SHA-256 |
| :--- | :--- | :--- | :--- | :--- |
| **ACNH Wii U Builder** | macOS (`arm64`) | `ACNH-WiiU-Builder-1.5.0-macos-arm64.dmg` | `6.12 MiB` (`6,414,807 B`) | `406789cf69e5025e6e0c717e7ba657416ef37c14e7603caf9dc8a77242bdbe5a` |
| **ACNH Wii U Builder** | Windows (`x64`) | `ACNH-WiiU-Builder-1.5.0-windows-x64.exe` | `4.96 MiB` (`5,196,117 B`) | `3f76038a54c4e280d710d9624f0a293385c3b7f81e6772c8d9203e7328ff8986` |
| **ACNH Wii U Builder** | Linux (`.AppImage`) | `ACNH-WiiU-Builder-1.5.0-linux-x64.AppImage` | `81.37 MiB` (`85,326,328 B`) | `7a73e6c0b12418c5d1fa999fe32186719a575db282a8bf906ff49367fa22a6b4` |
| **ACNH Wii U Builder** | Linux (`.deb`) | `ACNH-WiiU-Builder-1.5.0-linux-x64.deb` | `6.89 MiB` (`7,227,354 B`) | `5e50eb64738822b4dc2b6593d0424d0e7cd07ae34e43e91e347e042c760d73ec` |
| **Minecraft Wii U Builder** | macOS (`arm64`) | `Minecraft-WiiU-Builder-1.5.0-macos-arm64.dmg` | `6.12 MiB` (`6,417,101 B`) | `af94b41a59c19927141ae7ce9125296fa6b10ccfc4b35c0f7169ae44604c05d9` |
| **Minecraft Wii U Builder** | Windows (`x64`) | `Minecraft-WiiU-Builder-1.5.0-windows-x64.exe` | `4.96 MiB` (`5,201,008 B`) | `13642dc2d550cdf4b8c6d642954b478c50510f0fb8d36dd0e9e2968266850697` |
| **Minecraft Wii U Builder** | Linux (`.AppImage`) | `Minecraft-WiiU-Builder-1.5.0-linux-x64.AppImage` | `81.38 MiB` (`85,330,424 B`) | `3e1e15d1941d7c4ab59bed16f8d407037ae1c9a255f2fe6d2e3eac08aff856bc` |
| **Minecraft Wii U Builder** | Linux (`.deb`) | `Minecraft-WiiU-Builder-1.5.0-linux-x64.deb` | `6.90 MiB` (`7,230,686 B`) | `47eae5a5b12fad9b39f689ca8feba5bbf23ceccbc8e4366a9ec38e19bf53af9c` |
| **Buckshot Roulette Wii U Builder** | macOS (`arm64`) | `Buckshot-Roulette-WiiU-Builder-1.5.0-macos-arm64.dmg` | `6.12 MiB` (`6,417,159 B`) | `7e361e24d0178e74d94e28fc99e846814373579d85cc3fc85fc9a79485be8723` |
| **Buckshot Roulette Wii U Builder** | Windows (`x64`) | `Buckshot-Roulette-WiiU-Builder-1.5.0-windows-x64.exe` | `4.96 MiB` (`5,196,479 B`) | `90d819ed3bc551adc3b69fb051986c47cf53f0bb41db4c0258e29ac47945abb5` |
| **Buckshot Roulette Wii U Builder** | Linux (`.AppImage`) | `Buckshot-Roulette-WiiU-Builder-1.5.0-linux-x64.AppImage` | `81.38 MiB` (`85,330,424 B`) | `d440eff0c4f0fc296e6aa039d329a90ec9c344e9e15636ea4386a5eea976a2ac` |
| **Buckshot Roulette Wii U Builder** | Linux (`.deb`) | `Buckshot-Roulette-WiiU-Builder-1.5.0-linux-x64.deb` | `6.89 MiB` (`7,230,112 B`) | `ec4748e5d991ccb8e9227cc1de678b62b9822b27ac2246d6e8f1a81ee254e781` |
| **Slime Rancher Wii U Builder** | macOS (`arm64`) | `Slime-Rancher-WiiU-Builder-1.5.0-macos-arm64.dmg` | `6.12 MiB` (`6,417,292 B`) | `45b973f950c2d6c858a976ea07c4c6bee4bf6e9ac185354567980e3d67f524a8` |
| **Slime Rancher Wii U Builder** | Windows (`x64`) | `Slime-Rancher-WiiU-Builder-1.5.0-windows-x64.exe` | `4.96 MiB` (`5,202,306 B`) | `6b1ac9de79ca3644e6b1438c9e01b2108f538ed32fc1a1da3f7c91e1e8e36344` |
| **Slime Rancher Wii U Builder** | Linux (`.AppImage`) | `Slime-Rancher-WiiU-Builder-1.5.0-linux-x64.AppImage` | `81.38 MiB` (`85,330,424 B`) | `9a965c67e0719cc157058d2cf9fcde0f3ac771b989f72f44846c45d92a947d32` |
| **Slime Rancher Wii U Builder** | Linux (`.deb`) | `Slime-Rancher-WiiU-Builder-1.5.0-linux-x64.deb` | `6.90 MiB` (`7,230,754 B`) | `d7b92df4f98e7664865365efc359bd9ff9ac9b9bc91f06ec76778e263442c49b` |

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
