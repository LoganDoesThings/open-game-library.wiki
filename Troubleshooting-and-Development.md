# Troubleshooting and Development

## Start with the symptom

| Symptom | First checks |
| --- | --- |
| Game not in library | Select the intended console; check the file still exists and has a supported extension. Scans do not identify every format. |
| “Choose a core” or missing file | Register a compatible core under the same system, choose **Use selected**, and confirm neither file moved. |
| Core fails to load | Check that its operating system, architecture, native dependencies and graphics requirements match your computer. |
| Core rejects content or reports encryption | Read the core message and its format requirements. A filename change does not decrypt or convert the content. |
| Window appears but input does not work | Check focus and the **Controllers** mapping, connect the controller before launch, then test with another known-working core or game. Physical controller support is still under validation. |
| No sound | Check OS output and volume at a low level, then inspect the launch log for the audio device and frame counts. An opened device or received frames alone does not prove audible, non-silent output. |
| Progress appears missing | Confirm the game path and core are unchanged; see [Saves, Files and Diagnostics](Saves-Files-and-Diagnostics) before modifying any data. |

In **Diagnostics → View latest launch log**, look for the first meaningful error, the core name and version, and the renderer/audio device when reported. Screens, controls, sound, save creation, and reload should be investigated separately. Review logs for private paths or other sensitive information before posting them. Never attach keys, firmware, games, or private saves to public issues.

## Report a reproducible problem

Include the Savepoint commit or package version, operating system and version, CPU and GPU, core and version, content type, steps taken, expected versus observed result, and a sanitized log. Note whether the issue occurs in a source build or a package and whether it also occurs with a different known-working core. Do not report a platform as playable based solely on a category, a core loading, or a menu.

## Contributing and security

- Review the [roadmap](https://github.com/LoganDoesThings/open-game-library/blob/main/ROADMAP.md) and [issues](https://github.com/LoganDoesThings/open-game-library/issues).
- Run source tests with `python3 -m unittest discover -s tests -v`; passing tests does not establish game compatibility.
- Follow [security reporting](https://github.com/LoganDoesThings/open-game-library/blob/main/SECURITY.md) for vulnerabilities.
- Check the [project license](https://github.com/LoganDoesThings/open-game-library/blob/main/LICENSE) and [third-party notices](https://github.com/LoganDoesThings/open-game-library/blob/main/THIRD-PARTY-NOTICES.md) before distributing builds or dependencies.

For separate upstream reference material, see [Libretro's core and content guide](https://docs.libretro.com/guides/download-cores/) and [Dolphin's guides](https://dolphin-emu.org/docs/guides/). Their own application instructions and behavior do not automatically apply to Savepoint.
