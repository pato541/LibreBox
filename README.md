# LibreBox

A multipurpose GNU/Linux distribution based on NixOS, intended for TV boxes and
consoles. Built to give the user full control: no ads, no tracking, no
bloatware, no forced accounts.

Developed for the LibreBox computer, the hardware half of this project, for my senior year Engineering Practicum Project. Compatibility with other devices has not been tested.

## Status

Prototype. In active development. See the [proposal](docs/proposal.md) for the
full design document.

## Features

- Out-of-the-box media playback: Blu-ray, DVD, and streaming
- KDE Plasma Bigscreen interface, designed for TV and controller input
- Declarative system configuration: the entire system state is defined in this
  repository and can be reproduced on any compatible machine
- No ads, no tracking, no bloatware, no accounts
- Full user control and rights over the system, hardware and software

## Supported Hardware

| Device | Status | Notes |
| --- | --- | --- |
| Dell Latitude 7450 | Reference unit | Primary development and testing target |

Known limitations:

- No internal optical drive: Blu-ray and DVD playback uses an external USB drive
- Other devices are untested; configuration may need adjustment

## Installation

1. Download the latest image from [Releases](../../releases).
2. Flash it to a USB drive of 4 GB or more:
3. Boot the target machine from the USB drive.
4. Follow the on-screen setup. No account creation is required.

## Reproducing the System

The complete system state is declared in this repository.

1. Install NixOS from the official ISO.
2. Clone this repository:
   git clone https://github.com/pato541/LibreBox.git
3. Rebuild:
   sudo nixos-rebuild switch --flake.#librebox

The resulting system matches the declared configuration exactly.

## Configuration

All system options are declared in 'configuration.nix' (or the flake). Users are free to modify, extend, and redistribute their system. See [docs/configuration.md](docs/configuration.md) for a guided walkthrough.

## Roadmap

- [ ] Bootable base image with Bigscreen session
- [ ] Blu-ray and DVD playback out of the box
- [ ] Streaming apps working out of the box
- [ ] Controller and remote input setup
- [ ] Hardware safety and thermals validation
- [ ] Assembly and maintenance documentation

## License

This project is licensed under the [GNU General Public License v3.0](LICENSE)
