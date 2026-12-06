# Saves, Files and Diagnostics

## What gets saved, and where?

Savepoint creates a separate data directory for each game path. On Linux, the default application directory is `~/.config/open-game-library`; its `saves` folder holds per-game data and `logs` holds launch logs. If `XDG_CONFIG_HOME` is set, it changes the Linux configuration root. Windows and macOS use their platform-specific application-data locations. See the [getting started guide](https://logandoesthings.github.io/open-game-library/guide/getting-started.html) for current details.

A core may expose **save RAM** through libretro or manage its own files inside the save directory. Savepoint writes exposed save RAM during normal shutdown and rejects unexpected size mismatches to reduce the risk of overwriting an existing file. This is a protective check, not a guarantee: core-managed saves, failures, crashes, and every game's save behavior are not fully validated.

The per-game directory is derived from the game's absolute path. **Moving or renaming a game can cause Savepoint to use a different save directory.** The original data is not necessarily lost, but it will not automatically be associated with the new path. Keep independent backups of valuable saves and writable console disk images before moving games, switching cores, or trying a new build. Do not edit a save or virtual SD image while the game is running.

## How to test a save safely

1. Back up existing data outside the active save directory.
2. Run the game and make an in-game save using the game's own menu.
3. Exit the game normally, then close and relaunch it with the same file path and core.
4. Confirm that the game loads the expected progress. Keep a copy of the log and note the game, core and operating system if reporting a problem.

A file appearing on disk is not by itself proof that progress was written or can be reloaded. Do not assume save files can be exchanged between cores without checking their documentation.

## Read and share a log

Each launch produces a log. In the app choose **Diagnostics → View latest launch log** for the current session. A useful report distinguishes a file-not-found or missing-library error from a core rejection, graphics failure, or a crash. Note whether a window appeared, whether any input worked, and the exact message.

Logs may include usernames, local paths, device details, or game names. Review and remove information you do not want public before sharing. Never upload private keys, firmware, game files, or someone else's saves to an issue.
