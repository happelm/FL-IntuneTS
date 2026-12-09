---
title: 'Exercise 14.1 – Detect, enforce, prove'
lab:
    title: 'Exercise 14.1 – Detect, enforce, prove'
    module: 'Day 3 – Automating Intune operations'
---

# Exercise 14.1 – Detect, enforce, prove

**Estimated time:** 45 minutes

> **Draft:** This exercise is new and has not been run in this environment yet. If a step behaves differently, tell the trainer.

**Goal:** Generate a custom compliance check and a remediation with two builders, test both locally, and prove in Intune that CL3 goes from noncompliant to fixed to compliant.

**Background:** In Exercises 6.1 and 7.1 you followed a remediation and a compliance policy that already existed. Here you write your own, and the builders do the typing. The two do different jobs. Compliance reports a state, and Conditional Access can act on it, but it changes nothing on the device. A remediation changes the device, but no Conditional Access policy reads its result. Many settings need both.

**Your setting:** the registry value `Enforced` = `1` (DWORD) under `HKLM:\SOFTWARE\flaneX\Baseline`. Replace `flaneX` with your user name (for example `flane3`) everywhere in this exercise. The value doesn't exist on CL3 yet.

### Detect

1. Open the [Custom compliance builder](../../Labfiles/Builders/compliance-builder.html){:target="_blank" rel="noopener"}. Set the name prefix to `flaneX-Custom`, remove the sample checks and add a **Registry value** check:

   | Setting | Value |
   |---|---|
   | Key path | `HKLM:\SOFTWARE\flaneX\Baseline` |
   | Value name | `Enforced` |
   | Setting name | `BaselineEnforced` |
   | Data type | **Int64** |
   | Operator | **IsEquals** |
   | Compliant value | `1` |
   | Remediation title | `Baseline setting missing. Value discovered: {ActualValue}.` |

   Download both files to `C:\Toolbox` on CL3.
2. Open an elevated Windows PowerShell in `C:\Toolbox` and test the pair locally:

   ```powershell
   PowerShell.exe -ExecutionPolicy Bypass -File .\Test-CustomCompliance.ps1 -ScriptPath .\flaneX-Custom-Discovery.ps1 -RulesPath .\flaneX-Custom-Rules.json
   ```

   `BaselineEnforced` shows `-1` (the fallback) and **Not compliant**.
3. In the Intune admin center, go to Endpoint security → Device compliance → Scripts → Add → **Windows 10 and later**. Create the script `flaneX-Custom-Discovery`, paste the discovery script, and set logged-on credentials to **No** and 64-bit host to **Yes**.
4. Go to Devices → Compliance → Create policy → **Windows 10 and later**. Create `flaneX-Custom Compliance` with Custom Compliance set to **Require**, select `flaneX-Custom-Discovery`, upload `flaneX-Custom-Rules.json`, and assign the policy to `studentXdevices`.
5. On CL3, open Settings → Accounts → Access work or school → your account → Info and select **Sync**, so the new policy arrives. Then open Company Portal → Devices → `CL3-yourname` and select **Check status**. Wait until CL3 is **Not compliant** and Company Portal shows your remediation title.

### Enforce

6. Open the [Remediation builder](../../Labfiles/Builders/remediation-builder.html){:target="_blank" rel="noopener"}. Set the name to `flaneX-Baseline` and add the check **Registry value must be set**:

   | Setting | Value |
   |---|---|
   | Key path | `HKLM:\SOFTWARE\flaneX\Baseline` |
   | Value name | `Enforced` |
   | Type | **DWord** |
   | Value | `1` |

   Read both scripts. The detection script writes one line of output and ends with `exit 1` when the value is wrong. The remediation script creates the key and sets the value. Download both to `C:\Toolbox` on CL3.
7. Test both in the elevated Windows PowerShell in `C:\Toolbox`. `$LASTEXITCODE` holds the exit code of the last script:

   ```powershell
   PowerShell.exe -ExecutionPolicy Bypass -File .\Detect-flaneX-Baseline.ps1; $LASTEXITCODE
   PowerShell.exe -ExecutionPolicy Bypass -File .\Remediate-flaneX-Baseline.ps1
   PowerShell.exe -ExecutionPolicy Bypass -File .\Detect-flaneX-Baseline.ps1; $LASTEXITCODE
   ```

   Expect `1`, then the fix, then `0`. Delete the key again so that Intune has something to fix:

   ```powershell
   Remove-Item -Path 'HKLM:\SOFTWARE\flaneX\Baseline' -Recurse
   ```

8. In the Intune admin center, go to Devices → Scripts and remediations → Remediations → **Create**. Create `flaneX-Baseline` with `Detect-flaneX-Baseline.ps1` and `Remediate-flaneX-Baseline.ps1`, logged-on credentials **No** and 64-bit **Yes**. Assign it to `studentXdevices`, schedule **Hourly**, every **1** hour.
9. Open Devices → `CL3-yourname` → **Run remediation** and pick `flaneX-Baseline`. After a few minutes, run the detection script on CL3 again. Expect `0`.
10. In Company Portal, select **Check status** again. It runs the discovery script again, and a few minutes later CL3 turns **Compliant**.

### Prove

11. In the Intune admin center, open Devices → Scripts and remediations → Remediations → `flaneX-Baseline` → **Overview**. CL3 is counted under **Issue fixed**.
12. Read the device live: open Devices → `CL3-yourname` → **Device query** and run both queries, one at a time:

    ```text
    WindowsRegistry('HKEY_LOCAL_MACHINE\\SOFTWARE\\flaneX\\Baseline')
    ```

    ```text
    WindowsService | where ServiceName == 'IntuneManagementExtension'
    ```

13. Complete the table: which tool answers which question best?

    | Question | Portal | Script | Device query |
    |---|---|---|---|
    | Is the value set on CL3 right now? | | | |
    | Did the remediation fix CL3, and when? | | | |
    | Is CL3 compliant, and can Conditional Access use that? | | | |

### Checkpoint

- [ ] The local test showed **Not compliant** for `BaselineEnforced` before the fix
- [ ] CL3 was **Not compliant**, with your remediation title in Company Portal
- [ ] The remediation overview counts CL3 under **Issue fixed**
- [ ] CL3 is **Compliant** again
- [ ] Device query returned `Enforced` = `1` and the running IME service
- [ ] You can explain which of the two a Conditional Access policy can use

### Good to know

- **DWord here, Int64 in the rules:** the registry stores the value as a 32-bit integer, so the remediation writes a DWord. Custom compliance rules know only one integer type, `Int64`. A 32-bit value fits into it without loss.
- **Where the evaluation happens:** the IME runs the discovery script and logs it in `HealthScripts.log`, because custom compliance shares the remediation engine. The comparison with your JSON rules runs in Intune, so errors such as 65008 (setting missing from the script output) show up only in Intune and Company Portal.
- **Timing:** the remediation overview updates first. The per-device data under **Device status** and in report exports can follow much later.
- **Device query:** it reads one device live, so the device must be online. It needs a corporate-owned device and the **Query** permission in your Intune role.
- **Limits:** one discovery script belongs to exactly one compliance policy. Discovery scripts don't support scope tags, so creating one needs the Default scope tag. Remediation output is limited to 2,048 characters.

<!-- VERIFY: Device query WindowsRegistry escaping of the key path. -->
<!-- Ported from a lab that ran in the same training tenant with the same lab roles (2026-11-22): Sync + Check status reached Not compliant within minutes, no IME restart; overview showed Issue fixed while Device status stayed empty 20+ minutes. Key path and names changed for this guide. -->
<!-- Sources: Learn – Custom compliance discovery scripts; Custom compliance JSON files; Remediations. -->
