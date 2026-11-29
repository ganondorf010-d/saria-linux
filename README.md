> **⏸️ Project Status: On Hiatus (November 2026)**
> Saria Linux is temporarily paused while I take a break from active development. This repository is archived in read-only mode, and I plan to return around **late 2027**. All releases and source files remain available for download below.

---

## Latest Release: Saria Linux 1.4

You can download the ISO, checksums, copyrights, and complete source code from the [Releases](../../releases/latest) page.

### Verify the ISO Checksum
After downloading `saria-linux-1.4.iso` and `saria-linux-1.4.iso.sha256`, verify the integrity of the image:
```bash
sha256sum -c saria-linux-1.4.iso.sha256
```

### Reassemble the Complete Source Archive (GPLv3)
In accordance with the GNU General Public License (GPLv3), the complete corresponding source code and copyright notices for Saria Linux 1.4 are provided in the release assets. Because the source archive is split into two parts, combine them before extracting:
```bash
cat saria-linux-1.4-source.tar.part1 saria-linux-1.4-source.tar.part2 > saria-linux-1.4-source.tar
tar -xvf saria-linux-1.4-source.tar
```

# Saria Linux

| Desktop & Offline Installer (`v1.3`) | LightDM Login Screen |
| :---: | :---: |
| <img width="440" alt="Saria Linux v1.3 Desktop & Installer" src="https://github.com/user-attachments/assets/a742deed-7c80-4cd4-b936-18611dfc3e07" /> | <img width="440" alt="Saria Linux v1.3 Login Screen" src="https://github.com/user-attachments/assets/9b5a4857-3b9c-4ee5-8acf-d11443966c67" /> |

A lightweight Linux distribution based on **Debian 13 (Trixie)** with **LXDE**.

## Specifications
- **Base:** Debian 13 (Trixie)
- **Desktop Environment:** LXDE
- **ISO Size:** 640 MB (fits on a 700 MB CD-R)
- **Installer:** Offline `dialog` installer (BIOS/UEFI)
- **Target Systems:** Legacy CD-booting hardware, low-resource PCs, and lightweight VMs

## Live Session & Hard Drive Installation
Log in at the LightDM screen using:
- **Username:** `user` | **Password:** `user`

To install permanently, double-click **Install Saria Linux** on the desktop or run `sudo saria-install` in LXTerminal.

## System Requirements

| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| **Architecture** | 64-bit x86 (`amd64`) | 64-bit x86 (`amd64`) |
| **CPU / RAM** | 1 GHz / 512 MB | Dual-core / 1 GB – 2 GB+ |
| **Storage / Boot** | 4 GB space / 700 MB CD-R | 10 GB+ space / USB drive |

## Disclaimer & License
Released under the **GNU General Public License v3.0 (GPLv3)**. Test in a virtual machine and back up important data before installing on physical hardware.

## Download & Booting
Download the latest `.iso` from the [Releases](https://github.com/ganondorf010-d/saria-linux/releases) page and consult standard documentation for QEMU or `dd` flashing commands.
