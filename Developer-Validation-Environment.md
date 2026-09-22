# Developer validation environment

The validator repository contains the portable validation implementation and
example configuration. Machine-specific orchestration belongs outside the
project because repository locations, Wine prefixes, SSH aliases, sysroots,
and physical-panel paths differ for every developer.

Lee Ballard's public
[`dotfiles`](https://github.com/ballle98/dotfiles) repository is a working WSL
example. Its
[`AqualinkD.code-workspace`](https://github.com/ballle98/dotfiles/blob/main/vscode/workspaces/AqualinkD.code-workspace)
opens AqualinkD, the validator, and both wikis together and defines tasks for:

- native and Raspberry Pi cross-builds;
- deployment and foreground debugging on the Pi;
- physical-panel PDA validation;
- headless Power Center PDA fast and full suites; and
- headless Power Center RS fast and full suites.

The workspace calls small scripts under
[`bin/`](https://github.com/ballle98/dotfiles/tree/main/bin). In particular,
[`run-aqualinkd-validator-power-center.sh`](https://github.com/ballle98/dotfiles/blob/main/bin/run-aqualinkd-validator-power-center.sh)
creates a private PTY pair, maps Wine COM3, renders the temporary AqualinkD and
site configuration from the validator's checked-in examples, runs the selected
suite, and restores COM3 during cleanup.

Treat this repository as an example rather than a required installation. Clone
the projects as adjacent directories or adjust the workspace folder paths, and
change the Wine prefix, SSH host aliases, sysroot, and deployment destinations
to match the local machine. The validator's default headless Xvfb mode keeps
the Windows emulator isolated from ordinary desktop keyboard and mouse input.
Use `--power-center-display desktop` only while watching or diagnosing the
automation.

For parallel PDA and RS validation, give each run a separate Wine prefix,
COM/PTY pair, temporary configuration, HTTP port, and artifact directory. The
validator allocates a private X display automatically and rejects concurrent
reuse of one Wine prefix.

See [Jandy Power Center emulator](Jandy-Windows-Panel-Simulator) for Wine and
Alwin32 installation, the tested model matrix, and protocol configuration.
