# Cage for fnOS

[简体中文](README.md) · English

Bring **Claude Cage 0.2.7** to fnOS: install **Cage** from App Center, let the app create and manage a Debian 13 virtual machine automatically, and open the **official upstream Cage workbench** directly in your browser.

> Status: development preview, based on upstream [Claude Cage 0.2.7](https://github.com/Lee-xeo/Claude-Cage). The adapted version is `0.2.7` (strictly matching upstream), the display name is `Cage`, and the fnOS app identifier is `ClaudeCage`. The developer certificate is still under review, so no signed package has been published in this repository yet.

## Highlights

- **One-step installation**: uses the fnOS Virtual Machine app to create a Debian 13 guest automatically. No manual OS installation, SSH address or key setup is needed.
- **Official upstream UI**: the fnOS unified gateway leads straight to the official Cage frontend, with no custom workbench UI.
- **fnOS folder authorization**: click the folder icon next to "Current project" under Settings → Environment & recovery to choose a NAS folder through the standard fnOS permission dialog. The authorized folder is mounted live as a Cage project inside the VM, so reads and writes go directly to that NAS folder (the share is released when the gateway stops; re-select it after a restart).
- **Dual-architecture package**: one FPK contains both `amd64` and `arm64` runtime kits and gateways; the right one is selected for the NAS architecture.
- **Managed lifecycle**: first launch downloads and verifies the Debian image, builds the guest environment and starts Cage; stopping the app shuts the VM down cleanly; upgrades keep the virtual disk.
- **Least privilege**: the gateway runs as the dedicated non-root user `cageapp`; Cage inside the VM runs as the regular user `cage`; root is only used for the VM lifecycle scripts that need it.
- **Optional dedicated HTTPS entry**: fnOS unified gateway (`/app/ClaudeCage`) is used by default; a dedicated HTTPS port with a self-signed certificate and separate password can be enabled in the wizard.
- **Upstream traceability**: upstream `LICENSE`, `NOTICE`, `THIRD_PARTY_LICENSES` and the matching runtime kit are preserved in the package.

## How it works

```text
fnOS App Center
  └─ Cage app (gateway socket: ClaudeCage.sock)
       ├─ cage-gateway (non-root user cageapp)
       │    ├─ fnOS unified gateway /app/ClaudeCage → official Cage UI
       │    ├─ dedicated HTTPS port (optional, default 18765)
       │    └─ session auth, static asset paths and WebSocket forwarding
       ├─ vm-agent (SSH through the local forwarded port into the guest)
       └─ fnOS Virtual Machine app (trim.vm)
            └─ Debian 13 (display name: Cage; created/managed by this app)
                 └─ cage serve (official workbench service, user cage)
```

The fnOS Virtual Machine app shows a single VM named `Cage`. It is managed by this app; do not edit it manually elsewhere.

## Requirements

### fnOS app dependency

| Dependency | Notes |
| --- | --- |
| `trim.vm` (fnOS Virtual Machine) | **The only fnOS app dependency.** Provides libvirt, QEMU, KVM, `qemu-img`, `virsh`, OVMF (x86_64) and AAVMF (ARM64) firmware. Deployment cannot complete without the Virtual Machine app. |

Other host tools (`python3`, `curl`, `sha512sum`, `ssh-keygen`, `flock`, `awk`, `realpath`, etc.) ship with fnOS; no extra app is required.

### System and hardware

- **fnOS 1.2.0401 or later** (minimum version required for the fnOS unified gateway and open-platform folder authorization API).
- Hardware virtualization enabled and `/dev/kvm` available.
- **Architecture**: `x86_64` (SSE4.2 required by Claude Code) or `ARM64/aarch64`.
- **CPU**: at least 2 cores, 4 cores recommended.
- **Memory**: 4 GiB available recommended. The default wizard allocates 2048 MiB to the VM; before starting, the host must have more than that plus 96 MiB available.
- **Disk**: at least **16 GiB free** on the selected volume (hard check before creation). The virtual disk limit can be 16 / 32 / 64 / 128 GiB and grows on demand (qcow2); 32 GiB is recommended, with extra space for projects and caches.
- **Network**: internet access is required on first launch to download the Debian image and tools from Debian mirrors, GitHub, npm, etc. Duration depends on device performance and network conditions.

## Installation and first launch

### Install

1. Download the signed FPK from [Releases](https://github.com/lin1740/fnos_Claude-Cage/releases) once signed builds are available; the unsigned preview artifact is `cage_all_0.2.7.fpk`.
2. In fnOS App Center choose **Manual install**, upload the FPK and select a data volume.
3. Configure the wizard:
   - **CPU**: 2 / 4 / 8 cores (default 2)
   - **Memory**: 768 MiB – 8192 MiB (default 2048 MiB)
   - **Virtual disk limit**: 16 / 32 / 64 / 128 GiB (default 32)
   - **Start VM with fnOS**: off by default (started only with the app)
   - **Access**: fnOS unified gateway by default; optionally enable a dedicated HTTPS port (default `18765`, username `cage`, password at least 16 characters, self-signed certificate)

### First launch

1. Click **Open** in App Center. The first deployment creates the VM, downloads the Debian 13 image (SHA-512 verified), builds the guest environment and starts Cage in the background.
2. A short setup/progress page is shown while building; once ready it redirects (`303`) to the **official Cage UI**. The first build can take a while; you may close the page and reopen the app later from App Center.
3. Follow the official UI to create a local Cage account and save the recovery key.
4. To use Claude Code, sign in to your Claude account separately as prompted by the official UI.

## Daily use

- **Open**: click `Cage` in App Center (or its desktop icon) to enter the official workbench.
- **Dedicated HTTPS port** (if enabled): visit `https://<NAS-address>:18765`, username `cage` with your configured password. The certificate is self-signed, so the browser will warn.
- **Stop**: save your work first. The app closes the entry points and shuts the managed VM down cleanly.
- **Upgrade**: install the newer FPK from App Center; the virtual disk and data are kept.
- **Uninstall**:
  - **Keep disk and configuration** (default): removes the VM definition but keeps the disk so the environment can be reused after reinstalling on the same volume;
  - **Permanent deletion**: removes the VM disk, projects and configuration. **This cannot be undone — back up first.**

## Testing status

### x86_64

Verified with 0.2.7:

- Automatic Debian 13 VM creation and startup; fnOS Virtual Machine list shows `Cage`
- First background build completed and `cage serve` started
- Unified gateway `/app/ClaudeCage` redirects directly to the official UI
- Gateway session handshake and Vite asset base-path fixes (resolves HTTP 403 and the “工作台显示遇到异常” error screen)
- Basic access and authentication of the dedicated HTTPS port

Still to verify:

- Stability/timing of a fully unattended clean install
- A complete task after signing in to Claude

### ARM64

- The `arm64` gateway and `cloud-linux-arm64.tar` are included in the same 0.2.7 package and pass packaging checks.
- **Not yet validated on real ARM hardware.** The available ARM test NAS has only ~11.15 GiB free on `/vol1` (below the 16 GiB gate) and ~1.31 GiB available memory (below the default 2 GiB VM requirement), and the old `cage 0.2.6` still occupies ~1.4 GiB. Real-device validation will run once resources are available.

> Items not validated on real hardware are not marked as supported or fixed. See [Issues](https://github.com/lin1740/fnos_Claude-Cage/issues) for updates.

## Known limitations and notes

- Development preview: no signed package is provided until the developer certificate review completes; unsigned packages are for local testing only.
- First install depends on external downloads and may take longer when GitHub or other sources are slow.
- Requires the fnOS Virtual Machine app and working KVM; hardware virtualization is mandatory.
- Only the fnOS unified gateway and the optional dedicated HTTPS entry are exposed.
- The fnOS app identifier is `ClaudeCage`, the display name is `Cage`, and the package filename uses lowercase `cage_all_<version>.fpk`.

## Reporting issues

When opening an [issue](https://github.com/lin1740/fnos_Claude-Cage/issues), include:

- Architecture (x86_64 / ARM64), fnOS version, fnOS Virtual Machine version
- Free space on the data volume and available memory
- Failed step and redacted error logs

**Never upload passwords, tokens, private keys, recovery keys or unredacted configuration files.**

## License and credits

- Upstream project: [Lee-xeo / Claude-Cage](https://github.com/Lee-xeo/Claude-Cage) (MIT)
- fnOS integration and maintenance: [键盘敲粥香](https://www.lin1740.de5.net)
- This repository is licensed under the [MIT license](LICENSE). Bundled upstream and third-party components retain their licenses; their notices are preserved in `LICENSE`, `NOTICE` and `THIRD_PARTY_LICENSES`.