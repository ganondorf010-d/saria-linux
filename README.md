# Saria Linux
<img width="1270" height="786" alt="saria-linux1 0" src="https://github.com/user-attachments/assets/d6c40a60-73a5-474e-ae95-5fa36e105dbc" />

A lightweight, fast Linux distribution based on **Debian 13 (Trixie)** featuring the **LXDE** desktop environment.

## Overview
Saria Linux is designed to be lean, responsive, and easy on system resources—making it ideal for older hardware, virtual machines, or users who want a clean, snappy desktop without unnecessary bloat.

## Specifications
* **Base:** Debian 13 (Trixie)
* **Desktop Environment:** LXDE (Lightweight X11 Desktop Environment)
* **ISO Size:** ~540 MB
* **Target Systems:** Low-resource hardware, older PCs, and lightweight VMs

## Download
Grab the latest `.iso` image from the [Releases](../../releases) page. *(GitHub automatically provides a SHA256 checksum next to the download asset for verification.)*

## Installation & Testing

### Try in a Virtual Machine (QEMU)
```bash
qemu-system-x86_64 -m 2048 -cdrom saria-linux.iso
```

### Install on Physical Hardware
1. Download the `saria-linux` `.iso` file from the **Releases** tab.
2. Write the ISO to a USB drive using Rufus, BalenaEtcher, or `dd`:
   ```bash
   sudo dd if=saria-linux.iso of=/dev/sdX bs=4M status=progress oflag=sync
   ```
   *(Replace `/dev/sdX` with your actual USB drive device—double-check with `lsblk` so you don't overwrite the wrong drive.)*
3. Boot from the USB drive to try or install Saria Linux.

## Disclaimer & License
Saria Linux is an independent, open-source project provided "as-is" without warranty under the **GNU General Public License v3.0 (GPLv3)**. Please test in a virtual machine and back up important files before installing on physical hardware.
## Live Session Login

When booting into the live environment (via VM or USB), use the following credentials at the LightDM login screen:

* **Username:** `user`
* **Password:** `user`

> **Note:** Saria Linux is currently a **Live Session** ISO designed for testing and lightweight portable use. *(If you have a graphical installer like Calamares or a CLI install script included, you can mention it here!)*
