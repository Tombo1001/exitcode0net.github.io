# How to Fix 'wmic is not recognized' on Windows 11 and Windows 10

> 'wmic' is not recognized on Windows 11? Microsoft removed it in 2026, so a PATH fix won't help. Tested PowerShell replacements, plus the Windows 10 PATH fix.

Source: https://exitcode0.net/posts/adding-wmic-command-to-the-windows-path/
Author: Tom Cocking (https://tomcocking.com)
Published: 2020-05-30
Updated: 2026-12-31
Tags: wmic, windows-11, windows-10, powershell, path-variables, windows


> **Updated December 2026:** I wrote this in 2020 for Windows 10, when adding a folder to PATH fixed it. Microsoft has since removed WMIC from Windows 11, so I retested everything on two Windows 11 26H2 PCs (build 26300.10251, one Intel and one ARM64) and rewrote the post around what works now. The original PATH fix is still here for Windows 10. I haven't retested that part on a Windows 10 machine.

**'wmic' is not recognized as an internal or external command** has two causes, and they need different fixes:

- **Windows 11:** `wmic.exe` has been removed. Changing PATH does nothing. [Use PowerShell instead](#what-to-use-instead-of-wmic).
- **Windows 10:** WMIC is probably still there and Windows can't find it. [Add its folder to PATH](#adding-wbem-to-the-windows-path).

## Check which problem you have

Open Command Prompt and look for the file itself:

```bat
dir /b C:\Windows\System32\wbem\wmic.exe
```

If it prints `WMIC.exe`, you have a PATH problem. If it says `File Not Found`, WMIC isn't on the machine. This is one of my Windows 11 PCs:

![Command Prompt on Windows 11 showing wmic is not recognized, where wmic finding nothing, and File Not Found for wmic.exe](https://exitcode0.net/images/adding-wmic-command-to-the-windows-path-not-recognized.jpg)

Both PCs already had the right folder in PATH. There was nothing in it to run:

![The Windows Edit environment variable window with C:\Windows\System32\Wbem highlighted in the list](https://exitcode0.net/images/adding-wmic-command-to-the-windows-path-wbem.jpg)

## Why WMIC has gone from Windows 11

Microsoft has been winding it down for years. The dates that explain most of the conflicting advice online, all from [Microsoft's removal notice](https://support.microsoft.com/kb/5067470):

| When | What changed |
|---|---|
| 2022 | Optional feature in Windows 11 22H2, installed by default |
| 2024 | Off by default in 23H2 and 24H2, but you could add it back |
| 2025 | Upgrading to 25H2 removed it, but you could add it back |
| August 2026 | Removed from 24H2 and 25H2, and no longer offered as an optional feature |
| September 2026 | Removed from 26H1 |

So any guide telling you to install WMIC from **Optional features**, or with `DISM /Add-Capability`, is out of date for current Windows 11.

> **Note:** Don't trust the feature status either. On one of my PCs, `Get-WindowsCapability -Online -Name WMIC*` still says `Installed`, and `wmic.exe` isn't there. Check for the file.

WMI, the part of Windows that WMIC was asking, hasn't gone anywhere. PowerShell can ask it the same questions.

## What to use instead of WMIC

Open PowerShell and use `Get-CimInstance`. I ran each of these on both PCs, in Windows PowerShell 5.1 and PowerShell 7.7:

| Old command | PowerShell |
|---|---|
| `wmic os get caption,version` | `Get-CimInstance Win32_OperatingSystem \| Select-Object Caption, Version` |
| `wmic os get lastbootuptime` | `(Get-CimInstance Win32_OperatingSystem).LastBootUpTime` |
| `wmic bios get serialnumber` | `(Get-CimInstance Win32_BIOS).SerialNumber` |
| `wmic csproduct get uuid` | `(Get-CimInstance Win32_ComputerSystemProduct).UUID` |
| `wmic computersystem get model` | `(Get-CimInstance Win32_ComputerSystem).Model` |
| `wmic baseboard get product` | `(Get-CimInstance Win32_BaseBoard).Product` |
| `wmic cpu get name` | `(Get-CimInstance Win32_Processor).Name` |
| `wmic memorychip get capacity,speed` | `Get-CimInstance Win32_PhysicalMemory \| Select-Object Capacity, Speed` |
| `wmic memphysical get memoryerrorcorrection` | `(Get-CimInstance Win32_PhysicalMemoryArray).MemoryErrorCorrection` |
| `wmic diskdrive get model,status` | `Get-CimInstance Win32_DiskDrive \| Select-Object Model, Status` |
| `wmic logicaldisk get deviceid,freespace` | `Get-CimInstance Win32_LogicalDisk \| Select-Object DeviceID, FreeSpace` |
| `wmic process get processid,commandline` | `Get-CimInstance Win32_Process \| Select-Object ProcessId, CommandLine` |
| `wmic service get name,startmode` | `Get-CimInstance Win32_Service \| Select-Object Name, StartMode` |
| `wmic qfe get hotfixid` | `Get-HotFix \| Select-Object HotFixID` |

The memory error correction one is for [checking whether your RAM is running in ECC mode](https://exitcode0.net/posts/how-to-check-if-ram-is-running-in-ecc-mode/). The numbers mean the same as they did in WMIC.

For anything not listed, `wmic path Win32_Something get Name` becomes `Get-CimInstance Win32_Something | Select-Object Name`. The class name stays the same.

To filter, use `-Filter`:

```powershell
Get-CimInstance Win32_Process -Filter "Name='svchost.exe'" | Select-Object ProcessId, CommandLine
```

### Listing installed programs

`wmic product get name` was slow and only listed programs installed with Windows Installer. Read the uninstall list from the registry instead:

```powershell
Get-ItemProperty "HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*",
  "HKLM:\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*" |
  Where-Object DisplayName |
  Sort-Object DisplayName |
  Select-Object DisplayName, DisplayVersion
```

That misses Microsoft Store apps and anything installed just for one user.

## Fixing a batch file that calls WMIC

You don't have to rewrite the whole script. Call PowerShell for the one value you need. This gets the PC's model into a variable:

```bat
@echo off
for /f "delims=" %%i in ('powershell -NoProfile -Command "(Get-CimInstance Win32_ComputerSystem).Model"') do set MODEL=%%i
echo %MODEL%
```

Plenty of old scripts used `wmic os get localdatetime` to put a date in a filename. This does the same job:

```bat
for /f %%i in ('powershell -NoProfile -Command "Get-Date -Format yyyyMMdd-HHmmss"') do set STAMP=%%i
echo %STAMP%
```

On my PC that printed `20261231-160325`. The double `%%` is for batch files. Use a single `%` if you're typing it at the prompt.

If your script needs admin rights as well, I have a post on [triggering a UAC prompt from a batch file](https://exitcode0.net/posts/how-to-invoke-uac-in-a-windows-batch-script/).

## When it's somebody else's program that needs WMIC

Look for an update first. If you came here from Easy2Boot, [its FAQ](https://easy2boot.xyz/faq/) says the batch files stopped needing WMIC in November 2026, so download the latest version.

If there's no update, Microsoft offers a temporary WMIC download under "Temporary mitigation guidance" in [the same notice](https://support.microsoft.com/kb/5067470). It also says the package is "not a secure, long-term solution". I haven't installed it. Don't grab `wmic.exe` from a random download site.

## Adding WBEM to the Windows path

This is the original 2020 fix, for when `wmic.exe` exists and Windows can't find it. I hit it on a fresh install of Windows 10 1909 on my trusty old ThinkPad. You'll need admin rights.

1. Search the Start menu for **View advanced system settings** and open it.
2. On the **Advanced** tab, select **Environment Variables**.
3. Under **System variables**, select **Path**, then **Edit**.
4. Select **New** and add this line:

   ```text
   C:\Windows\System32\wbem
   ```

5. Select **OK** on all three windows.
6. Close Command Prompt and open a new one. A window that was already open keeps the old PATH.
7. Test it:

   ```bat
   wmic os get caption
   ```

The 2020 version of this post told you to reboot. A new Command Prompt window is normally enough. If another program still can't find WMIC, restart that program.

Windows 10 has been [out of support since October 2025](https://exitcode0.net/posts/how-to-force-the-windows-11-upgrade/), and WMIC won't survive the upgrade to Windows 11. If you have scripts that rely on it, change them now.

## Six years of the same error

In 2020 I fixed this once and moved on. When I came back to check the post, both my PCs had the folder in PATH and neither had the program. The PowerShell versions take longer to type, but they work on both.

## Or just hand this page to your agent

If you have a folder of old scripts to fix, paste this into your coding agent:

```text
Read https://exitcode0.net/posts/adding-wmic-command-to-the-windows-path/ and find every script in this folder that calls wmic. List each file, the line and the replacement you'd use, and wait for me to agree before you edit anything. Test each replacement on its own first and show me its output. Ask me before running any command that starts, stops or changes something, and don't install the temporary WMIC package.
```

The page gives the agent the replacements and the batch file pattern. Only you know which scripts still matter and what other programs expect their output to look like.

Start with the scheduled ones. They're the scripts that fail without anybody seeing the error.

Enjoy. ✌️


---
Markdown version of https://exitcode0.net/posts/adding-wmic-command-to-the-windows-path/ for agents and readers who prefer plain text. The HTML page has the comments, cover image and related posts.
