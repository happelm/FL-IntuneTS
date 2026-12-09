# Labfiles

| File | Exercise | Purpose |
|---|---|---|
| `Autoenroll.ps1` | 0.1 | Fallback when MDM auto-enrollment did not run: sets the Intune enrollment URLs and enrolls the device as corporate device |
| `cmtrace.intunewin` | 5.1 | Win32 app `flaneX-CMTrace`, ready to upload: contains `cmtrace.exe`, `CmtraceInstall.ps1` and `CmtraceRemove.ps1` |
| `CmtraceInstall.ps1`, `CmtraceRemove.ps1` | 5.1 | Install and uninstall script inside `cmtrace.intunewin`, for reference (script by Jorgen, CCMexec.com) |
| `Detect-ReinstallCMTrace.ps1`, `Remediate-ReinstallCMTrace.ps1` | 6.2 | Remediation `flaneX-Reinstall-CMTrace`, run on demand: removes the detection file of `flaneX-CMTrace` and lets the IME reinstall it |
| `Demos\ConfigureSCP.ps1` | Demos | Service connection point for Microsoft Entra hybrid join (demo: Hybrid join and Microsoft Entra Kerberos) |
| `Demos\Set-KeyboardUS.ps1` | Demos | English (US) keyboard on CL1/CL2 for the remote lab: current user, welcome screen, system accounts, new users and every user at sign-in |
| `createtestfolder.ps1` | 6.1 | Platform script `flaneX-Folder`: creates `C:\TestFolder` |
| `Detect-LabKey.ps1`, `Remediate-LabKey.ps1` | 6.1 | Remediation `flaneX-Reg`: replace `flaneX` in the registry key `HKLM\SOFTWARE\flaneX\Lab` with your user name (for example `flane3`) before you upload |
| `Toolbox\Get-IntunePolicyAssignmentsByGroup.ps1` | 12.1, 16.2 | Read-only: every Intune object that reaches a group, a device (`-DeviceName`) or a user (`-UserPrincipalName`) |
| `Toolbox\Find-UnassignedIntuneObjects.ps1` | 12.1 | Read-only: Intune objects without assignment, with exclusions only or with deleted groups only |
| `Toolbox\Export-IntuneReport.ps1`, `Toolbox\ReportPresets.json` | 13.2, 15.1 | Exports an Intune report through the Graph exportJobs API as CSV; presets for compliance, compliance trend, remediation results and app install status |
| `Toolbox\DataWarehouse\ComplianceTrend.pq`, `Toolbox\DataWarehouse\Devices.pq` | 15.1 | Power Query for Excel: compliance trend per day and device list with last sync from the Intune Data Warehouse OData feed |
| `Toolbox\Rename-IntunePolicies.ps1` | 13.1 | Bulk rename of Intune objects by prefix or regular expression, with `-WhatIf`, a CSV log and undo (`-UndoCsv`). Always filter by your own prefix |
| `Toolbox\Win32Pipeline\New-IntuneWin32AppFromFolder.ps1`, `Toolbox\Win32Pipeline\Samples\` | 13.2 | Turns an app folder with `app.json` into a Win32 app in Intune: package, upload, detection, return codes, optional assignment. Samples for 7-Zip (MSI) and VLC (setup.exe); details in `Win32Pipeline\README.md` |
| `Toolbox\Test-CustomCompliance.ps1` | 14.1 | Runs a custom compliance discovery script locally and evaluates its output against the JSON rules file (approximation of the Intune evaluation) |
| `Builders\*.html` | 14.1, 15.1 | Custom compliance, remediation, dashboard and Intune alert builders – web pages, open them from the start page of this guide |
| `Demos\Send-IntuneConnectorStatus.ps1` | Demo (Lesson 15) | Azure Automation runbook: rates Intune connectors and tokens and sends them to Log Analytics for the daily connector alert |
| `Demos\helpdesk.html` | Demo (Lesson 15) | Browser helpdesk view with delegated Graph (draft); needs an app registration |

CMTrace for Exercise 2.1 is on the Azure file share `\\flane.file.core.windows.net\labfiles` (reachable from CL3 and CL4 only). SyncML Viewer for Exercise 4.1 is installed with `winget install syncmlviewer`, the Intune Debug Toolkit for Exercise 10.1 with `winget install --id MSEndpointMgr.IntuneDebugToolkit`.
