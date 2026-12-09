---
redirect_from:
  - /Instructions/Labs/LAB_14_1_write-troubleshooting-scripts-with-ai.html
  - /Instructions/Exercises/EXERCISE_14_1_write-troubleshooting-scripts-with-ai.html
title: 'Exercise 16.1 – Write a script with AI and check it'
lab:
    title: 'Exercise 16.1 – Write a script with AI and check it'
    module: 'Day 3 – Automating Intune operations'
---

# Exercise 16.1 – Write a script with AI and check it

**Estimated time:** 30 minutes

> **Draft:** This exercise is new and has not been run in this environment yet. If a step behaves differently, tell the trainer.

**Goal:** Turn a support question into a read-only PowerShell script with Copilot Chat, and prove the script is right before you trust its answer.

**Starting point:** Copilot Chat can't see your tenant, your devices or Intune. It only knows what you paste into the prompt. Never paste passwords, tokens, tenant IDs or user data.

### Part A – Prompt

1. On CL3, open Microsoft Edge, sign in as `flaneX` and go to Copilot Chat at `https://copilot.cloud.microsoft`. Make sure you're in the **Work** experience.
2. Pick a question that the scripts in `C:\Toolbox` can't answer, for example:
   - Which Windows devices in `studentXdevices` haven't synced for more than 7 days?
   - Which settings catalog policies contain a setting with `BitLocker` in its name, and to which groups are they assigned?
   - Which Win32 apps whose name starts with `flaneX-` have no assignment?
   - Which iOS/iPadOS and Android devices haven't checked in for more than 24 hours, and how is each one enrolled?
3. Build the prompt from five parts:

   | Part | Example |
   |---|---|
   | Goal | "Write a Windows PowerShell 5.1 script that lists …" |
   | Interface | "Use Microsoft Graph with `Invoke-MgGraphRequest` from `Microsoft.Graph.Authentication`, no other Graph modules." |
   | Permissions | "Sign in with `Connect-MgGraph`, read-only scopes only, and name every scope you use." |
   | Safety | "Only GET requests. Follow `@odata.nextLink` for paging." |
   | Output | "Export a CSV with delimiter `;` and UTF-8. Comment every Graph URL." |

4. Save the answer as `C:\Toolbox\AI\Get-MyAnswer.ps1`, but don't run it yet.

### Part B – Check it before you run it

Work through the same checklist that every Graph script in `C:\Toolbox` passed before it went into this guide:

5. **Static check:** run PSScriptAnalyzer and fix or explain every finding:

   ```powershell
   Install-Module PSScriptAnalyzer -Scope CurrentUser -Force
   Invoke-ScriptAnalyzer -Path C:\Toolbox\AI\Get-MyAnswer.ps1
   ```

6. **Writes:** search the script for `POST`, `PATCH`, `PUT`, `DELETE`, `Remove-`, `Set-`, `New-`, and for any scope that ends in `ReadWrite`. Take each one out, or have Copilot take it out.
7. **Endpoints:** for every Graph URL, check that it exists and which permission it needs:

   ```powershell
   Find-MgGraphCommand -Uri '/deviceManagement/managedDevices' -Method GET | Select-Object -First 1 -ExpandProperty Permissions
   ```

   Then check the Microsoft Graph reference on Microsoft Learn: is the endpoint `v1.0` or `beta`, and do the property names in `$select` and `$filter` exist? Paste each URL into Graph Explorer with method **GET** (Exercise 12.1).
8. **Paging:** find the loop over `@odata.nextLink`. Without it, the script silently stops after the first page.

### Part C – Run and compare

9. Run the script:

   ```powershell
   PowerShell.exe -ExecutionPolicy Bypass -File C:\Toolbox\AI\Get-MyAnswer.ps1
   ```

10. Check the result for at least one device or policy against the portal or a toolbox script.
11. If it fails, give Copilot Chat the error message and the line of code, but never your data. Count the rounds until the script is right.

### Checkpoint

- [ ] Your prompt covers goal, interface, permissions, safety and output
- [ ] PSScriptAnalyzer ran, and its findings are fixed or explained
- [ ] The script contains only GET requests and read scopes
- [ ] Every Graph URL was checked with `Find-MgGraphCommand` or on Learn, and in Graph Explorer
- [ ] The script follows `@odata.nextLink`
- [ ] The portal confirms the result for at least one object

### Good to know

- **Typical AI errors in Intune scripts:** endpoints that exist only in `beta`, invented properties in `$select`, no paging loop, cmdlets from Graph modules that aren't installed, and write scopes "to be safe".
- **Your permissions:** the script runs as you. Whatever you can do, the script can do too.

**Background:** AI writes a script in seconds. Whether the script answers the support question correctly is still your job, and the checking takes longer than the prompting.

<!-- VERIFY: Copilot Chat for several flaneX users at the same time. Find-MgGraphCommand is in Microsoft.Graph.Authentication (Learn, checked 2026-12-09). -->
