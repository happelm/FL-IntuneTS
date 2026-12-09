---
redirect_from:
  - /Instructions/Labs/LAB_13_1_troubleshoot-with-microsoft-graph.html
  - /Instructions/Exercises/EXERCISE_13_1_troubleshoot-with-microsoft-graph.html
  - /Instructions/Labs/LAB_13_2_build-your-troubleshooting-toolbox.html
  - /Instructions/Exercises/EXERCISE_13_2_build-your-troubleshooting-toolbox.html
title: 'Exercise 12.1 – Answer "what hits this device?"'
lab:
    title: 'Exercise 12.1 – Answer "what hits this device?"'
    module: 'Day 3 – Automating Intune operations'
---

# Exercise 12.1 – Answer "what hits this device?"

**Estimated time:** 50 minutes

> **Draft:** This exercise is new and has not been run in this environment yet. If a step behaves differently, tell the trainer.

**Goal:** Take one question from the Intune admin center through Graph Explorer into PowerShell. Then answer it for a whole device with a read-only script, and list the objects that reach nobody.

**Background:** The admin center answers "which groups does this policy target?". Support needs the reverse: "what reaches this device?". The portal, Graph Explorer and the scripts all send the same Graph requests, so whatever you find in the browser you can put into a script.

### Part A – Bring the toolbox to CL3

1. On CL3, open Windows PowerShell (not elevated) and copy the toolbox from this guide to `C:\Toolbox`:

   ```powershell
   $zip = "$env:TEMP\FL-IntuneTS.zip"
   Invoke-WebRequest https://github.com/happelm/FL-IntuneTS/archive/refs/heads/main.zip -OutFile $zip -UseBasicParsing
   Expand-Archive $zip "$env:TEMP\FL-IntuneTS" -Force
   Copy-Item "$env:TEMP\FL-IntuneTS\FL-IntuneTS-main\Labfiles\Toolbox" -Destination C:\ -Recurse -Force
   Get-ChildItem C:\Toolbox -Recurse -File | Unblock-File
   Get-ChildItem C:\Toolbox
   ```

2. Windows blocks scripts by default (execution policy `Restricted`), and that includes the files of a module. Allow scripts for your account and install the Graph module. Neither step needs admin rights:

   ```powershell
   Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned -Force
   Install-Module Microsoft.Graph.Authentication -Scope CurrentUser -Force
   Get-ExecutionPolicy -List
   ```

   `CurrentUser` must show `RemoteSigned`. If `MachinePolicy` or `UserPolicy` shows a value, a policy sets the execution policy and wins. Tell the trainer.

### Part B – From the portal to Graph

3. In the Intune admin center, open Devices → Windows → `CL3-yourname` → **Device configuration**. Press **F12**, select **Network**, type `graph.microsoft.com` into the filter box and reload with **F5**. Find the request that loads the profile states, and read its URL, method and response. Most blades call `/beta`.
4. Open Graph Explorer (`https://aka.ms/ge`) and sign in as `flaneX`. Use method **GET** and version **v1.0**. Empty the URL box, paste the URL below with your device name and press **Enter** in the URL box. Don't use **Run query**: after you paste a new URL, it can still send the previous one.

   ```text
   https://graph.microsoft.com/v1.0/deviceManagement/managedDevices?$filter=deviceName eq 'CL3-yourname'&$select=id,deviceName,azureADDeviceId,managementAgent,complianceState,lastSyncDateTime
   ```

   Write down `id` (Intune device ID) and `azureADDeviceId`. Open the **Modify permissions** tab: which permission does this request need?

5. With method **GET**, look up the Entra ID object and write down its `id`. It differs from both IDs in step 4:

   ```text
   https://graph.microsoft.com/v1.0/devices?$filter=deviceId eq '{azureADDeviceId}'&$select=id,deviceId,displayName,trustType
   ```

   Then check for further Entra objects with the same name. Every object after the first is left over from an earlier enrollment or join:

   ```text
   https://graph.microsoft.com/v1.0/devices?$filter=displayName eq 'CL3-yourname'&$select=id,deviceId,trustType,accountEnabled,registrationDateTime
   ```

6. With method **GET**, list every group CL3 belongs to, nested groups included. Use the Entra object ID from step 5:

   ```text
   https://graph.microsoft.com/v1.0/devices/{Entra object id}/transitiveMemberOf?$select=displayName
   ```

7. Send the request from step 4 from PowerShell with `Invoke-MgGraphRequest`, using your device name. The backtick in front of `$filter` and `$select` stops PowerShell from reading them as variables:

   ```powershell
   Connect-MgGraph -Scopes DeviceManagementManagedDevices.Read.All -NoWelcome
   $r = Invoke-MgGraphRequest -Method GET -OutputType PSObject -Uri "https://graph.microsoft.com/v1.0/deviceManagement/managedDevices?`$filter=deviceName eq 'CL3-yourname'&`$select=id,deviceName,azureADDeviceId,managementAgent,complianceState,lastSyncDateTime"
   $r.value | Select-Object deviceName, managementAgent, complianceState, lastSyncDateTime
   ```

### Part C – Everything that reaches CL3

8. Open Windows PowerShell in `C:\Toolbox`: in File Explorer, open the folder, type `powershell` into the address bar and press **Enter**. The scripts write their CSV files to this folder. Open `Get-IntunePolicyAssignmentsByGroup.ps1` in an editor and read the `Connect-MgGraph` line: which scopes does it request, and why only `Read`?
9. Run the device view. Sign in as `flaneX` when asked and confirm the tenant:

   ```powershell
   PowerShell.exe -ExecutionPolicy Bypass -File .\Get-IntunePolicyAssignmentsByGroup.ps1 -DeviceName CL3-yourname -ExportCsv
   ```

10. Run the group view and compare it with the device view:

    ```powershell
    PowerShell.exe -ExecutionPolicy Bypass -File .\Get-IntunePolicyAssignmentsByGroup.ps1 -GroupName studentXdevices -ExportCsv
    ```

11. List the objects that apply to nobody, then open the newest CSV in a grid and type `flaneX-` into the **Filter** box:

    ```powershell
    PowerShell.exe -ExecutionPolicy Bypass -File .\Find-UnassignedIntuneObjects.ps1 -ExportCsv
    $csv = Get-ChildItem .\IntuneUnassigned_*.csv | Sort-Object LastWriteTime | Select-Object -Last 1
    Import-Csv -Path $csv.FullName -Delimiter ';' | Out-GridView
    ```

12. Pick one row from each CSV and confirm it in the Intune admin center.

### Part D – State and action through Graph (if time permits)

13. With method **GET** in Graph Explorer, get the state of each configuration profile on CL3. Use the Intune device ID from step 4:

    ```text
    https://graph.microsoft.com/v1.0/deviceManagement/managedDevices/{id}/deviceConfigurationStates
    ```

    Put it next to Devices → `CL3-yourname` → **Device configuration** in the portal. Which profiles are missing from the Graph result, and which appear twice? Repeat with `deviceCompliancePolicyStates` instead of `deviceConfigurationStates`.
14. With method **POST** and an empty request body, sync CL3. A few minutes later, run step 4 again and compare `lastSyncDateTime`:

    ```text
    https://graph.microsoft.com/v1.0/deviceManagement/managedDevices/{id}/syncDevice
    ```

### Checkpoint

- [ ] `C:\Toolbox` exists on CL3, and `Get-ExecutionPolicy -List` shows `RemoteSigned` for `CurrentUser`
- [ ] You noted three different IDs for CL3: Intune device ID, device ID and Entra object ID
- [ ] You checked how many Entra objects are named `CL3-yourname`
- [ ] Graph Explorer and PowerShell returned the same device data
- [ ] The group list of CL3 contains `studentXdevices`
- [ ] The device view lists objects assigned to All devices and to every group CL3 is in
- [ ] You can name the Graph scopes the script requested

### Good to know

- **Device view vs. group view:** the device view resolves every group CL3 belongs to, transitively, plus All devices and All users. The group view only follows group nesting. It doesn't show what members receive through their other groups.
- **Three IDs:** Intune, Entra ID and the device each keep their own ID. Logs, portals and tools use different ones, and mixing them up is a classic dead end.
- **Shared tenant:** the lists contain the objects of every participant. Filter on `flaneX-`.
- **Permissions:** the scripts run as you. Your Intune role and scope tags decide what Graph returns.
