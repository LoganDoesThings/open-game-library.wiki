# Nintendo DS, 3DS, GameCube and Wii

The names below identify candidate cores used in project experiments. Obtain compatible cores separately, check their own requirements and licenses, and consult [Console Compatibility](Console-Compatibility) for what has actually been validated.

## Nintendo DS

Choose **Nintendo DS** in both the library and core screen and register a compatible DeSmuME libretro core. Select your game and the active core, then launch. DS BIOS and firmware can be optional for the documented candidate cores. When using external files with DeSmuME, import the relevant files in **Console setup**, enable its external BIOS/firmware option in **Performance**, and relaunch. A different core or build can have different requirements.

The project has reached SoulSilver's information menu with simulated input, but physical controls, gameplay, and real in-game save/reload need further tests. See the [DS test notes](https://logandoesthings.github.io/open-game-library/guide/ds-test.html) and the [system-file guide](https://logandoesthings.github.io/open-game-library/guide/console-setup.html).

## Nintendo 3DS

Choose **Nintendo 3DS**, register a compatible Azahar libretro core and launch compatible content. Use the layout setting described in [Setup and Controls](Setup-and-Controls). A local homebrew title has been run and its score restored after relaunch, but that does not establish commercial-game compatibility or physical audio and input.

### If homebrew has no audio

Some Azahar `.3dsx` homebrew checks its virtual SD for a DSP file before starting audio. In a controlled test, the same title produced no audio frames without the file but delivered non-silent samples to a muted backend with a zero-filled placeholder. To try the optional high-level-audio setup, close the game, select its 3DS homebrew entry, then choose **Diagnostics → Prepare selected 3DS homebrew audio…** and confirm. Relaunch to test. The action creates a per-game placeholder without replacing an existing file.

This placeholder is **not firmware** and does not implement low-level DSP emulation. It may not help every title and does not decrypt games. Audio device initialization and nonzero samples do not prove that sound is audible through physical speakers. See the [3DS testing guide](https://logandoesthings.github.io/open-game-library/guide/nintendo-3ds-testing.html) for the measured test and limitations. The action is available in source after PR #13. A local development AppImage and ZIP were rebuilt with it; older released packages need rebuilding. The packaged host has been tested with simulated input and a silent audio sink, but the packaged graphical setup action and physical input or speaker audibility remain unverified.

If the core reports **encrypted content**, changing a filename or extension does not decrypt it. Savepoint does not currently offer a validated automatic decryption or 3DS key-import flow. Use the linked guide to obtain a compatible dump from your own console and game: [3DS setup and testing](https://logandoesthings.github.io/open-game-library/guide/nintendo-3ds-testing.html).

## GameCube and Wii

Dolphin libretro is a candidate core. It needs the matching Dolphin `Sys` support-data tree in `system/dolphin-emu/Sys`; creating an empty folder is not the same as supplying those files. Savepoint's OpenGL host path is experimental. GameCube and Wii share file extensions, so choose the correct system in the library. Refer to [console setup](https://logandoesthings.github.io/open-game-library/guide/console-setup.html) for paths and [Wii tests](https://logandoesthings.github.io/open-game-library/guide/wii-test.html) for evidence and limitations.

### What is the Wii virtual SD?

It is a file on your computer that the tested Dolphin core can treat as an SD card. It is **optional for ordinary Wii game launches**. Some homebrew expects extra assets or configuration on one. It is not automatically a transfer of all your game data.

For supported homebrew, select the Wii entry and choose **Wii SD (optional)…** to create a new image from the app folder or import a prepared image. The image is placed in that game's save area and existing images are not replaced. Creating one requires `mtools`; the app's current workflow creates a 128 MiB image and rejects homebrew folders larger than 96 MiB. Other homebrew may need a different layout. Close the game and back up existing images before editing them. The [Wii guide](https://logandoesthings.github.io/open-game-library/guide/wii-test.html) describes the exact location and constraints.
