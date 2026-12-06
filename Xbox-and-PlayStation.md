# Xbox and PlayStation

These systems have different cores, graphics requirements, content formats and firmware needs. A category in Savepoint does not mean an engine is installed or that a title works. For current evidence and hardware constraints, see the [modern-console guide](https://logandoesthings.github.io/open-game-library/guide/modern-consoles.html).

## Original Xbox

An experimental xemu libretro core is a candidate. Its documented setup includes a boot ROM, flash BIOS and writable hard-disk image. Savepoint can import certain user-supplied files to documented slots; it does not ship the console's files. A project test of Halo reached an opening cinematic, but gameplay and physical controls were not validated. Back up writable disk images because they can contain saves. See [console setup](https://logandoesthings.github.io/open-game-library/guide/console-setup.html) for the current slots and upstream requirements.

## Xbox 360

Savepoint has a limited experimental Vulkan bridge for compatible Xenia Edge libretro builds. Normal Xbox 360 launches enable that bridge; it is not a general-purpose Vulkan implementation for every core. Tests on one Linux machine reached opening screens in a Super Meat Boy trial and an Anarch360 homebrew menu. A menu or input callback does not establish working gameplay, audible audio, or save/reload. Windows and other titles require their own tests.

For setup, select **Xbox 360**, add a suitable game or package, register the core in **Cores**, select **Use selected**, and launch. Extensionless packages may need **All files** in the chooser. Read [Xbox engineering notes](https://logandoesthings.github.io/open-game-library/guide/xbox-engine-path.html) for the bridge's scope and known limitations.

## PlayStation 3 and 4

An RPCS3 libretro candidate reached a PS3 homebrew screen. The official PS3 update can be supplied through the documented slot, but a file being present does not mean the core installed it or that a commercial game works. The experimental shadPS4 core path has not been validated in Savepoint. Hardware and operating-system requirements depend on the build; see the [modern-console guide](https://logandoesthings.github.io/open-game-library/guide/modern-consoles.html) before testing.

## Xbox One and PlayStation 5

These entries are currently library-only and normal game launching is disabled. Experimental research projects exist, but Savepoint does not have a validated playable backend for either system. Adding firmware or a file to the library does not enable one. Follow [Xbox One bridge research](https://logandoesthings.github.io/open-game-library/guide/xvalkyrie-bridge.html) and the [project roadmap](https://github.com/LoganDoesThings/open-game-library/blob/main/ROADMAP.md) for ongoing work.
