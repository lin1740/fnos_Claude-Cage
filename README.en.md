# Cage for fnOS

[简体中文](README.md) · English

Run Claude Code on your fnOS NAS and open the Cage workbench in a browser. The installer uses the fnOS Virtual Machine app to create a Debian 13 guest automatically. No manual OS installation, SSH address or key setup is required.

> **Development preview** · Based on [Claude Cage 0.2.6](https://github.com/Lee-xeo/Claude-Cage/releases/tag/v0.2.6). No signed FPK has been published here yet.

## Hardware testing

| Platform | Verified | Still to test |
| --- | --- | --- |
| x86_64 | VM creation, loading the upstream UI, running `claude --version`, stopping and reopening Cage | A fully unattended clean install and a signed-in Claude task |
| ARM64 | Upgrade, VM creation, setup page, stop and start | Full workbench and Claude Code operation. Testing paused due to limited disk space. |

## Requirements

- fnOS 1.1.3100 or later, subject to the Virtual Machine app's own requirements.
- Hardware virtualization enabled, working KVM and the fnOS Virtual Machine app installed.
- At least 2 vCPUs. We recommend 4 GiB RAM and a 32 GiB virtual disk. Allow at least 16 GiB free on the data volume for initial setup, plus space for projects and caches.
- Internet access for the initial system image and tool downloads.

## First launch

1. Once a signed FPK is available, download it from [Releases](https://github.com/lin1740/fnos_Claude-Cage/releases) and choose manual installation in App Center.
2. Select the volume, CPU count, memory, disk limit and VM autostart preference.
3. The fnOS gateway is enabled by default. To also use a dedicated HTTPS port, enter the NAS address, port and separate password. The default port is `18765`, the username is `cage`, and the certificate is self-signed.
4. Select **Open** in App Center to follow setup. Create a local Cage account and save the recovery key when prompted. Sign in to Claude separately to use Claude Code.

## Stopping, upgrading and uninstalling

Save your work before stopping Cage. The app closes its gateway and shuts down its managed VM. Upgrades retain the virtual disk. Uninstall keeps data by default so you can reuse the environment on the same volume. **Permanent deletion removes projects inside the VM. Back up first.**

When [reporting an issue](https://github.com/lin1740/fnos_Claude-Cage/issues), include the architecture, fnOS version, free storage, failed step and a redacted error message. Omit passwords, tokens, private keys and recovery keys.

## Credits

- Upstream project — [Lee-xeo / Claude-Cage](https://github.com/Lee-xeo/Claude-Cage)
- fnOS integration — [键盘敲粥香](https://www.lin1740.de5.net)
- This repository uses the [MIT license](LICENSE). Upstream and third-party components retain their respective licenses.
