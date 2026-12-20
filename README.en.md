# ClaudeCage (display name: Cage) 0.2.7

One signed fnOS package for x86_64 and ARM64 that runs Cage (Claude Cage 0.2.7, MIT license, with upstream attribution) inside a fnOS virtual machine.

- App ID: `ClaudeCage`
- Display name: `Cage`
- Package: `cage_all_0.2.7.fpk`
- Version: `0.2.7`
- Minimum fnOS version: `1.2.0401`

## Install, upgrade and uninstall wizards

### Install wizard

Choose the data volume, CPU cores (2 / 4 / 8), memory (768 MB – 8192 MB), disk limit (16 / 32 / 64 / 128 GiB), autostart, VM connection mode (`managed` creates a new dedicated VM named `Cage`; `existing` connects to an existing VM), and a required HTTPS listener (NAS host, port default `18765`, dedicated password at least 16 characters); these fields cannot be left empty in the install wizard.

Package extraction and app registration take about 20 seconds. The first start downloads the Debian 13 cloud image and bootstraps guest components over the internet; depending on network speed this takes from about ten minutes to tens of minutes.

### Upgrade wizard

The dedicated disk and projects are preserved. CPU, memory, disk limit and autostart can be changed; the existing VM connection and HTTPS settings are kept.

### Uninstall wizard

- Keep dedicated VM (default): removes the app but keeps the disk and configuration for reinstall.
- Delete dedicated VM: permanently removes the disk, projects and configuration.

## First use

Enable the fnOS Virtual Machine app and KVM, install the package, then open `Cage` from App Center and wait for the environment to become ready. Follow Cage's official page to create the Cage account, configure networking and sign in to Claude.

## Standalone HTTPS port (default 18765)

The standalone listener uses a self-signed certificate; accept the browser warning on first visit. The browser then shows a native HTTP Basic authentication dialog:

- Default username: `cage`
- Password: this is **not** your fnOS password and **not** your Cage account password. It is the **HTTPS access password** (`HTTPS 独立访问口令`) set in the install wizard.

To view or change it:

- **App settings → Runtime settings → HTTPS standalone access password**, or
- **Settings app → All apps → Cage → Runtime settings → HTTPS standalone access password**

## fnOS folder authorization

Cage uses fnOS's official authorization API to mount selected NAS folders into the VM.

1. Open `Cage` from App Center (the standalone 18765 page cannot open the fnOS picker).
2. In Cage's official UI go to **Settings → Environment & recovery → Current project** and click the folder icon.
3. Pick a folder in the fnOS picker and confirm. fnOS grants the folder ACL to the app user `cageapp`, and Cage shares it as the current project.

This requires `disable_authorization_path = false`, `micro_app = true` in the manifest and `trim.file.userAccess` in `config/resource`. Revoking a share does not switch Cage to another project automatically; select a folder again to replace it.

## Dependencies

### fnOS host

- fnOS ≥ `1.2.0401`, App Center App ≥ `1.34.0`
- `trim.vm` and KVM enabled
- libvirt / virsh
- `cageapp` app user and `cage` group
- fnOS unified gateway (`/app/ClaudeCage`)
- User folder authorization (`trim.file.userAccess`)
- An app data volume with at least ~16 GiB free
- Internet access for the first start (Debian 13 image and guest components)

### Guest VM

Prepared automatically: Debian 13 cloud image matching the NAS architecture, rootless Docker, sshfs, git, Firefox, code-server, Claude Code and the Cage server bundled in the package.

## fnOS open capabilities

Used: unified gateway `/app/ClaudeCage`, `micro_app`, `pickUserFile` (`trim.file.userAccess`), runtime HTTPS password setting.

Available for later: `pickSharedFile`/`authorizeSharedFile`, `authorizeUserFile`, `trim.file.checkUserACL`, `trim.file.convertPath`, `getPlatformConfig`, `os/theme` and `os/language`, page routing (`openFile`, `openFileManager`, `openAppSetting`, `openURL`), `setExitPageTips`, and backend open API via `TRIM_API_TOKEN` (never persist or expose this token).

## Test status

- x86_64: verified on a real fnOS NAS — install, start, unified gateway official UI, folder authorization and sharing.
- ARM64: package architecture built, not tested on ARM hardware due to limited resources.
- Privileged configuration is for local testing only; store review is still pending.

Source: `cage_0.2.7`; upstream: `upstream/Claude-Cage-0.2.7`; runtime kits: `kits/`. Build with `tools/build.ps1` (signed with the official fnOS developer certificate). Logs: `/var/apps/ClaudeCage/var/cage.log`.