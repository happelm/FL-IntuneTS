---
title: 'Day 1 summary – Troubleshooting enrollment and configuration'
---

# Day 1 summary – Troubleshooting enrollment and configuration

> This page recaps the lessons of Day 1 in the order of the slides, with the sources behind each statement. It is not a transcript. Points labeled "trainer's field experience" or "community" don't come from Microsoft documentation.

## At a glance

- Size a problem before you open a log: is it the service, how many devices are affected, then one user and one device.
- Walk the five layers bottom up: identity, enrollment, authority, delivery, execution.
- Collect first, then read – and always compare with a healthy device. Your baseline of CL3 is that healthy device.
- Join and enrollment are two layers. One enrollment GUID links registry, scheduled tasks and logs.
- Every admin action passes three RBAC gates: scope tags, role permissions, scope groups. Unassigned policies skip the third.
- Intune decides per setting, not per policy. The registry on the device shows what really applies.

## Lesson 0 – Kickoff and lab orientation

- We don't break devices to learn. We look at how a healthy device behaves and logs, and a deviation shows where to look. Every exercise ends with a checkpoint you can verify yourself.
- One shared training tenant for everybody. You are `flaneX`, your groups are `studentXdevices` and `studentXusers`, and every object you create starts with `flaneX-`. That prefix is the only thing that keeps participants apart.
- Your Entra roles (User Administrator, Authentication Administrator, Cloud Device Administrator) are assigned to your group and scoped to two administrative units: the lab groups and the lab devices of every participant. Touch only your own.
- Your Intune roles: Lab-Reader for Students reads the whole tenant; Lab-Administrator for Students changes only objects with the scope tag Lab-Students and assigns only to the student groups.
- Out of scope: Intune administration, Windows Update/Autopatch and endpoint security policy setup are assumed knowledge; Autopilot troubleshooting and ConfigMgr in depth are not part of the course.

## Lesson 1 – Troubleshooting method and service-side tools

**The device lifecycle is the map.** Enroll (Lesson 3), configure (Lessons 4–6), protect (Lessons 7–8), support and retire (Lesson 10). Method, log files and legacy conflicts (Lessons 1, 2, 9) apply across all phases.

**First question: how big is it?**

1. Is it the service? Tenant administration → Tenant status shows license use, connector status, service health and the message center. A global or regional incident ends the search.
2. How many are affected – one device, one group, the whole tenant? Deployment and device reports show the spread.
3. Then pick one user and one device. The classic time sink is debugging a single device while the cause is tenant-wide.

**The five layers, bottom up:**

| Layer | Question |
|---|---|
| Identity | Is the device joined the way you think? `dsregcmd /status`, PRT |
| Enrollment | Is it in Intune – once? |
| Authority | Who owns the setting – Intune, a co-management workload or Group Policy? |
| Delivery | Did the policy or app arrive? Assignment, filter, sync, report |
| Execution | Did it run correctly? CSP result, IME logs, event log |

- **Troubleshooting + support → Troubleshoot** shows one user with devices, groups, policies, apps, app protection, updates and enrollment restrictions on one page. The Diagnostics tab needs the Collect diagnostics permission.
- **Help and support** in the admin center finds solutions and opens a case; the case history is visible to every admin of the tenant.
- **User-side logs:** Windows Settings → Accounts → Access work or school → Export your management log files (saved to `C:\Users\Public\Documents\MDMDiagnostics`); Company Portal upload on Windows, iOS/iPadOS and Android. Mobile uploads create an incident ID – ask the user for it. iOS/iPadOS and Android keep no logs you can read on the device, so start in the portal.
- **Log Analytics:** Reports → Diagnostics settings streams AuditLogs, OperationalLogs, DeviceComplianceOrg and IntuneDevices to a workspace, storage account or event hub. KQL then answers "noncompliant since when?" and "who changed what?"
- **Field case (anonymized):** remediations for Cloud PCs ran only in the morning because the Cloud PCs were powered off outside active hours. Identity, enrollment and delivery were fine – execution never happened.

Sources: Microsoft Learn – [Use the troubleshooting pane](https://learn.microsoft.com/intune/fundamentals/it-pro-support/help-desk-operators) · [Tenant status](https://learn.microsoft.com/intune/governance/tenant-status) · [Get support](https://learn.microsoft.com/intune/fundamentals/it-pro-support/get-support-admin-center) · [Send Intune log data to Azure Storage, Event Hubs or Log Analytics](https://learn.microsoft.com/intune/governance/integrate-azure-monitor).

## Lesson 2 – Reading Intune log files

- **Order of work:** collect, then read from the event log down to the network trace, and compare every step with a healthy device. A network trace only comes in when every log looks healthy.
- **One log per layer (Windows):**

| Layer | Where to look |
|---|---|
| Identity | `dsregcmd /status` · User Device Registration → Admin |
| Enrollment | Access work or school → Info · `HKLM\SOFTWARE\Microsoft\Enrollments` |
| Delivery | DeviceManagement-Enterprise-Diagnostics-Provider → Admin |
| Execution – policies | `MDMDiagReport.html` · `HKLM\SOFTWARE\Microsoft\PolicyManager\current\device` |
| Execution – apps, scripts | IME logs in `C:\ProgramData\Microsoft\IntuneManagementExtension\Logs` |

- **Collect diagnostics** (corporate-owned Windows 10 1909 or later, Windows 11): arrives about 15 minutes after a sync, kept 28 days, up to 10 per device; a device offline for 24 hours makes the collection fail. No package at all? Check that the firewall allows the upload URLs of your tenant region (`*lmsas.blob.core.windows.net`, listed on Learn). Bulk collection: up to 25 devices.
- **App protection diagnostics** on mobile work without MDM enrollment: Troubleshooting + support → user → Summary → **App protection** (not App protection policy). Device diagnostics must be enabled in Tenant administration.
- **Deep dive:** `mdmdiagnosticstool.exe -area … -zip …` writes the MDM report, registry dump and the Admin event log into one ZIP. SyncML Viewer (community, Oliver Kieselbach) shows the live OMA-DM traffic.
- **Exercise 2.1** built your baseline of CL3 – the reference for every later lesson.

Sources: Microsoft Learn – [Diagnose MDM failures in Windows](https://learn.microsoft.com/windows/client-management/mdm-collect-logs) · [Intune management extension (log list)](https://learn.microsoft.com/intune/device-management/tools/management-extension-windows#intune-management-extension-logs) · [Collect diagnostics](https://learn.microsoft.com/intune/device-management/actions/collect-diagnostics).

## Lesson 3 – Registration, enrollment and RBAC

- **Check per enrollment path:** Entra join – MDM user scope, enrollment restrictions, `dsregcmd /status`; hybrid join with Group Policy – policy applied, EnterpriseMgmt task, events 75/76; iOS/iPadOS – push certificate and ADE token; Android – user-based management only on Android 10 and later.
- **Keeping personal Windows devices out:** Entra join stays open for all users because Autopilot needs it. With MDM user scope = All, every join depends on a successful Intune enrollment; a platform restriction that blocks personally owned Windows devices rejects the enrollment, and the join is rolled back. In the logs you briefly see a successful join.
- **Conditional Access for join and enrollment:** MFA for the user action *Register or join devices*; for the app *Microsoft Intune Enrollment* require MFA **or** a hybrid joined device. MFA alone breaks hybrid join, because that enrollment runs silently.
- **Failed enrollment – check order:** license and MDM user scope, restrictions (platform, personal, device limit), discovery and network (CNAME, TLS inspection, endpoints, clock), co-existence with ConfigMgr and Group Policy.
- **Error codes you will see:** `0x80180014` platform restriction · `0x8018002b` non-routable UPN suffix or MDM user scope None (event 76) · `0x8018000a` already enrolled by another user · `0x8007064c` previously enrolled, cloned image or stale certificate.
- **Joined, not enrolled, no error:** the MDM user scope may have been changed just before the join. While the old scope still applies, Windows sends no enrollment request, and enrollment restrictions are never checked.
- **Exercise 3.1:** `AzureAdJoined` and `AzureAdPrt` YES; the same enrollment GUID in Task Scheduler (EnterpriseMgmt) and in `HKLM\SOFTWARE\Microsoft\Enrollments`.

**RBAC – three gates per admin action:** scope tags (can I see it?), role permissions (may I do it?), scope groups (may I target this group? – checked only when assigning).

| Trap | What happens | Protection |
|---|---|---|
| 1 – New policy, All devices | Scope groups contain All devices → the policy lands on every device; device tags are ignored | Real target groups in every role assignment |
| 2 – Missing scope tag | An unassigned template gets Default; every admin with Default can change or delete it, gate 3 never runs | A scope tag on every object; check the audit log before you assign |
| 3 – Two assignments merge | Same permission category, different tags → permissions merge | Scoped permissions (preview, one-time switch, can't be undone) – fixes trap 3, not trap 2 |

Traps 1–3 are the trainer's field experience, tested in the training tenant. Sources: Microsoft Learn – [Diagnose MDM enrollment](https://learn.microsoft.com/windows/client-management/mdm-diagnose-enrollment) · [Windows automatic enrollment](https://learn.microsoft.com/intune/device-enrollment/windows/enable-automatic-mdm) · [Troubleshoot Windows enrollment errors](https://learn.microsoft.com/troubleshoot/mem/intune/device-enrollment/troubleshoot-windows-enrollment-errors) · [RBAC with Intune](https://learn.microsoft.com/intune/fundamentals/role-based-access-control/overview) · [Scope tags](https://learn.microsoft.com/intune/fundamentals/role-based-access-control/scope-tags).

## Lesson 4 – Policy processing and conflicts

- **Check-in schedule (Windows):** after enrollment every 3 minutes for 15 minutes, then every 15 minutes for 2 hours, then about every 8 hours. Online devices are notified of changes right away (up to a few hours); a maintenance sync runs every 6.5 hours.
- **One Sync, two agents (Microsoft Learn):** Sync in the admin center or in the Company Portal triggers the MDM client and the IME.
- **Push first, timers as safety net (community, Rudy Ooms 2026):** changes and Sync usually arrive within minutes. Platform PowerShell scripts keep their timer unless a Sync triggers them.
- **Sync status pane:** the rows follow the engine on the device – Policies = everything Windows MDM processes (including MSI/LOB apps and web links), Applications and Scripts = what was offered to the IME. Offered isn't installed; the pane is a summary, not a live log.
- **Groups:** user groups follow the user, device groups stay on the device. Exclude wins over include within the same group type; mixing user and device groups across include and exclude isn't supported. Prefer assignment filters over dynamic device groups as exclusions.
- **Scope:** settings marked (User) write to HKCU, others to HKLM. The group decides who gets the policy; the scope decides where it is written.
- **Conflicts per setting:** compliance vs. compliance → most restrictive; profile vs. profile → shown as conflict, resolve by hand; compliance vs. profile → no conflict, but a mismatch makes the device noncompliant. Whether a removed setting reverts depends on the CSP (tattooing).
- **From the portal to the registry:** `PolicyManager\Providers\<enrollment GUID>` holds what Intune sent; `PolicyManager\current\device` holds the merged result.
- **Config Refresh** (DMClient CSP): Windows reapplies MDM policies every 90 minutes by default (30–1,440), also offline. Pause it while you test manual changes.
- **Exercise 4.1** followed one user and one device setting through SyncML Viewer into the registry.

Sources: Microsoft Learn – [Troubleshoot device profiles](https://learn.microsoft.com/troubleshoot/mem/intune/device-configuration/troubleshoot-policies-in-microsoft-intune) · [Assign device profiles](https://learn.microsoft.com/intune/device-configuration/assign-device-profile) · [Filter device properties](https://learn.microsoft.com/intune/fundamentals/filters/ref-device-properties) · [Settings catalog (device vs. user scope)](https://learn.microsoft.com/intune/device-configuration/settings-catalog/#device-scope-vs-user-scope-settings) · [DMClient CSP](https://learn.microsoft.com/windows/client-management/mdm/dmclient-csp) · [Intune management extension (sync)](https://learn.microsoft.com/intune/device-management/tools/management-extension-windows). Community: Patch My PC blog (Rudy Ooms, 2026).
