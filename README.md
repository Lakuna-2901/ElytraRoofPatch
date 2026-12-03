# ElytraRoofPatch

Limits elytra flight around the Nether roof: when a gliding player breaks the configured rules, the movement is cancelled and a warning is shown.
---

## Revival port — Paper 1.21.1

This repository is an unofficial revival fork of [bait-archived/ElytraRoofPatch](https://github.com/bait-archived/ElytraRoofPatch). The original project is no longer maintained for current servers, so it has been ported to **Paper 1.21.1** (Java 21). All credit for the original plugin goes to its original author(s). The original license and copyright notices are preserved unchanged — see `LICENSE` in this repository (license: CC0-1.0).

Current port version: **2.1.3-lakuna.2** — see [CHANGELOG.md](CHANGELOG.md) for the port's change history.

What changed in the port:
- Maven build added; Paper API 1.21.1; Java 21. The original Java code is unchanged.
- 2.1.3-lakuna.2: config options that the original 2.1.3 code never implemented (disableroof, disableroofmms, vdoubleeverywhere) are now documented as unimplemented in config.yml.
