# Omarchy in the browser: hardware stream layer (design doc)

Status: **proposal, not implemented.** This document describes a host-side layer that runs an
Omarchy OS virtual machine on a Windows PC and streams its display into the SkyNet app in the
browser. Nothing in this document has been installed or verified yet. Items marked **TBD** need a
decision or a measurement before implementation.

## 1. Goal

- The host PC keeps running Windows as normal.
- A Linux VM running [Omarchy](https://github.com/omacom-io/omarchy-iso) (Arch Linux with the
  Hyprland desktop) runs on the same hardware, using hardware virtualization.
- The SkyNet app (`npm run dev`, Vite on `localhost`) opens a route that shows the Omarchy
  desktop and accepts keyboard and mouse input from the browser.
- The stream stays on the host. Nothing is exposed to the network unless explicitly configured.

Non-goals for the first version:

- Running Omarchy on Docker Desktop or WSL2 (see section 5 for why).
- Remote access from other devices, GPU passthrough, audio, and clipboard sync.
- Production hosting. A deployed app needs a separate, authenticated design (see section 9).

## 2. Host facts (measured on the target PC)

Measured with PowerShell on the target machine. Re-measure before implementation.

| Item | Value | Implication |
| --- | --- | --- |
| CPU | AMD Ryzen 5 4600H (6 cores / 12 threads) | Hardware virtualization is available. Enough cores for 2 to 4 vCPUs. |
| Virtualization firmware | Enabled | AMD-V / SVM is on. |
| SLAT (`SecondLevelAddressTranslationExtensions`) | Reported `False` | Reported by WMI while another hypervisor may already be active. Confirm with `systeminfo` or the Hyper-V requirements check before relying on it. |
| RAM | 7.4 GB total | **Tight.** Omarchy is commonly recommended at about 8 GB. A VM would take several GB from Windows. |
| Free disk | 20.4 GB free on C: (217 GB used) | **Too small** for a comfortable Omarchy install. |
| GPU | AMD Radeon (integrated, 512 MB) and NVIDIA GeForce GTX 1650 (4 GB) | No GPU passthrough planned. Hyprland will use software rendering in the VM. |
| Elevation | Session not elevated | Windows features and some installs need an admin PowerShell. |
| QEMU | Not installed | Needs install (section 6). |
| WSL | Present, no distro listed | Not used by this design. |
| Docker | Not installed | Not used by this design. |

### Sources for Omarchy requirements

These are third-party figures. The Omarchy project does not publish an official minimum:

- [Omarchy ISO repository](https://github.com/omacom-io/omarchy-iso). The ISO is the supported install path.
- [Install walkthrough (computingforgeeks)](https://computingforgeeks.com/install-omarchy-arch-hyprland-linux/).
- [Omarchy 2.0 install notes (akitaonrails)](https://akitaonrails.com/en/2025/09/12/omarchy-2-0-install-with-the-omarchy-iso/).

Reported figures: about 8 GB RAM recommended, disk estimates from 10 GB free to a whole 60 GB disk
depending on the source, and UEFI boot required (no legacy BIOS). Full-disk encryption is enabled by
default in some installs.

**Conclusion:** the target VM should use **at least 8 GB RAM and 60 GB disk** for a reliable install.
With the current PC, that means either freeing storage on another drive or accepting a degraded
experience (see section 10).

## 3. Architecture

```
+--------------------------------- Windows host ----------------------------------+
|                                                                                 |
|  Browser (SkyNet app, Vite dev server on localhost)                             |
|     |  iframe  http://127.0.0.1:<viewer-port>/   (noVNC client)                 |
|     v                                                                           |
|  Host stream service (Node, scripts/omarchy-host.mjs)  <- TBD, see section 7    |
|     |  WebSocket  <->  VNC (RFB) on 127.0.0.1:<vnc-port>                        |
|     |  starts / stops / reports status                                           |
|     v                                                                           |
|  QEMU/KVM-style VM (qemu-system-x86_64, accelerator WHPX)                        |
|     - UEFI firmware (OVMF)                                                      |
|     - Omarchy installed on a virtual disk (.qcow2 or .vhdx) on a chosen drive   |
|     - virtio-net on NAT, no bridged adapter                                     |
|     - virtio-gpu or VGA display -> VNC                                          |
|                                                                                 |
+---------------------------------------------------------------------------------+
```

### Layers

1. **Hardware layer.** The VM uses the CPU's virtualization extensions through a hypervisor:
   Windows Hypervisor Platform (WHPX) with QEMU, or Hyper-V directly.
2. **VM layer.** A UEFI VM with Omarchy on a virtual disk. The disk is a file, so the host disk is
   never repartitioned.
3. **Stream layer.** The VM display is exposed as a VNC server bound to loopback. A WebSocket bridge
   (for example `websockify`, or a small Node proxy) converts it for the browser. noVNC renders the
   desktop in the page.
4. **App layer.** A route in the SkyNet app (for example `#/omarchy`) embeds the noVNC page and shows
   status: stopped, booting, running, or error.

## 4. Options considered

| Option | How it works | Pros | Cons | Fit here |
| --- | --- | --- | --- | --- |
| **A. QEMU + WHPX + noVNC** | QEMU on Windows with the Windows Hypervisor Platform, VNC to a websocket bridge | Full Omarchy desktop, no Linux host needed, scriptable | QEMU on Windows needs setup; graphics are software-rendered | **Recommended** |
| **B. Hyper-V VM + RDP/noVNC** | Hyper-V VM, connect via enhanced session or a bridge | Native Windows hypervisor, good stability | Hyper-V is not available on Windows Home; needs Pro/Enterprise or a workaround | Depends on edition |
| **C. WSL2 / Docker container** | Arch in WSL2 or a container, terminal stream via ttyd | Easiest, reuses the existing `ttyd` pattern | No Omarchy desktop, no real OS install | Fallback only |
| **D. Browser-only emulator (v86)** | x86 emulator in WebAssembly, no host hardware | No install, runs in the browser | Far too slow for a Hyprland desktop | Not suitable |

The current PC is **Windows 11 Home**. Hyper-V is available only on Pro and Enterprise editions, so
option B depends on the edition. Option A works on Home with WHPX. **TBD:** confirm the Windows edition
and whether WHPX is available before implementing.

## 5. Why not Docker or WSL2 for the desktop

- Omarchy is a full OS with its own bootloader, kernel, and Hyprland compositor. A container shares
  the host kernel and cannot boot Omarchy.
- WSL2 runs a Linux kernel, but it is not a full system install and its display support is for
  individual apps, not a full Wayland desktop.
- The existing `docker-compose.terminal.yml` mounts the host root filesystem. That pattern must not be
  reused for a desktop, because it would give the VM access to the host.

## 6. Prerequisites (host install checklist)

These steps need an **elevated (admin)** PowerShell or a Windows setting change. Nothing has been
run yet.

1. **Confirm the Windows edition and virtualization status.**
   - `systeminfo` shows "Hyper-V Requirements" and the edition.
   - Virtualization must be enabled in BIOS/UEFI (AMD SVM), which it already is.
2. **Enable Windows Hypervisor Platform** (admin):
   `Enable-WindowsOptionalFeature -Online -FeatureName HypervisorPlatform -All`, then reboot.
3. **Install QEMU for Windows** (for example `winget install --id SoftwareFreedomConservancy.QEMU`).
   Confirm `qemu-system-x86_64 --version` and `qemu-system-x86_64 -accel help` lists `whpx`.
4. **Install noVNC** or a websockify bridge. Prefer a pinned npm package in the project, not a global
   install.
5. **Download the Omarchy ISO** from the [official repository](https://github.com/omacom-io/omarchy-iso)
   or its release page, and verify its checksum against the published value before use.
6. **Create the virtual disk** on a drive with enough space (see section 10), for example
   `qemu-img create -f qcow2 omarchy.qcow2 60G`.
7. **Boot the ISO once** in the VM to install Omarchy onto the virtual disk. This is an ordinary
   install inside the VM; it does not touch the host disk.

## 7. Planned components (not yet written)

| Path | Purpose |
| --- | --- |
| `scripts/omarchy-host.mjs` | Host stream service. Starts and stops QEMU, starts the WebSocket bridge, reports status over HTTP on `127.0.0.1`. |
| `config/omarchy.config.json` | VM settings: RAM, vCPU count, disk path, ISO path, display size, ports. Nothing secret. |
| `src/components/OmarchyView.jsx` | App route that embeds the noVNC viewer and shows status. |
| `docs/OMARCHY_STREAM.md` | This document. |
| `package.json` script | `omarchy:up` / `omarchy:down`, matching the existing `terminal:up` / `terminal:down` pattern. |

### Host service behavior

- Bind every port to `127.0.0.1`. Reject connections from other interfaces.
- Refuse to start if the disk image or ISO path is missing, or the free space on the target drive is
  below a configured threshold.
- Start QEMU with: `-accel whpx`, `-m <RAM>`, `-smp <vCPUs>`, UEFI firmware, the virtual disk,
  `-vnc 127.0.0.1:<display>`, a NAT network device, and no host device passthrough.
- Stop cleanly: send an ACPI shutdown to the guest first, then terminate QEMU after a timeout.
- Log to a file under the project, with no host paths or user names in the logs that get
  committed.

### App behavior

- The route shows one of: not installed, stopped, booting, running, error.
- The iframe loads only from `127.0.0.1` and the configured viewer port.
- No credentials are stored in the browser. The VM has its own user account set during install.

## 8. Configuration (proposed defaults)

| Setting | Default | Notes |
| --- | --- | --- |
| RAM | 8 GB | Reduce to 4 GB only as a degraded fallback (section 10). |
| vCPUs | 4 | Leaves 8 threads for Windows. |
| Disk | 60 GB qcow2, dynamic | Must sit on a drive with room to spare. **TBD** which drive. |
| Display | 1600x900 | Matches a typical laptop panel. |
| VNC display | `127.0.0.1:5901` | Loopback only. |
| Viewer port | `127.0.0.1:6080` | Websocket bridge for noVNC. |
| Network | QEMU user-mode NAT | Outbound only. No bridge, no inbound ports. |

## 9. Security

- **Loopback only.** Every listening port binds to `127.0.0.1`. Nothing is published to the LAN.
- **No host mounts.** The VM gets only its own virtual disk and the ISO. The host file system is not
  shared.
- **No Docker socket, no host passthrough** (USB, GPU, or disks).
- **Secrets stay out of the repo.** Any VM password is set in the VM at install time and never written
  to `config/` or to git.
- **Verify the ISO checksum** before booting it.
- **Local development only.** A deployed version needs a separate, reviewed design: an authenticated
  gateway, TLS, per-user VMs, and resource limits. That is out of scope here.
- **Isolation is limited.** QEMU is a full emulator with a large attack surface. Treat the VM as a
  development environment, not a security boundary for untrusted code.

## 10. Hardware limits and risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| 7.4 GB host RAM | An 8 GB VM leaves Windows with too little memory and may swap heavily. | Use 4 to 6 GB for the VM, or add RAM. Close other apps during use. |
| 20 GB free on C: | Not enough for a 60 GB disk. | Store the disk on another drive, or free space on C:. |
| No GPU acceleration in the guest | Hyprland runs slowly on software rendering. | Use a lighter desktop or Omarchy's minimal setup for testing. Accept lower frame rates. |
| WHPX support on Windows Home | Must be verified. | Confirm before implementation (section 6, step 2). |
| Non-elevated session | Cannot enable features or install QEMU. | Run the steps in an admin PowerShell. |
| Omarchy requirements are third-party figures | The true minimums may differ. | Check the official docs on omarchy.org and test the install. |
| Browser latency over VNC | Input lag is noticeable. | Keep the stream on loopback, lower the resolution, and tune the encoding. |

## 11. Verification plan (for implementation)

Each step must be checked before the next one starts:

1. `systeminfo` shows the hypervisor requirements and the edition.
2. `qemu-system-x86_64 -accel help` lists `whpx`.
3. A small test VM (Alpine or a tiny Linux ISO) boots under QEMU with WHPX and shows output over VNC.
4. The websocket bridge connects noVNC to that test VM from the browser, on loopback only.
5. Omarchy installs onto the virtual disk and boots.
6. The app route shows the Omarchy desktop, and the start and stop controls work.
7. Stop, restart, and a cold boot all preserve the installed disk.

## 12. Open questions

- **Windows edition:** Home or Pro? This decides whether Hyper-V is available. (TBD)
- **Disk location:** which drive has at least 60 GB free for the VM? (TBD)
- **RAM budget:** is a 4 GB VM acceptable for a first test, or should the RAM be upgraded? (TBD)
- **Access:** local only, or also from other devices on the same network? The default here is local only.
- **Omarchy version:** which release to target. The ISO repository lists releases; pin one after checking
  the notes. (TBD)

## 13. References

- [Omarchy ISO repository](https://github.com/omacom-io/omarchy-iso)
- [Install walkthrough (computingforgeeks)](https://computingforgeeks.com/install-omarchy-arch-hyprland-linux/)
- [Omarchy 2.0 install with the ISO (akitaonrails)](https://akitaonrails.com/en/2025/09/12/omarchy-2-0-install-with-the-omarchy-iso/)
- Existing terminal design for comparison: `docs/TERMINAL.md`
