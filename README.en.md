# Cage for fnOS

[简体中文](README.md) · [Releases](https://github.com/lin1740/fnos_Claude-Cage/releases) · [Issues](https://github.com/lin1740/fnos_Claude-Cage/issues) · [lin1740.com](https://www.lin1740.com/)

Cage packages [Claude Cage](https://github.com/Lee-xeo/Claude-Cage) for fnOS. It runs a browser, terminal, and project workspace inside a Linux VM and provides an App Center entry.

## Contents

[Features](#features) · [Requirements](#requirements) · [Installation](#installation) · [Access and ports](#access-and-ports) · [Quick start](#quick-start) · [Upgrade and uninstall](#upgrade-and-uninstall) · [Troubleshooting](#troubleshooting) · [Known limitations](#known-limitations) · [Feedback support and license](#feedback-support-and-license)

## Features

- One signed FPK for x86_64 and ARM64.
- Provision a dedicated VM or connect an existing, prepared Linux VM.
- Open through the fnOS gateway, with optional standalone HTTPS.
- Grant access to a project folder through the fnOS file picker.

## Requirements

| Item | Requirement |
| --- | --- |
| fnOS | 1.2.0401 or newer |
| NAS architecture | x86_64 or ARM64 |
| Managed VMs | fnOS Virtual Machine app and working KVM |
| Suggested resources | 2 CPU cores and 3 GiB of RAM, allowing for other NAS services |
| Storage | Free space for the VM disk, projects, and runtime data |
| Network | Managed setup downloads Debian and runtime components |

## Installation

1. Download the signed FPK from [Releases](https://github.com/lin1740/fnos_Claude-Cage/releases) and compare its SHA256 with the release notes.
2. Choose Manual Installation in App Center, select the FPK, and choose a data volume.
3. Select a VM mode. Managed mode creates a dedicated Cage VM. For an existing VM, configure its address, SSH user, and verified host public key.
4. In managed mode, wait for the image download, setup, and readiness check to finish. Open Cage from App Center.

## Access and ports

| Entry | Usage |
| --- | --- |
| fnOS gateway | Launch Cage from App Center. The gateway path is `/app/ClaudeCage/` and supports the fnOS folder picker |
| Standalone HTTPS | Enable in Cage runtime settings. The default port is `18765` and default username is `cage`. Set the access password in the same settings and verify the self-signed certificate before use |

## Quick start

1. Open Cage and follow its setup prompts. Sign in to Claude through the upstream flow when using Claude features.
2. Open **Settings → Environment and Recovery → Current Project**, click the folder icon, and confirm the grant in the fnOS picker.
3. Return to the workspace and open Browser or Terminal. The first browser click starts the selected browser instance and connects its display.
4. If the internet check fails, Cage pauses external access. Check the selected proxy under Network and Proxy and run the check again.

## Upgrade and uninstall

- **Upgrade**. Back up important projects first. After updating, check the VM connection, project folders, and permissions.
- **Increase memory**. Use the app settings to expand a managed VM. Save work before the VM restarts.
- **Uninstall**. The wizard retains the dedicated VM by default. Choose disk deletion only when its projects and data are no longer needed.

## Troubleshooting

| Symptom | First check |
| --- | --- |
| Installation stays in preparation | Check download connectivity, free space, and VM startup |
| Browser stays in preparation or connecting | Record the click time, first visible frame, reconnects, and VM CPU and memory use |
| Scrolling is slow | Record the scroll behavior and VM load, and specify the gateway or standalone HTTPS entry |
| Folder authorization fails | Open from App Center and check the app's file access permissions |
| Internet access fails to resume | Check proxy reachability and record the exit-check message |

Application log: `/var/apps/ClaudeCage/var/cage.log`. Remove credentials, tokens, and private addresses before sharing.

## Known limitations

- The browser display uses VNC. Responsiveness depends on NAS load, client decoding, and network latency.
- The fnOS package currently uses software rendering for the server-side browser. GPU detection reports device availability.
- The fnOS folder picker requires the App Center entry.

## Feedback, support, and license

[Open an issue](https://github.com/lin1740/fnos_Claude-Cage/issues) with the fnOS version, NAS architecture, access method, and steps to reproduce. Publisher website: [lin1740.com](https://www.lin1740.com/).

This repository maintains the fnOS adaptation. [Lee-xeo/Claude-Cage](https://github.com/Lee-xeo/Claude-Cage) maintains the upstream project. Thanks to the upstream and fnOS communities. See [LICENSE](LICENSE).
