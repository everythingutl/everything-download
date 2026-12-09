# Everything 1.4.1.1032 Download for Windows — x64 & x86 Instant File Search

![version](https://img.shields.io/badge/version-1.4.1.1032-00C853) ![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20%7C%20Server-0078D4) ![installer](https://img.shields.io/badge/installer-1.9_MB-informational) ![SHA-256](https://img.shields.io/badge/SHA--256-published-00a86b)

## Introduction

**Everything** is a file and folder search utility for Windows that indexes NTFS volumes directly and returns matches as you type — usually before you finish the word. Unlike Windows Search, it indexes file names only, which is why a 500 000-file drive is searchable in under a second and the whole index weighs a few megabytes.

<p align="center">
  <a href="https://www.voidtools.com/Everything-1.4.1.1032.x64.zip">
    <img src="https://img.shields.io/badge/DOWNLOAD-x64_%C2%B7_1.9_MB-00A86B?style=for-the-badge&logo=windows&logoColor=white" alt="Download Everything x64">
  </a>
  <a href="https://www.voidtools.com/Everything-1.4.1.1032.x86.zip">
    <img src="https://img.shields.io/badge/DOWNLOAD-x86_%C2%B7_1.8_MB-607D8B?style=for-the-badge&logo=windows&logoColor=white" alt="Download Everything x86">
  </a>
</p>

| | |
|---|---|
| **Version** | 1.4.1.1032 (stable) |
| **Architecture** | x64 and x86, separate archives |
| **Package** | `Everything-1.4.1.1032.x64.zip` — 1.9 MB |
| **Package** | `Everything-1.4.1.1032.x86.zip` — 1.8 MB |
| **Platform** | Windows 7 / 8 / 10 / 11, Windows Server 2008 R2+ |
| **License** | Freeware (free for personal and commercial use) |

## Download

| Architecture | File | Size | Link |
|---|---|---|---|
| **64-bit (x64)** — recommended | `Everything-1.4.1.1032.x64.zip` | 1.9 MB | [Download](https://www.voidtools.com/Everything-1.4.1.1032.x64.zip) |
| **32-bit (x86)** — older PCs | `Everything-1.4.1.1032.x86.zip` | 1.8 MB | [Download](https://www.voidtools.com/Everything-1.4.1.1032.x86.zip) |

Both archives are portable: unpack and run `Everything.exe`. No installer, no background service, no registry keys unless you enable them.

## Works with

| | |
|---|---|
| OS | Windows 7 SP1 and newer, Windows Server 2008 R2 and newer |
| Architecture | x86 or x64 |
| RAM | 64 MB minimum, ~1 MB per 1 million indexed files |
| Disk | ~2 MB for the program, index size is proportional to file count |
| File systems | NTFS (full speed), FAT/exFAT/network shares via file lists |
| Administrator rights | Only for installing the service |

## SHA-256 checksums

Always verify the archive before running it — a file that does not match is not the build published here.

```
698DF475EC44E638F66F1B6A32D28FEA613CEC78D3B6310E6ABE53431EEB940C  Everything-1.4.1.1032.x64.zip
156DB5BEB747D69470518A7B9B55AF11EFC4D3285DDB7CC013C0CC13CED5F237  Everything-1.4.1.1032.x86.zip
```

```powershell
Get-FileHash .\Everything-1.4.1.1032.x64.zip -Algorithm SHA256
```

On older systems use `certutil -hashfile <file> SHA256`.

## Install

### Portable (recommended for a quick look)

1. Download the x64 or x86 archive above.
2. Verify the SHA-256.
3. Unpack to any folder — for example `C:\Tools\Everything`.
4. Run `Everything.exe`.

### As a service (index survives reboots, needed for fast start)

```cmd
Everything.exe -install-service
Everything.exe -start-service
```

Remove it later with `Everything.exe -uninstall-service`.

### Silent deployment

```cmd
Everything.exe -install -silent
```

### Command line examples

```cmd
es.exe report_q3                 :: search by name
es.exe -size 100mb..1gb *.iso    :: size range filter
es.exe -path "D:\Backups" *.bak  :: restrict to a folder
```

## Description

Everything reads the NTFS Master File Table (MFT) directly through the USN journal. That is the technical reason it is fast: the file system already keeps a list of every file name, and Everything simply reads it instead of walking directory trees.

The index covers file names and paths, not file contents. For content search everything else in Windows still applies — but for "where is that file called `report_q3_final_v2.xlsx`", Everything answers in milliseconds.

### Who it is for

- System administrators locating logs, dumps and config files across large volumes;
- Developers jumping between project folders without opening an IDE;
- Anyone who has ever waited for the Windows search box to finish "searching".

### Features

| Feature | Details |
|---|---|
| Instant search | Results update on every keystroke, no Enter required |
| NTFS indexing | Reads the MFT/USN journal — no full disk scan on startup |
| Boolean and regex | `AND`, `OR`, `NOT`, wildcards and regular expressions in the search box |
| Advanced filters | Filter by size, date modified, attributes, path |
| Portable mode | Runs from a USB stick, optional service or scheduled task |
| HTTP / FTP / ETP server | Publish the index over the network to other machines |
| Everything Server | Share one index between several PCs |
| File lists | Index network shares and FAT volumes that have no USN journal |
| CLI and SDK | `es.exe` for scripting, Everything SDK for custom tools |
| Multi-language | 30+ interface languages, including Russian |

## FAQ

**Is Everything free for commercial use?**
Yes. The licence covers personal and commercial use without payment.

**Does Everything search inside files?**
No — it indexes names and paths. Content search requires a different tool.

**Why does the index not cover my FAT32 USB drive?**
FAT and exFAT have no USN journal. Add such volumes as a "file list" in Options → Indexes → Folders, or use the Everything Service.

**Can it replace Windows Search?**
For filename lookups, yes — it is dramatically faster. For content indexing and Outlook search, no.

**Is there a portable version?**
The archives published here are the portable build: no installation, no registry writes.

**Does it work on Windows 11?**
Yes, including 24H2. The x64 build is the one to take.

**How much memory does the index use?**
Roughly 1 MB per million files for names; paths add proportionally to their length.

**Can I search network drives?**
Yes, through file lists (Folder indexing) or by running Everything's HTTP/ETP server on the machine that owns the data.

**Does it phone home?**
No telemetry, no update checks by default. The program works fully offline.

## Version history

| Version | Notes |
|---|---|
| **1.4.1.1032** | current stable build published in this repository |
| 1.4.1.x | maintenance line of the 1.4 branch |
| 1.4.0 | introduced the current search syntax and indexer |

## Disclaimer

This repository distributes Windows builds of Everything for offline installation and archive purposes. All product names and trademarks belong to their respective owners.
