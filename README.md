# RedOnion cores

Test builds of RetroArch cores for [RedOnion](https://github.com/Amiga500/Onion) on Miyoo Mini, Mini v4, Mini Plus and Mini Flip.

Website: [RedOnion website](https://amiga500.github.io/RedOnion-site/)

These packages are unofficial and separate from RedOnion releases. They are meant for testing: the cores are rebuilt from current upstream source code, unmodified, for the Cortex-A7 (ARMv7, NEON, hard-float) of these devices.

## Downloads

See [Releases](../../releases). Each release has:

- the cores package (`.so` and `.info` files for `SD:/RetroArch/.retroarch/cores/`), with a README, the build notes, the source repositories and commits, SHA-256 checksums and the license of each core;
- any extra data a core needs (for example the ScummVM system files).

## Before installing

- Back up the original files in `SD:/RetroArch/.retroarch/cores/` first.
- Install a few cores at a time, so a problem points to one core.
- Save states made with older cores may not load. Make a normal in-game save first.
- Read the README in the package: some cores changed their settings folder or options.

## Reporting

Please report your device, the cores you tried, whether games run as fast as before with sound OK, and whether a game that had a problem now works. Use the [RedOnion issues](https://github.com/Amiga500/Onion/issues) or the RedOnion community.

## Sources and licenses

All cores are built from unmodified upstream sources. The repository, commit and build command of each core are in the `SOURCES` files inside each package, and every license is in its `licenses/` folder. Several cores are licensed for non-commercial use only: these packages must not be sold.
