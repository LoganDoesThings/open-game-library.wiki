# Setup and Controls

## System files and firmware

Some cores need system data or BIOS/firmware files; others can run particular content without them. The requirements depend on the core and game. Savepoint does not bundle or automatically download these files, and adding a BIOS does not install an emulator or prove that a game will work.

In **Console setup**, choose a system. **Prepare folders** creates documented locations; select a listed slot and choose **Import selected file** to copy a supplied file. Imports check simple size or header properties for supported slots and do not replace an existing file. A **present (unverified)** result means a file exists; it is not proof of authenticity, compatibility, or successful installation by the core.

Use the [console setup guide](https://logandoesthings.github.io/open-game-library/guide/console-setup.html) for the current slots, paths, core requirements, and links for obtaining your own files. Keep console-specific keys, firmware, writable disk images and saves private. Back them up before making changes.

## Keyboard and controllers

The default keyboard controls shown by the host are arrows for directions, **Z = A**, **X = B**, **A = Y**, **S = X**, **Q = L**, **W = R**, **Enter = Start**, **Right Shift = Select**, and **Esc = quit**. These are libretro button labels; what a specific game does with them depends on the core. You can edit keyboard and generic joystick mappings in **Controllers**.

Connect a controller before launching a game, and pair Bluetooth devices through your operating system. SDL-recognized gamepads use a standard mapping; other joysticks use a generic path and can require remapping. Detection alone does not prove every button, axis or trigger works in a game. Physical Xbox, Switch and GameCube controller testing is incomplete; hot-plugging, motion, rumble, and per-game player assignment are not implemented. See [controller support](https://logandoesthings.github.io/open-game-library/guide/controller-support.html) for specific devices and the optional Wii Remote path.

## DS and 3DS screens

Choose **Performance → DS / 3DS screen layout**, select stacked or side-by-side, save the setting and relaunch. For the supported cores, click or drag on the lower screen—on the right in side-by-side mode—to send touch input. Black borders do not register touches. Core and game behavior varies, and physical mouse input still needs further testing. See [Nintendo Systems](Nintendo-Systems) and the [3DS guide](https://logandoesthings.github.io/open-game-library/guide/nintendo-3ds-testing.html).

## Optional 3DS homebrew audio

For selected Azahar `.3dsx` homebrew, **Diagnostics → Prepare selected 3DS homebrew audio…** can create a non-overwriting, zero-filled marker in the game's virtual SD. Close the game first. The marker is for high-level audio emulation, is not console firmware, and may not help every title. See [Nintendo Systems](Nintendo-Systems) for the test results and limitations.

## Display and performance

Performance settings apply on the next launch. The `auto` renderer is a starting point for software-frame presentation, not a guarantee or benchmark. Nearest and linear are scaling filters; changing them does not increase internal game resolution. Window scale changes the starting size. DeSmuME's separate internal resolution and thread settings can affect resource use and may not be supported by every core build. For details see the [performance guide](https://logandoesthings.github.io/open-game-library/guide/performance.html).
