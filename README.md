<div align="center">

# Vijan Launcher (Desktop)

**A fast, lightweight, and portable Minecraft: Java Edition launcher for Windows, Linux, and macOS.**

[![Platform](https://shields.io)](../../releases)
[![License: GPL v3](https://shields.io)](LICENSE)
[![Release](https://shields.io)](../../releases)

[Download Latest Release](../../releases) • [Android Edition](https://github.com/vijanlauncher-official/vijanlauncher-android) • [Report an Issue](../../issues)

</div>

---

> **Disclaimer:** **Vijan Launcher** is an independent, community-maintained fork of [Prism Launcher](https://prismlauncher.org). It is **not** affiliated with, endorsed by, or supported by the Prism Launcher project, Mojang Studios, or Microsoft.

---

## ✨ Features

* **Portable & Lightweight:** Built natively with C++ and Qt for minimal RAM/CPU overhead, and ready to run from a single folder or USB drive.
* **Isolated Instance Management:** Keep different Minecraft versions, saves, resource packs, and configurations completely separate.
* **Built-In Mod & Modpack Manager:** Install and update Fabric, Forge, NeoForge, and Quilt alongside mods directly from Modrinth and CurseForge.
* **Custom Themes & UI:** Personalize your launcher with custom icon packs, themes, and layouts.
* **Microsoft Account Login:** Official Microsoft authentication support for Minecraft: Java Edition.

---

## 📥 Installation (Windows Portable — Recommended)

1. Go to the **[Releases Page](../../releases)** and download the latest **Windows Portable (`.zip`)** archive.
2. Extract the `.zip` into any folder on your PC or USB drive.
3. Make sure **Java** (Java 17 or Java 21 for modern Minecraft versions) is installed on your system.
4. Run **`VijanLauncher.exe`**, sign in with your Microsoft account, and create an instance to play.

---

## 🛠️ Building from Source

```bash
git clone --recursive https://github.com
cd VijanLauncher
cmake -B build -S .
cmake --build build --config Release
```

---

## 📜 License & Credits

* Licensed under the **GNU General Public License v3.0 (GPL-3.0)** — see the [LICENSE](LICENSE) file for details.
* Built upon the open-source work of the [Prism Launcher](https://github.com), PolyMC, and MultiMC contributors.
* *Minecraft* is a trademark of Mojang Synergies AB.
