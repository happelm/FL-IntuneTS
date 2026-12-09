---
title: 'Exercise 10.1 – Read your device with the Intune Debug Toolkit'
lab:
    title: 'Exercise 10.1 – Read your device with the Intune Debug Toolkit'
    module: 'Day 2 – Troubleshooting apps, compliance and security'
---

# Exercise 10.1 – Read your device with the Intune Debug Toolkit

**Estimated time:** 35 minutes

> **Draft:** This exercise is new and has not been run in this environment yet. If a step behaves differently, tell the trainer.

**Goal:** Use a community tool to answer the questions you worked out by hand on Days 1 and 2. Then decide where it saves time and where you still check the raw evidence.

**Starting point:** CL3 still has the objects from your earlier exercises: the app `flaneX-CMTrace` (Exercise 5.1), the platform script `flaneX-Folder` and the remediation `flaneX-Reg` (Exercise 6.1), and your profiles `flaneX-User` and `flaneX-Device` from Exercise 4.1. This exercise only reads them and changes none of them.

**About the tool:** The Intune Debug Toolkit is a free community tool from MSEndpointMgr. Microsoft doesn't support it. Version 3 bundles a set of client-side tools in one app, and each tool opens in its own tab. Tools marked **admin** need an elevated start.

### Part A – Install

1. On CL3, open an elevated Windows PowerShell and install the toolkit:

   ```powershell
   winget install --id MSEndpointMgr.IntuneDebugToolkit --exact --source winget --accept-package-agreements --accept-source-agreements
   ```

2. Start **Intune Debug Toolkit** from the Start menu with **Run as administrator**. Look through the list of tools: which of them did you do by hand on Days 1 and 2?

### Part B – Apps and scripts

3. Open **IME Diagnostics**. Find the install of `flaneX-CMTrace` and the run of `flaneX-Folder` on the timeline. Put each entry next to the lines you read in `AppWorkload.log` (Exercise 5.1) and `AgentExecutor.log` (Exercise 6.1). Does the timeline show anything the raw log doesn't?
4. Open **Win32 App Re-run / Inspector** and sign in as `flaneX` when asked. Select `flaneX-CMTrace` and read the install command, the detection rule and the state. Don't start a redeploy yet.
5. Compare the redeploy option with your remediation `flaneX-Reinstall-CMTrace` from Exercise 6.2: what does each one change on the device, and which one could you hand to the helpdesk?

### Part C – Remediation and policies

6. Open **Remediations Reader** and find `flaneX-Reg`. Do the detection and remediation results match what `HealthScripts.log` and the portal showed you in Exercise 6.1?
7. Open **RSOP** and find the settings of `flaneX-User` and `flaneX-Device` from Exercise 4.1. Does the tool show where each setting came from? Compare it with the `PolicyManager` registry path you followed in Exercise 4.1.

### Checkpoint

- [ ] The toolkit runs elevated on CL3
- [ ] You found `flaneX-CMTrace` and `flaneX-Folder` in IME Diagnostics and matched each one to a raw log line
- [ ] Win32 App Re-run / Inspector shows the detection rule of `flaneX-CMTrace`
- [ ] Remediations Reader shows the result of `flaneX-Reg`
- [ ] You can name one question the toolkit answers faster than the portal and the logs, and one where you would still check the raw log

### Good to know

- **Community tools:** check where a tool comes from, what it sends where, and whether your company allows it on production devices. The source code of the toolkit is public on GitHub.
- **Sign-in:** some tools read Microsoft Graph with your account, so your Intune role limits what they show, just like in the portal.
- **Remote:** the toolkit reads the device it runs on. To look at a user's device you need a remote session, for example with Remote Help.

**Background:** A good tool reads the same evidence faster, but it doesn't replace that evidence. When the tool and the raw log disagree, the log is the evidence.

<!-- Source: msendpointmgr.com/intune-debug-toolkit (v3.0: tool list, admin tags, Graph sign-in for Device Details GUI and Win32 App Re-run/Inspector), winget id MSEndpointMgr.IntuneDebugToolkit 3.0.0 (wingetly.io), community, checked 2026-12-09. -->
<!-- VERIFY: winget installs v3.x; exact tool names in the v3 UI; which app the Graph sign-in uses and whether the tenant needs consent; RSOP shows the source per setting. -->
