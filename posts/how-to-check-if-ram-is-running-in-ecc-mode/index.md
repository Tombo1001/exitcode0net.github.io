# How to Check if RAM Is Running in ECC Mode on Windows and Linux

> Check if your RAM is running in ECC mode with one command: dmidecode on Linux, or PowerShell on Windows 11, where the old wmic command has been removed.

Source: https://exitcode0.net/posts/how-to-check-if-ram-is-running-in-ecc-mode/
Author: Tom Cocking (https://tomcocking.com)
Published: 2020-05-30
Updated: 2026-12-31
Tags: ecc-ram, dmidecode, linux, windows, windows-11, powershell, wmic


> **Updated December 2026:** The Windows half of this post used `wmic`, which Microsoft has removed from Windows 11. I replaced it with PowerShell and tested it on two Windows 11 26H2 PCs. I also reran the Linux command on two Proxmox hosts. None of the four has ECC memory, so the ECC results below come from the documentation and not from my own machines.

Error Correcting Code (ECC) RAM detects and fixes small memory errors before they corrupt your data. It isn't always obvious whether it's switched on, because ECC sticks can run without error correction if the CPU or motherboard doesn't support it.

One command will tell you what the system reports:

- **Linux:** `sudo dmidecode -t memory | grep "Error Correction"`
- **Windows:** `(Get-CimInstance Win32_PhysicalMemoryArray).MemoryErrorCorrection` in PowerShell

If you use virtual machines, run it on the **host**. A VM only sees the memory its hypervisor describes to it.

## Linux – Check if ECC Mode is enabled

Open a terminal and run:

```bash
sudo dmidecode -t memory | grep -E "Error Correction|Total Width|Data Width"
```

This is one of my Proxmox hosts, with four ordinary DDR4 sticks:

```text
Error Correction Type: None
Total Width: 64 bits
Data Width: 64 bits
```

The two width lines repeat for each stick. With ECC running, the first line names the type instead:

```text
Error Correction Type: Multi-bit ECC
```

The widths are a useful second check. ECC needs somewhere to keep its check bits, so an ECC stick has a total width larger than its data width. On DDR4 that's usually 72 bits against 64.

Red Hat has a good guide to [what else dmidecode can tell you](https://www.redhat.com/sysadmin/linux-tools-dmidecode).

## Windows – Check if ECC Mode is enabled

Open PowerShell and run:

```powershell
(Get-CimInstance Win32_PhysicalMemoryArray).MemoryErrorCorrection
```

It returns a number:

| Value | Meaning |
|---|---|
| 0 | Reserved |
| 1 | Other |
| 2 | Unknown |
| **3** | **None, so no ECC** |
| 4 | Parity |
| **5** | **Single-bit ECC** |
| **6** | **Multi-bit ECC** |
| 7 | CRC |

Those are [Microsoft's definitions](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-physicalmemoryarray). Both of my Windows PCs returned **3**, which is what I expected from a small office desktop and a laptop.

To compare the widths, as on Linux:

```powershell
Get-CimInstance Win32_PhysicalMemory | Format-Table DeviceLocator, DataWidth, TotalWidth
```

![Command Prompt on Windows 11 showing a memory error correction value of 3, and two memory sticks with a data width and total width of 64](https://exitcode0.net/images/how-to-check-if-ram-is-running-in-ecc-mode-windows.jpg)

Matching numbers mean there are no check bits. My ARM64 laptop shows 16 and 16, so compare the two values with each other and don't look for 72.

### The old WMIC command

The 2020 version of this post used this, and it still works where WMIC is installed:

```bat
wmic memphysical get memoryerrorcorrection
```

The numbers mean the same thing. On current Windows 11 you'll get **'wmic' is not recognized as an internal or external command**. I've written up [why WMIC has gone and what to use instead](https://exitcode0.net/posts/adding-wmic-command-to-the-windows-path/).

## It says none, but I bought ECC RAM

Work through these in order:

1. **Check the motherboard and CPU both support ECC.** Some boards accept ECC sticks and run them as ordinary memory.
2. **Look for an ECC setting in the UEFI.** It may be off, or set to auto.
3. **Check the type.** Registered (RDIMM) and unbuffered (UDIMM) ECC sticks aren't interchangeable.
4. **Watch for "on-die ECC" on DDR5.** All DDR5 has it. It fixes errors inside the memory chip, and it isn't the same as the ECC this post is checking for.

Both commands read what the firmware reports. If you're relying on ECC for a server, check the board maker's documentation as well.

## Or just hand this page to your agent

```text
Read https://exitcode0.net/posts/how-to-check-if-ram-is-running-in-ecc-mode/ and tell me whether this machine's memory is running in ECC mode. First check whether this is a virtual machine, and stop and tell me if it is. Show me the error correction type and the data and total widths, then explain what they mean. Only read information. Ask me before using sudo, and don't change any firmware settings.
```

The page gives the agent the commands and what each value means. Only you know which RAM you paid for.

If it comes back as 3 and you never bought ECC, nothing's wrong. That's most PCs, including all four I checked.

Enjoy. ✌️


---
Markdown version of https://exitcode0.net/posts/how-to-check-if-ram-is-running-in-ecc-mode/ for agents and readers who prefer plain text. The HTML page has the comments, cover image and related posts.
