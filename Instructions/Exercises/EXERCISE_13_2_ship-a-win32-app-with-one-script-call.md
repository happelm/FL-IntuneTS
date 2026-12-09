---
title: 'Exercise 13.2 – Ship a Win32 app with one script call'
lab:
    title: 'Exercise 13.2 – Ship a Win32 app with one script call'
    module: 'Day 3 – Automating Intune operations'
---

# Exercise 13.2 – Ship a Win32 app with one script call

**Estimated time:** 35 minutes (Part C if time permits)

> **Draft:** This exercise is new and has not been run in this environment yet. If a step behaves differently, tell the trainer.

**Goal:** Turn an app folder into a Win32 app in Intune with one script call: package, upload, detection rule and assignment.

**Background:** In Exercise 5.1 you uploaded a ready-made `.intunewin` and filled in every field by hand. The pipeline script takes all values from an `app.json` file next to the installer. The same folder then always produces the same app, and you can reuse it for every update.

### Part A – Prepare the app folder

1. On CL3, copy `C:\Toolbox\Win32Pipeline\Samples\7-Zip` to `C:\Software\7-Zip`.
2. Download the current 7-Zip MSI (x64) from <https://www.7-zip.org> into `C:\Software\7-Zip\Source`. Your version may differ from the examples, and that's fine.
3. In `C:\Software\7-Zip\app.json`, set two values:

   | Key | Value |
   |---|---|
   | `setupFile` | the file name of your MSI, for example `7z2606-x64.msi` |
   | `displayName` | `flaneX-7-Zip <version> (x64)`, for example `flaneX-7-Zip 26.06 (x64)` |

### Part B – Package, create, assign

4. Package only and read the request body the script would send. Find the product code and the MSI detection rule:

   ```powershell
   PowerShell.exe -ExecutionPolicy Bypass -File C:\Toolbox\Win32Pipeline\New-IntuneWin32AppFromFolder.ps1 -Path C:\Software\7-Zip -PackageOnly
   ```

5. Create the app and assign it as required. Sign in as `flaneX` when asked:

   ```powershell
   PowerShell.exe -ExecutionPolicy Bypass -File C:\Toolbox\Win32Pipeline\New-IntuneWin32AppFromFolder.ps1 -Path C:\Software\7-Zip -AssignmentGroupName studentXdevices -ScopeTagName Lab-Students
   ```

6. In the Intune admin center, open Apps → Windows → `flaneX-7-Zip …` → **Properties**. Compare the install command, the detection rule and the return codes with what you entered by hand in Exercise 5.1.
7. Sync CL3 and follow the install in `AppWorkload.log`, as in Exercise 5.1.
8. Get the install status of all devices as a file. Copy the app ID from the browser address bar (the GUID after `appId/`), open Windows PowerShell in `C:\Toolbox` and run:

   ```powershell
   PowerShell.exe -ExecutionPolicy Bypass -File .\Export-IntuneReport.ps1 -Preset AppInstallStatusByDevice -ApplicationId <app ID>
   ```

   Open the newest CSV in `C:\Toolbox\ReportExports` and find CL3 with its install state.

### Part C – A setup.exe (if time permits)

For an MSI, the script reads the product code and the version itself. A setup.exe provides neither, so you supply the silent switches, the uninstall command and the detection rule.

9. Copy `C:\Toolbox\Win32Pipeline\Samples\VLC` to `C:\Software\VLC` and download the current VLC 64-bit installer (`.exe`) from <https://www.videolan.org> into `C:\Software\VLC\Source`.
10. In `C:\Software\VLC\app.json`, set `displayName` to `flaneX-VLC media player <version> (x64)`, and set `version`, `setupFile`, `installCommand` (`<file name> /L=1033 /S`) and the detection `value` to your version. Keep `uninstallCommand` as it is.
11. Run steps 4 and 5 again with `-Path C:\Software\VLC`. In the request body, look for a file system detection rule in place of the product code.

### Checkpoint

- [ ] `flaneX-7-Zip <version> (x64)` exists with an MSI detection rule and is assigned **Required** to `studentXdevices` with scope tag Lab-Students
- [ ] 7-Zip is installed on CL3, and `AppWorkload.log` shows the detection after the install
- [ ] The install status export lists CL3
- [ ] You can name one field you typed by hand in Exercise 5.1 that `app.json` now supplies
- [ ] Optional: `flaneX-VLC media player <version> (x64)` is installed on CL3

**Note:** The script downloads `IntuneWinAppUtil.exe` if it is missing. If an app with the same name and version already exists, the script skips it, and `-Force` creates it again. The version in Intune comes from the MSI (`ProductVersion`), while the name is the text from `app.json`.

**Why the full uninstall path for VLC:** the Intune Management Extension runs as a 32-bit process, so `%ProgramFiles%` can resolve to `C:\Program Files (x86)`, and the uninstall would miss the 64-bit app.

**Why greater than or equal for VLC:** VLC can update itself. With **Equals**, a newer version would count as not installed, and Intune would install the old version again.
