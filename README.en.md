# Cage for fnOS

[简体中文](README.md) · [Downloads](https://github.com/lin1740/fnos_Claude-Cage/releases) · [Issues](https://github.com/lin1740/fnos_Claude-Cage/issues)

Cage brings the isolated [Claude Cage](https://github.com/Lee-xeo/Claude-Cage) workspace to fnOS, with a browser, terminal, and project folders.

## Contents

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Access and use](#access-and-use)
- [Upgrade and uninstall](#upgrade-and-uninstall)
- [Troubleshooting](#troubleshooting)

## Features

- One signed FPK for x86_64 and ARM64.
- Provision a dedicated Debian VM or connect an existing Linux VM.
- Access through the fnOS gateway, with an optional standalone HTTPS entry.
- Grant project folder access through the fnOS file picker.

## Requirements

| Item | Requirement |
| --- | --- |
| fnOS | 1.2.0401 or newer |
| Architecture | x86_64 or ARM64 |
| Dependency | fnOS Virtual Machine app |
| Suggested resources | 2 CPU cores, 3 GiB of RAM, and free space for the VM disk |

## Installation

1. Download the signed FPK from [Releases](https://github.com/lin1740/fnos_Claude-Cage/releases).
2. Open App Center and choose Manual Installation.
3. Choose a data volume, VM resources, and connection mode. Managed setup downloads Debian and prepares the environment. Setup time depends on the device and network.

## Access and use

Open Cage from App Center. To use a NAS project folder, select it in Cage and approve access through the fnOS picker. Enable standalone HTTPS explicitly in settings if needed.

## Upgrade and uninstall

Back up important projects before upgrading. The uninstall wizard can retain the dedicated VM for a later reinstall or delete its disk and configuration.

## Troubleshooting

- **Slow first launch**. Check the setup wizard and VM status.
- **Browser stays blank**. Record when you clicked Browser, the NAS architecture, and any error. Check `/var/apps/ClaudeCage/var/cage.log`.
- **Folder access fails**. Open Cage from App Center and check the app’s file permissions.

Remove passwords, tokens, and private addresses before attaching logs to an issue.

## Upstream and license

Upstream is [Lee-xeo/Claude-Cage](https://github.com/Lee-xeo/Claude-Cage). See [LICENSE](LICENSE).

