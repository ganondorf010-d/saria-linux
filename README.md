# Saria Linux

A lightweight, fast Linux distribution based on **Debian 13 (Trixie)** featuring the **LXDE** desktop environment.

## Overview
Saria Linux is designed to be lean, responsive, and easy on system resources—making it ideal for older hardware, virtual machines, or users who want a clean, snappy desktop without unnecessary bloat.

## Specifications
* **Base:** Debian 13 (Trixie)
* **Desktop Environment:** LXDE (Lightweight X11 Desktop Environment)
* **ISO Size:** ~540 MB
* **Target Systems:** Low-resource hardware, older PCs, and lightweight VMs

## Download
Grab the latest `.iso` image from the [Releases](../../releases) page.

## Installation
1. Download the `saria-linux` `.iso` file from the **Releases** tab.
2. Write the ISO to a USB drive using **Rufus**, **BalenaEtcher**, or `dd`:
   ```bash
   sudo dd if=saria-linux.iso of=/dev/sdX bs=4M status=progress
   ```
   *(Replace `/dev/sdX` with your actual USB drive letter).*
3. Boot from the USB drive to try or install Saria Linux.
