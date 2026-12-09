# SecureCRT 9.7.4 Download for Windows (x64)

![version](https://img.shields.io/badge/version-9.7.4-00C853) ![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20%7C%20Server-0078D4) ![installer](https://img.shields.io/badge/installer-checksums%20only-informational) ![SHA-256](https://img.shields.io/badge/SHA--256-published-00a86b)

## Introduction

SecureCRT is a commercial terminal emulator for SSH, Telnet, serial and SFTP sessions, with a session manager and scripting built in.

<p align="center">
  <a href="https://www.vandyke.com/download/securecrt/download.html" rel="nofollow">
    <img src="https://img.shields.io/badge/DOWNLOAD-SecureCRT_9.7.4_%C2%B7_SHA256SUMS-00C853?style=for-the-badge&logo=windows&logoColor=white" alt="Download SecureCRT">
  </a>
</p>

| | |
|---|---|
| **Version** | 9.7.4 (build 4010) |
| **OS** | Windows 11, Windows 10, Windows Server 2016+ |
| **License** | Commercial, 30-day trial |
| **Size** | installer served by the manufacturer |
| **SHA-256** | published in the release assets (`SHA256SUMS.txt`) |

The installer itself is delivered through VanDyke's download form, not from this repository. The release here carries the checksum file, so a package obtained from the manufacturer can be verified before it runs.

## Description

The main window is a tabbed terminal. Each tab is a saved session with its own protocol, host, port, credentials reference and emulation settings. Sessions live in a tree that can be grouped by customer, environment or protocol, and the tree syncs across machines through a shared configuration folder.

SSH support covers key exchange, public-key and keyboard-interactive authentication, agent forwarding, port forwarding and jump hosts. Telnet, raw TCP, serial and local shell sessions use the same interface, which is why network engineers keep one client for switches, routers and Linux hosts.

The session manager stores passwords in an encrypted file protected by a master password. Without the master password the file is useless, and there is no recovery path; that is a deliberate design choice rather than a bug.

Scripting runs Python, VBScript or JScript against the active session. A script can log in, run a command, wait for a prompt and write the output to a file. Button bars map scripts to single clicks, which turns repetitive checks into one action.

SFTP opens in a tab next to the terminal and shares the session's credentials. Transfers can be queued, resumed and compared by size and timestamp.

Session data lives under `%APPDATA%\VanDyke\Config` by default. A shared configuration folder can sit on a network share, but the master password protects the file, not the transport; copying it over an unencrypted share exposes the encrypted blob to offline guessing. For teams, the manufacturer's session sync is the safer route.

## Works with

| | |
|---|---|
| OS | Windows 11, Windows 10, Windows Server 2016 and newer |
| Architecture | x64 |
| RAM | 200 MB free |
| Disk | ~150 MB |
| Protocols | SSH2, SSH1, Telnet, RLogin, Serial, raw TCP |
| Extras | Python 3 scripting, SFTP, port forwarding, session sync |

## Install

1. Open the download form on the manufacturer's site and request the Windows x64 package.
2. Save `scrt-x64-bsafe.9.7.4.4010.exe`.
3. Verify the file against `SHA256SUMS.txt` before running it.
4. Run the installer, accept the licence and choose the install folder.
5. Start SecureCRT, enter a licence or continue the 30-day trial, and create the first session.

The trial is fully functional for 30 days. After it ends, the application keeps working in a limited mode until a licence is entered; saved sessions remain readable.

## Silent install

The Windows package is an InstallShield bootstrapper. The unattended form is:

```cmd
scrt-x64-bsafe.9.7.4.4010.exe /s /v"/qn"
```

For distribution through software management, extract the MSI from the package and run it directly:

```cmd
msiexec /i SecureCRT.msi /qn /norestart
```

Licence activation is a separate step. The installer accepts a licence file through the manufacturer's documented deployment properties; without it, the installation starts in trial mode.

## Verify the download

Because the installer comes from the manufacturer, the checksum is the only link between their file and this page:

```powershell
Get-FileHash .\scrt-x64-bsafe.9.7.4.4010.exe -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

The two values must match. The executable is signed by VanDyke Software; `Get-AuthenticodeSignature` confirms the publisher and the signature status. A file that fails either check should not be installed.

## Troubleshooting

**The download form does not return a file.** The form requires a valid email address and may throttle repeated requests. Use a different browser profile or wait before retrying.

**"The licence has expired" after installation.** The 30-day trial counts from first launch, not from download. Enter a licence in Help → Enter Licence Data.

**Sessions disappeared after an update.** The configuration folder moved or the shared config path is unreachable. Check Options → Global Options → Configuration Paths.

**SSH negotiation fails against a new server.** The server offers only algorithms disabled in the session settings. Open Session Options → SSH2 → Key Exchange and enable the required method.

**SFTP transfers stall.** The server limits concurrent channels, or the connection runs through a jump host with a small buffer. Lower the concurrent transfer count in the SFTP tab.

## FAQ

**Is SecureCRT free?** No. It is commercial software with a 30-day trial; a licence is required after that.

**Why is there no installer in this repository?** The manufacturer delivers it through a form. Publishing a mirror would breach the licence, so only the checksum is shared here.

**Can I move sessions between machines?** Yes, through a shared configuration folder or the built-in export.

**Does it support Python scripting?** Yes, Python 3, along with VBScript and JScript.

Download the checksum file, request the installer from the manufacturer, and compare the hash before the first launch.
