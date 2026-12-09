---
title: 'Exercise 13.1 – Rename policies with a dry run and an undo'
lab:
    title: 'Exercise 13.1 – Rename policies with a dry run and an undo'
    module: 'Day 3 – Automating Intune operations'
---

# Exercise 13.1 – Rename policies with a dry run and an undo

**Estimated time:** 25 minutes

> **Draft:** This exercise is new and has not been run in this environment yet. If a step behaves differently, tell the trainer.

**Goal:** Change several Intune objects in one run and keep it safe: preview the change first, then apply it, then undo it from the log.

**Background:** A script that writes can do in seconds what a wrong click does to one object. Three habits make it safe: a dry run that changes nothing, a log of every change, and a way back.

1. In the Intune admin center, go to Devices → Configuration → Create → **New policy** and create two settings catalog policies for Windows 10 and later, `flaneX-Test A` and `flaneX-Test B`. Each needs one setting: category **Start** → **Hide Recently Added Apps** = **Enabled**. Don't assign them.
2. Open Windows PowerShell in `C:\Toolbox` (Exercise 12.1). Run a dry run, which changes nothing:

   ```powershell
   PowerShell.exe -ExecutionPolicy Bypass -File .\Rename-IntunePolicies.ps1 -OldPrefix 'flaneX-Test' -NewPrefix 'flaneX-WIN-Test' -ObjectType ConfigurationPolicies -WhatIf
   ```

   Sign in as `flaneX`. The script asks for a write scope: which one, and why does a dry run need it too?
3. Check the list: exactly your two test policies, nothing else. Then run the same command without `-WhatIf` and confirm. Open the CSV log the script writes.
4. Check the new names in the Intune admin center.
5. Undo the rename with the log:

   ```powershell
   PowerShell.exe -ExecutionPolicy Bypass -File .\Rename-IntunePolicies.ps1 -UndoCsv <path to the CSV log>
   ```

6. In the Intune admin center, go to Tenant administration → **Audit logs** and find the renames with your account.

### Checkpoint

- [ ] The dry run listed only `flaneX-Test A` and `flaneX-Test B`
- [ ] Both policies showed the new names in the admin center
- [ ] The undo restored the original names
- [ ] The audit log shows every rename with your account

**Note:** Always narrow a rename with your own prefix. In this shared tenant, a rename without a prefix filter would touch every object your role can edit, including other participants' objects. Scope tags don't protect you here, because all participants share the same one.

**Why the audit log:** the CSV log is your record of the change, and the audit log is the tenant's. Both should show the same thing.
