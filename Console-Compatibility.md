# Console Compatibility

Savepoint's library categories are a way to organize files. They are not a promise that a core, BIOS, game, input method, audio, save, or graphics path will work. The [maintained console support table](https://logandoesthings.github.io/open-game-library/guide/console-support.html) is the source for the most current, specific results.

## How to read a result

| A result says… | What that establishes | What it does not establish |
| --- | --- | --- |
| Library-only | Savepoint can catalog selected file types. | A working game engine or enabled launch. |
| Core loaded / startup | A particular core initialized in a particular environment. | That a game can be played. |
| Menu or intro displayed | The tested content produced a screen. | Input, sound, saving, reload, or performance. |
| Gameplay interaction | A particular test progressed after input. | Every controller, game, or operating system works. |
| Save and reload | A specific save persisted in that test. | All cores or games preserve saves correctly. |

## Current examples

| System | Project evidence and limits |
| --- | --- |
| Game Boy, Color and Advance | Library and candidate core paths exist; consult the status guide for the scope of game tests. |
| Nintendo DS | SoulSilver reached an information menu using simulated input. Physical controls and in-game save/reload need testing. |
| Nintendo 3DS | Azahar homebrew ran and one title restored a saved score. Commercial games, physical input, and audible sound remain unverified. |
| GameCube and Wii | Dolphin core experiments reached a Wii game save prompt and a homebrew menu. Input and save behavior still need verification. |
| PlayStation 3 / 4 | PS3 homebrew reached a screen; the PS4 core path is experimental. Commercial gameplay is not validated. |
| Original Xbox | A Halo test reached its opening cinematic; gameplay and controls were not verified. |
| Xbox 360 | Selected Linux tests reached opening or homebrew menu screens through the experimental Vulkan bridge. Gameplay, physical input and saves are unverified. |
| Switch, PS5, Xbox One | Library-only; normal game launches are disabled. |

These observations are not rankings or compatibility guarantees. Use [Nintendo Systems](Nintendo-Systems) and [Xbox and PlayStation](Xbox-and-PlayStation) for the setup context, or see the [modern-console guide](https://logandoesthings.github.io/open-game-library/guide/modern-consoles.html) and [roadmap](https://github.com/LoganDoesThings/open-game-library/blob/main/ROADMAP.md).
