# Getting Started

This walkthrough gets a game into the library and selects an engine to run it. It assumes you have a supported computer, a compatible libretro core, and a game or homebrew file you are entitled to use. These are not bundled with Savepoint.

## 1. Choose how to run Savepoint

For a published build, start at [GitHub Releases](https://github.com/LoganDoesThings/open-game-library/releases) and read the [package validation notes](https://logandoesthings.github.io/open-game-library/guide/package-validation.html). A draft release is not the same as a published release. Extract the entire Windows ZIP before starting `Savepoint/Savepoint.exe`; its neighboring files are needed.

For a source checkout, you need Python 3.10 or newer with Tk and SDL2. Install the appropriate prerequisites for your operating system first, then:

```bash
git clone https://github.com/LoganDoesThings/open-game-library.git
cd open-game-library
python3 -m emulator_frontend.app
```

Use [Linux installation](https://logandoesthings.github.io/open-game-library/guide/linux-distributions.html), [Windows validation](https://logandoesthings.github.io/open-game-library/guide/windows-validation.html), or [macOS setup](https://logandoesthings.github.io/open-game-library/guide/macos.html) for platform-specific details. macOS remains a preview and hardware testing is incomplete.

## 2. Add a game

1. Open **Library** and choose the game system.
2. Select **Add game** for one file or **Add folder** to scan a folder.
3. Check the item appears under the correct system. If GameCube and Wii files have the same extension, choose the intended console yourself.

The app saves paths to files; it does not copy or install a game by adding it. If a file is moved, the old entry can stop working. A scan recognizes selected extensions but does not prove a file is valid or compatible. Background scans can be cancelled. Removing an entry does not delete the game file; a remembered folder can add it again on refresh. Use **Manage folders** to stop scanning a folder.

## 3. Add and select a core

1. Open **Cores** and choose the same system as the library entry.
2. Choose **Add core** and select an existing compatible libretro library for this operating system.
3. Select the core and choose **Use selected**. You may register more than one core for a system and switch which one is active.

The core is separate software. Its native dependencies, graphics support, firmware, and licensing must be checked independently. Adding a core does not establish that it works with every game or that Savepoint implements every feature it requests.

## 4. Launch, then verify

Return to **Library**, select the game and choose **Play selected**. If it fails, open **Diagnostics → View latest launch log**. Read [Saves, Files and Diagnostics](Saves-Files-and-Diagnostics) before sharing logs, and keep an independent backup of any save you value.

A visible menu is an encouraging first step, not a complete test. Try controls, a quiet audio test, an in-game save and reload, and a longer session separately. Review the [console compatibility guide](Console-Compatibility) for what has already been tested and what remains open.
