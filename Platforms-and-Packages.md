# Platforms and Packages

## Choosing a package

Start with [GitHub Releases](https://github.com/LoganDoesThings/open-game-library/releases) and the [package validation notes](https://logandoesthings.github.io/open-game-library/guide/package-validation.html). The latter identifies specific builds, checks, and limitations; a draft release is not the same as a published release. Games, cores, firmware and BIOS files are separate.

| Platform | Starting point | What still needs care |
| --- | --- | --- |
| Linux | Use the [Linux guide](https://logandoesthings.github.io/open-game-library/guide/linux-distributions.html) for source requirements and distribution notes. | AppImage or ZIP startup on one distribution does not guarantee every graphics driver or older system will work. |
| Windows | Extract the entire ZIP and run `Savepoint/Savepoint.exe` alongside its supporting files. See [Windows validation](https://logandoesthings.github.io/open-game-library/guide/windows-validation.html). | A packaged-host startup and synthetic core check do not establish real game or physical controller compatibility. |
| macOS | Follow [macOS setup](https://logandoesthings.github.io/open-game-library/guide/macos.html) for the source and preview build path. | Packaging and real Mac GUI/game testing are experimental; check the guide and release page for current availability. |

A core built for one operating system cannot simply be used on another. Its CPU architecture, dependent libraries, graphics APIs and system-file requirements matter too. Installing a graphics driver or changing system power settings is outside Savepoint's automatic performance recommendations.

## Building from source

Source installs need Python 3.10+, Tk, SDL2 and the relevant platform dependencies. The [Getting Started](Getting-Started) page shows the basic commands. Package-building instructions are in the [packaging guide](https://github.com/LoganDoesThings/open-game-library/blob/main/packaging/README.md). A local build is not automatically a signed or public release; third-party redistribution terms need review before distributing artifacts.
