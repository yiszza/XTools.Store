[Chinese](README.zh.md) | English

# System Tools

A collection of Windows commands for power control, system settings, diagnostics, and everyday apps. Dangerous actions always ask for confirmation first.

## Quick examples

- `lock` locks the current session.
- `task manager` opens Task Manager.
- `ip` lists the computer name and local IPv4 addresses.
- `sys-summary` shows OS version, uptime, memory, processors, and machine name.
- `restart explorer` asks for confirmation, then restarts File Explorer.

## Safety and confirmations

- `sleep`, `shutdown`, `restart`, `empty-recycle`, and `restart-explorer` require explicit confirmation before running.
- If the confirmation dialog cannot be shown, the action is cancelled instead of running without approval.
- When triggered by a hotkey, the launcher stays visible while the confirmation dialog is open.
- No command registers a default global hotkey; assign shortcuts in XTools if needed.

## Power and session

| Type this | What happens |
| --- | --- |
| `lock`, `lock screen`, or `lock computer` | Locks the current Windows session. |
| `sleep`, `hibernate`, or `suspend` | Confirms, then puts the computer to sleep. |
| `shutdown`, `shut down`, or `power off` | Confirms, then shuts down the computer. |
| `restart`, `reboot`, or `reset` | Confirms, then restarts the computer. |
| `power options`, `powercfg`, `power plan`, or `sleep settings` | Opens Windows Power Options. |
| `open recycle bin`, `recycle bin`, or `trash` | Opens the Recycle Bin in File Explorer. |
| `empty recycle bin`, `recycle`, or `recycle bin` | Confirms, then empties the Recycle Bin. |
| `restart explorer`, `explorer`, or `restart` | Confirms, then restarts `explorer.exe`. |

## Windows settings and tools

| Type this | What happens |
| --- | --- |
| `windows settings`, `settings`, or `system settings` | Opens the Windows Settings app. |
| `settings pages`, `ms-settings`, or `system settings` | Lists common Settings pages such as display, sound, Bluetooth, network, power, apps, and updates. |
| `control panel` or `cpl` | Opens Control Panel. |
| `programs and features`, `appwiz`, or `uninstall programs` | Opens the installed-programs list. |
| `date and time`, `timedate`, `time zone`, or `clock` | Opens date, time, and time-zone settings. |
| `task manager`, `taskmgr`, or `processes` | Opens Task Manager. |
| `services`, `service manager`, or `services.msc` | Opens Services. |
| `device manager`, `devmgmt`, or `hardware` | Opens Device Manager. |
| `environment variables`, `path`, or `env` | Opens the environment variables editor. |
| `registry` or `regedit` | Opens Registry Editor. |
| `event viewer`, `eventvwr`, or `logs` | Opens Event Viewer. |
| `resource monitor` or `resmon` | Opens Resource Monitor. |
| `performance monitor` or `perfmon` | Opens Performance Monitor. |
| `task scheduler`, `taskschd`, or `scheduled tasks` | Opens Task Scheduler. |
| `system configuration`, `msconfig`, or `startup` | Opens System Configuration. |
| `startup folder`, `shell:startup`, or `startup` | Opens the current user's Startup folder. |
| `disk management`, `diskmgmt`, or `partitions` | Opens Disk Management. |
| `disk cleanup` or `cleanmgr` | Opens Disk Cleanup. |
| `temp`, `temporary folder`, or `%temp%` | Opens the current user's temporary folder. |
| `hosts`, `hosts file`, or `dns` | Reveals the system `hosts` file in File Explorer. |
| `network connections`, `ncpa`, or `adapters` | Opens Network Connections. |

## Network and system results

| Type this | What happens |
| --- | --- |
| `flush dns`, `ipconfig /flushdns`, or `dns cache` | Runs `ipconfig /flushdns` and reports the result. |
| `ip`, `ip address`, `local ip`, or `hostname` | Lists the computer name and local IPv4 addresses; selecting a result copies it. |
| `mac`, `mac address`, or `physical address` | Lists MAC addresses of active adapters; selecting a result copies it. |
| `disk space`, `drives`, `free space`, or `storage` | Lists used, total, and free space for ready drives; selecting a result opens that drive. |
| `system summary`, `uptime`, `memory`, `system info`, or `system version` | Shows OS version, uptime, physical memory, processors, and machine name; selecting a result copies it. |

## App launchers

| Type this | What happens |
| --- | --- |
| `system information`, `msinfo32`, or `msinfo` | Opens System Information. |
| `dxdiag`, `directx`, or `gpu info` | Opens DirectX Diagnostic Tool. |
| `cmd` or `command prompt` | Opens Command Prompt in the user profile folder. |
| `powershell` or `pwsh` | Opens PowerShell in the user profile folder. |
| `terminal` or `windows terminal` | Opens Windows Terminal when installed. |
| `notepad` or `text editor` | Opens Notepad. |
| `calculator` or `calc` | Opens Calculator. |
| `screenshot`, `snip`, or `snipping` | Opens the Windows Snipping Tool. |
| `volume mixer`, `volume`, or `audio mixer` | Opens the per-application volume mixer. |

## Privacy and data

- All commands run locally on this Windows computer and do not write plugin data.
- System information commands read the requested settings or status and show results in XTools.
- Power, restart, recycle-bin, and Explorer actions only run after confirmation.

## Notes

- Windows Terminal must already be installed for the `terminal` command.
- `flush dns` reports the command output; permission failures are shown in the result.
- Commands open the standard Windows tools and settings; changes made there follow the normal Windows permissions and prompts.
