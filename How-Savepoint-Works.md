# How Savepoint Works

Savepoint is the part you interact with: it keeps a library, records which core you selected for a system, and starts a separate host process when you launch a game. A **core** is a separately obtained library that implements emulation or another game engine through the libretro interface. The core does the console-specific work; Savepoint supplies the surrounding window, input, audio, and file locations where its host supports them.

```mermaid
flowchart LR
    A[Your game file] --> B[Savepoint library]
    C[Your selected core] --> D[Savepoint host process]
    B --> D
    E[Optional system files] --> D
    D --> F[Window and input]
    D --> G[Audio device]
    D --> H[Per-game data and logs]
```

For example, a Nintendo DS entry needs a DS-compatible core such as a compatible DeSmuME libretro build. You add the game to **Library**, register the core in **Cores**, select it for Nintendo DS, and press **Play selected**. Another compatible DS core can be registered and selected later. Switching a core changes the engine used for later launches; it does not automatically transfer settings or guarantee that its saves are interchangeable.

## Terms you will see

| Term | Meaning in Savepoint |
| --- | --- |
| **Library entry** | A name, system category, and path to a file. Adding an entry does not install or convert the game. |
| **Core** | A native library supplied separately, typically `.so` on Linux, `.dll` on Windows, or a compatible macOS library. It must match the operating system and architecture. |
| **System files / firmware** | Data some cores or games expect. Requirements vary; an optional BIOS for one core may not apply to another. |
| **Host process** | Savepoint's separate process that loads the core and connects supported libretro callbacks. It is not RetroArch and is not a security sandbox. |
| **Save data** | Writable game or core data. Some is exposed as libretro save RAM; other data is managed by the core in its own directory. |
| **Validation** | A recorded test of specific behavior. Startup, input, audio, saving, reload, and long sessions are separate checks. |

## Why does a game appear but fail to run?

The library uses the system you selected and file extensions when scanning. It cannot establish that the file is a valid game for that console or that your selected core supports it. For example, GameCube and Wii can both use `.iso`, and several systems use `.pkg`. Core version, firmware, graphics APIs, and the computer's hardware can also affect launch.

The normal libretro path does not start RetroArch or an external emulator application. Savepoint currently implements only a subset of the libretro API, so a core that works in another frontend may still require features Savepoint does not provide. See [Troubleshooting](Troubleshooting-and-Development) and the [console status](Console-Compatibility) before assuming a game is compatible.
