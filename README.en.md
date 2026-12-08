<div align="center">

<img src="https://raw.githubusercontent.com/sniper71/Kitsune/main/branding/logo-96.png" width="96" alt="">

# Kitsune 1.9

**Compartmentalised OSINT workstation — ready-to-import Debian 13 virtual machine**

**[⬇️ Download the image](https://archive.org/details/kitsune-image)** · [Contents](CONTENU.md) (French) · [Changelog](CHANGELOG.md) · [Website and guide](https://sniper71.github.io/Kitsune/) · 🇫🇷 [Français](README.md)

</div>

---

**Kitsune** is a workstation for **OSINT** (open-source intelligence). Every investigation is **compartmentalised**: its own isolated browser, persona, checked VPN exit, log and evidence register. Safeguards prevent the classic mistakes; automated tools collect, file, link and produce the report.

The interface can be switched to English (beta); commands and terminal messages are in French (`enquete` = investigation). The user guide exists in English.

This repository holds the image description and its **signed checksums**. Source code and building from Debian: [**sniper71/Kitsune**](https://github.com/sniper71/Kitsune).

## Requirements

| | Minimum | Recommended |
|---|---|---|
| Software | VirtualBox 7 (or VMware, KVM after conversion) | VirtualBox 7 |
| VM memory | 4 GB | 8 GB (local AI, transcription) |
| Disk | 40 GB free | 60 GB |
| CPU | 2 cores, virtualisation enabled in BIOS | 4 cores |
| Network | a **WireGuard VPN** subscription (Mullvad, Proton, IVPN…) | |

## 1. Download

1. Download **`kitsune-1.9.ova`** (about 4.4 GB): **[archive.org/details/kitsune-image](https://archive.org/details/kitsune-image)** — direct link: [kitsune-1.9.ova](https://archive.org/download/kitsune-image/kitsune-1.9.ova)
   The host often also offers a **torrent** link, more reliable for a large file.
2. From this repository's [latest release](https://github.com/sniper71/Kitsune-image/releases/latest), download `SHA256SUMS`, and if present `SHA256SUMS.asc` and `cle-publique-mainteneur.asc`.

## 2. Verify (essential)

```bash
sha256sum --ignore-missing -c SHA256SUMS          # must print "kitsune-1.9.ova: OK"
gpg --import cle-publique-mainteneur.asc
gpg --verify SHA256SUMS.asc SHA256SUMS            # "Good signature"
```
On Windows: `Get-FileHash kitsune-1.9.ova -Algorithm SHA256` and compare with the line in `SHA256SUMS`.
Official SHA-256 of `kitsune-1.9.ova`: `9c2333485532900d1d41d3727ee31f05bd6298f9e15c844ba16d815b91f705c9`  
Maintainer key fingerprint: **(image non signée : vérifiez au moins SHA256SUMS)** — check it through another channel.

> The image may be hosted outside GitHub, but **its checksums are only published here**: if the downloaded file does not match, do not use it.

## 3. Import

VirtualBox: *File → Import Appliance*, choose the OVA, select **"Generate new MAC addresses for all network adapters"**, then *Import*.
Before starting: shared clipboard and drag-and-drop **disabled**, **no** shared folders, more memory if you can.

## 4. First boot

| | |
|---|---|
| Account | `osint` |
| Password | `osint` — **the assistant forces you to change it** |
| Disk passphrase (asked at boot) | `osint` — the assistant offers to change it: do so, everyone knows it |

The **setup assistant** opens by itself and guides you in 10 minutes: new password, import of your WireGuard VPN (`.conf` file from your provider), kill-switch, update, anonymity check, demo investigation.
Then: the **Kitsune** desktop icon for the interface, **Guide Kitsune** for the manual (English version linked at the top), and **Training** for six guided exercises.

> Tip: once the assistant is done, take a **snapshot** of the VM and restore it between sensitive investigations.

## 5. Updating

- **Tools**: weekly and automatic (only when the VPN is up), or the « Mettre à jour Kitsune » icon.
- **Kitsune itself**: a banner in the interface announces each new version; « Update » installs it from the source repository without a new image (`sudo kitsune-maj kitsune`; roll back: `sudo kitsune-maj retour`).
- **New image**: back up your investigations first (« Backup » card on the home page), import the new image, then restore.

## Security and framework

Kitsune reduces mistakes; it does not make you anonymous on its own. Your VPN provider sees your traffic, a VM does not protect against a compromised host, and a persona can be burnt by its own behaviour. Run a leak test before the first real investigation.
Use it only within a **legitimate and lawful framework**: public information, no intrusion, no interaction with the target, respect for data protection law and privacy. Facial recognition tools and leaked databases are deliberately not included.

## Problem?

Open an issue on the [source repository](https://github.com/sniper71/Kitsune/issues) with the version (`enquete version`) and, for a network problem, the output of `enquete reseau`.
