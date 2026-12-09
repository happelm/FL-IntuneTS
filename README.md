# Intune-TS – Troubleshooting Microsoft Intune

Lab instructions for the three-day Intune-TS troubleshooting workshop.

- **Read online:** <https://happelm.github.io/FL-IntuneTS/>

> **Auf Deutsch lesen:** Öffne <a href="https://translate.google.com/?sl=auto&amp;tl=de&amp;op=websites" target="_blank" rel="noopener">Google Translate</a>, füge unter **Websites** die Adresse `https://happelm.github.io/FL-IntuneTS/` ein und bestätige – die Lab-Anleitung erscheint dann übersetzt. Befehle, Pfade und Menünamen kopierst Du besser aus der englischen Originalseite, weil die Übersetzung sie verändern kann.

> [!IMPORTANT]
> **Online participants (Remote Labs) – copy and paste:** in the remote lab, copy with **Ctrl+Shift+Alt+C** and paste with **Ctrl+Shift+Alt+V**. The normal Ctrl+C / Ctrl+V don't work between your computer and the lab.
>
> **Keyboard:** the remote lab translates the keyboard layout twice. When a Windows VM asks for the keyboard layout, choose **English (US)** – also at a German keyboard. If `@` or `-` still don't type, open the on-screen keyboard (`osk`, at OOBE with **Shift+F10**). Details in Exercise 0.1.

## Exercises

### Day 1 – Troubleshooting enrollment and configuration

Troubleshooting method and service-side tools, log files, registration and enrollment, RBAC, policy processing and conflicts.

| Exercise | Title | Time |
|---|---|---|
| 0.1 | [Prepare CL3 and CL4](Instructions/Exercises/EXERCISE_00_1_prepare-cl3-and-cl4.md) | 25 min |
| 2.1 | [Baseline your CL3](Instructions/Exercises/EXERCISE_02_1_baseline-your-cl3.md) | 30 min |
| 3.1 | [Prove join and enrollment](Instructions/Exercises/EXERCISE_03_1_prove-join-and-enrollment.md) | 25 min |
| 4.1 | [Follow a policy into the registry](Instructions/Exercises/EXERCISE_04_1_follow-a-policy-into-the-registry.md) | 30 min |

### Day 2 – Troubleshooting apps, compliance and support

App deployment and the Intune Management Extension, scripts and remediations, compliance and Conditional Access, SSO and Microsoft Entra Kerberos, legacy management conflicts (demo), support, retire and community tools on the client.

| Exercise | Title | Time |
|---|---|---|
| 5.1 | [Follow a Win32 app to Installed](Instructions/Exercises/EXERCISE_05_1_follow-a-win32-app-to-installed.md) | 45 min |
| 6.1 | [Follow a script and a remediation](Instructions/Exercises/EXERCISE_06_1_follow-a-script-and-a-remediation.md) | 40 min |
| 6.2 | [Reinstall a required app on demand](Instructions/Exercises/EXERCISE_06_2_reinstall-a-required-app-on-demand.md) | 25 min |
| 7.1 | [Break and repair compliance](Instructions/Exercises/EXERCISE_07_1_break-and-repair-compliance.md) | 30 min |
| 8.1 | [Reach file shares with Windows Hello](Instructions/Exercises/EXERCISE_08_1_reach-file-shares-with-windows-hello.md) | 45 min |
| 10.1 | [Read your device with the Intune Debug Toolkit](Instructions/Exercises/EXERCISE_10_1_read-your-device-with-the-intune-debug-toolkit.md) (draft) | 35 min |

### Day 3 – Automating Intune operations

Microsoft Graph for support questions, safe bulk changes, the Win32 app pipeline, builders for custom compliance and remediations, reports, the Data Warehouse and dashboards, writing and checking scripts with AI, alerts on Intune changes (demo), and a final case solved without the admin center.

| Exercise | Title | Time |
|---|---|---|
| 12.1 | [Answer "what hits this device?"](Instructions/Exercises/EXERCISE_12_1_answer-what-hits-this-device.md) (draft) | 50 min |
| 13.1 | [Rename policies with a dry run and an undo](Instructions/Exercises/EXERCISE_13_1_rename-policies-with-a-dry-run-and-an-undo.md) (draft) | 25 min |
| 13.2 | [Ship a Win32 app with one script call](Instructions/Exercises/EXERCISE_13_2_ship-a-win32-app-with-one-script-call.md) (draft) | 35 min |
| 14.1 | [Detect, enforce, prove](Instructions/Exercises/EXERCISE_14_1_detect-enforce-prove.md) (draft) | 45 min |
| 15.1 | [Prove when it broke](Instructions/Exercises/EXERCISE_15_1_prove-when-it-broke.md) (draft) | 45 min |
| 16.1 | [Write a script with AI and check it](Instructions/Exercises/EXERCISE_16_1_write-a-script-with-ai-and-check-it.md) (draft) | 30 min |
| 16.2 | [Find it without the portal](Instructions/Exercises/EXERCISE_16_2_find-it-without-the-portal.md) (draft) – final case | 40 min |

### Builders

Web pages that write scripts and rule files for you. They sign in nowhere and send nothing; everything stays in your browser.

| Builder | Use |
|---|---|
| [Custom compliance builder](https://happelm.github.io/FL-IntuneTS/Labfiles/Builders/compliance-builder.html) | Discovery script and JSON rules file for a custom compliance policy (Exercise 14.1) |
| [Remediation builder](https://happelm.github.io/FL-IntuneTS/Labfiles/Builders/remediation-builder.html) | Detection and remediation script pair (Exercise 14.1) |
| [Dashboard builder](https://happelm.github.io/FL-IntuneTS/Labfiles/Builders/dashboard-builder.html) | Read-only script that writes an HTML dashboard from Graph (Exercise 15.1) |
| [Intune alert builder](https://happelm.github.io/FL-IntuneTS/Labfiles/Builders/intune-alert-builder.html) | KQL and ARM templates for alerts on Intune changes and connector status (demo, Lesson 15) |

### Day summaries

[Day 1 – Troubleshooting enrollment and configuration](Instructions/Summaries/DAY_01_summary.md) · [Day 2 – Troubleshooting apps, compliance and support](Instructions/Summaries/DAY_02_summary.md) · [Day 3 – Automating Intune operations](Instructions/Summaries/DAY_03_summary.md)

### Appendix

[Log map, collecting logs](Instructions/Appendix.md)

### Demos

[Overview](Instructions/Demos/README.md) – all trainer demos, where they run and what they need

[Azure Files share and Microsoft Entra Kerberos](Instructions/Demos/azure-files-entra-kerberos.md) – setup checklist for the lab files share

[Hybrid join and Microsoft Entra Kerberos](Instructions/Demos/hybrid-join-entra-kerberos.md) – setup checklist for the CL1/CL2 demo in the trainer pod

[MDM wins over GP demo](Instructions/Demos/mdm-wins-over-gp-demo.md) – GPO-01 / Intune conflict on CL1 in the trainer pod

[Alerts on Intune changes and a browser helpdesk view](Instructions/Demos/alerts-and-helpdesk.md) – Lesson 15, Azure Monitor alerts and a helpdesk page with delegated Graph

## About this guide

This is not a break-and-fix course. You first look at how a healthy device behaves and logs – a deviation then shows you where to look. Each lab lists its goal, the steps at task level (not every click) and a checkpoint you confirm before moving on.

- **Steps** say what to do and where. Menu paths use → between levels.
- **Checkpoint** items are the definition of done. If one fails, tell the trainer before you continue – later labs build on your enrolled CL3 and CL4.
- **Notes** explain what to expect and where it typically goes wrong.

### Your lab environment

One shared training tenant – your objects carry your number, nobody touches another participant's objects. Your clients join Microsoft Entra ID natively and enroll in Intune – no domain join, no Configuration Manager.

| System | Role | Note |
|---|---|---|
| Tenant | Shared training tenant of the trainer | You are user `flaneX`; your groups are `studentXdevices` and `studentXusers` |
| CL3, CL4 | Windows 11 – your clients | Start at OOBE; renamed to `CL3-yourname` / `CL4-yourname`, Entra joined and enrolled by you in Exercise 0.1 |
| DC1 | AD DS, DNS – domain `training.flane` (trainer's pod) | Source of the synced lab users; on-premises access is a trainer demo (Exercise 8.1) |
| SRV1 | Member server in `training.flane` (trainer's pod) | Trainer demo only |
| Azure file share | `\\flane.file.core.windows.net\labfiles` – Microsoft Entra Kerberos | Lab files; reachable from CL3 and CL4 only, no line of sight to `training.flane` needed (Exercises 2.1, 8.1) |

X is your participant number from `course.txt`. User `flane3` works with the groups `student3devices` and `student3users`; everything `flane3` creates starts with `flane3-`. Passwords are handed out by the trainer.

### Naming

Every policy, profile, app and script you create starts with `flaneX-` (for example `flane3-CMTrace`), so every object is unique and you find your own.

### Your permissions

All roles are assigned to your group `studentXusers`, never to you directly.

| Where | Role | You can |
|---|---|---|
| Entra ID | User Administrator, Authentication Administrator – admin unit *Lab-Student Group Administrators* | Manage the student device groups, e.g. add CL3 and CL4 to `studentXdevices` |
| Entra ID | Cloud Device Administrator – admin unit *Lab-Student Device Administrators* | Enable, disable and delete lab devices |
| Intune | Lab-Reader for Students | See everything, change nothing |
| Intune | Lab-Administrator for Students | Create, change, assign and delete objects tagged *Lab-Students*, assign to the student groups only |

Not for you: roles, scope tags, tenant settings, Conditional Access. Assignment filters are read only. Your roles reach the lab groups and lab devices of every participant – touch only your own.

### Tools

- CMTrace for all .log files – from `\\flane.file.core.windows.net\labfiles` (CL3/CL4 only) in Exercise 2.1, deployed by Intune in Exercise 5.1. Intune Management Extension logs in `C:\ProgramData\Microsoft\IntuneManagementExtension\Logs`
- Intune admin center: intune.microsoft.com · Entra admin center: entra.microsoft.com
- Lab files: [Labfiles folder in this repository](https://github.com/happelm/FL-IntuneTS/tree/main/Labfiles)

## Known issues and feedback

Known issues, workarounds and corrections are tracked in the [Issues](https://github.com/happelm/FL-IntuneTS/issues) tab. If something in a lab does not work as described, check the open issues first, then open a new one with the lab number and the step.

## Contributing

Trainers and participants may fork this repository. Pull requests are welcome and are merged after review.
