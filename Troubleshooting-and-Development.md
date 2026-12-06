# Troubleshooting and Development

## If a game will not start

1. Confirm the game file and selected core still exist and match the chosen system.
2. Check the core's required native dependencies, graphics support and any user-supplied system files.
3. Open **Diagnostics** and review the launch log for a specific error. Avoid sharing personal file paths, private keys, firmware, or saves in public reports.
4. Consult the [getting started guide](https://logandoesthings.github.io/open-game-library/guide/getting-started.html) and the relevant platform or console guide before drawing conclusions from an error.

A core runs as native code. Process separation helps contain some crashes, but is not a security sandbox. Only load cores and content from sources you trust.

## Project links

- [Roadmap](https://github.com/LoganDoesThings/open-game-library/blob/main/ROADMAP.md)
- [Open issues](https://github.com/LoganDoesThings/open-game-library/issues)
- [Source and contribution information](https://github.com/LoganDoesThings/open-game-library)
- [Security reporting](https://github.com/LoganDoesThings/open-game-library/blob/main/SECURITY.md)
- [License and third-party notices](https://github.com/LoganDoesThings/open-game-library/blob/main/THIRD-PARTY-NOTICES.md)

Run source tests with `python3 -m unittest discover -s tests -v`. Passing automated checks does not establish game compatibility.
