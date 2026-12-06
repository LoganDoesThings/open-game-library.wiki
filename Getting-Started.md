# Getting Started

Savepoint brings a library and compatible third-party cores together in one application. The cores and your games are supplied separately.

## Start from source

You need Python 3.10 or newer with Tk, the SDL2 runtime, a compatible libretro core, and a game file that core supports. Follow the platform-specific instructions in the [getting started guide](https://logandoesthings.github.io/open-game-library/guide/getting-started.html).

```bash
git clone https://github.com/LoganDoesThings/open-game-library.git
cd open-game-library
python3 -m emulator_frontend.app
```

1. In **Library**, choose the system and add a game or folder.
2. In **Cores**, select the same system, add a compatible core and choose **Use selected**.
3. Return to **Library**, select the game, and choose **Play selected**.
4. If launch fails, open **Diagnostics** to inspect the launch log.

See [platforms and packages](Platforms-and-Packages) before choosing a download. A Windows ZIP must be extracted in full: the EXE uses its adjacent files. Cores can require additional native libraries, firmware, or graphics support.
