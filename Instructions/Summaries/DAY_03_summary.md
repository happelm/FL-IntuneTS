---
title: 'Day 3 summary – Automating Intune operations'
---

# Day 3 summary – Automating Intune operations

> This page recaps the lessons of Day 3 in the order of the slides, with the sources behind each statement. It is not a transcript. Points labeled "trainer's field experience" or "community" don't come from Microsoft documentation.

## At a glance

- Every admin center blade is a Microsoft Graph call – you can make the same call yourself, for all devices at once.
- One device has three IDs: Intune device ID, device ID (`dsregcmd`) and Entra object ID. Mixing them up is a classic dead end.
- Delegated sign-in: a script can do what you can do, no more. App-only ignores Intune RBAC and scope tags.
- A script that writes needs a dry run (`-WhatIf`), a log and an undo. The audit log proves every write.
- Compliance reports and gates access; a remediation fixes. Test discovery script and JSON locally before you upload.
- Now = export job, since when = trend report or Data Warehouse, who = audit log.
- AI drafts, you verify – before you run anything.

## Lesson 12 – Ask Intune with Microsoft Graph

**Three ways in:**

| Way | Use it to |
|---|---|
| Admin center + F12 | See the request a blade sends (Network tab, filter on `graph`) – most Intune blades use `/beta` |
| Graph Explorer | Try a request with your account, see the permissions and the code snippet. Press Enter after pasting a new URL. |
| Graph PowerShell SDK | `Connect-MgGraph` signs in, `Invoke-MgGraphRequest` sends any request; use `-OutputType PSObject` |

- **First questions of a case:** `managedDevices?$filter=deviceName eq …` (which device, which IDs) · `devices?$filter=displayName eq …` (leftover Entra objects) · `devices/{Entra object id}/transitiveMemberOf` (groups, nested) · `managedDevices/{id}/deviceCompliancePolicyStates` (state) · `deviceManagement/auditEvents` (what changed).
- **Who signs in:**

| Sign-in | Permissions | Use for |
|---|---|---|
| Delegated | Scopes combined with your Intune role and scope tags | Tools you run by hand – all exercises |
| App-only with certificate | Application permissions, tenant-wide | Scheduled jobs on a server you control |
| App-only with secret | Same | Avoid – secrets leak and expire |
| Managed identity | App roles assigned to the identity | Azure Automation, Functions – no secret |

  Multi Admin Approval still applies to app-only calls.
- **Windows blocks scripts by default,** including the module files of the Graph SDK: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.
- **The toolbox** (`C:\Toolbox`): `Get-IntunePolicyAssignmentsByGroup.ps1 -DeviceName` (what hits this device, transitively, plus All devices), `Find-UnassignedIntuneObjects.ps1` (objects that reach nobody), `Export-IntuneReport.ps1` (admin center reports as CSV). Read the first 100 lines of a script before you run it.
- **Exercise 12.1** took one question from the admin center through Graph Explorer into PowerShell and answered it for CL3 with the toolbox.

Sources: Microsoft Learn – [Use Graph Explorer](https://learn.microsoft.com/graph/graph-explorer/graph-explorer-overview) · [Get started with the Microsoft Graph PowerShell SDK](https://learn.microsoft.com/powershell/microsoftgraph/get-started) · [Use Microsoft Graph PowerShell authentication commands](https://learn.microsoft.com/powershell/microsoftgraph/authentication-commands) · [Use app-only authentication with the Microsoft Graph PowerShell SDK](https://learn.microsoft.com/powershell/microsoftgraph/app-only) · [Use Multi Admin Approval with the Microsoft Graph API](https://learn.microsoft.com/intune/fundamentals/role-based-access-control/multi-admin-approval-graph-api).

## Lesson 13 – Change at scale, safely

- **Rules for a script that writes:** read scopes first, ReadWrite only where needed; show the tenant and ask before writing; `ShouldProcess` gives `-WhatIf` and `-Confirm`; log every write with old and new value; follow `@odata.nextLink`; retry on HTTP 429 after `Retry-After`; v1.0 where possible, mark beta.
- **Intune throttling (examples, per 20 seconds, tenant / app):** devices and scripts 400 / 200 writes and 4,000 / 2,000 requests; RBAC, enrollment and resource access 200 / 100 writes. Report export jobs: 8 per user per minute, 100 per tenant per minute. Check the current table before a large run.
- **Dry run, apply, undo:** `Rename-IntunePolicies.ps1 -OldPrefix … -NewPrefix … -WhatIf`, then without `-WhatIf` (CSV log), then `-UndoCsv <log>`. The audit log shows every rename with your account. In the shared tenant, your prefix is your protection – the scope tag doesn't separate participants.
- **Graph doesn't set your scope tag** the way the admin center does – a script that creates objects must set `roleScopeTagIds` itself.
- **Three ways to ship a Win32 app:** portal (IntuneWinAppUtil and upload by hand), a script pipeline (once per app folder with `app.json`), the Enterprise App Catalog (Microsoft packages, needs EAM).
- **What the pipeline does in Graph:** package with IntuneWinAppUtil and read the encryption info → POST `mobileApps` (`win32LobApp`) with detection, requirements and return codes → content version, file entry, upload to the Azure Storage SAS URI, commit → set `committedContentVersion`, scope tag, assignment. The upload has to wait for the SAS URI and the commit state – that is where home-made scripts fail.
- **MSI vs. setup.exe:** the pipeline reads product code and version from an MSI; for setup.exe you supply silent switches, uninstall command and detection rule. The IME is a 32-bit process – write uninstall paths in full.
- **Exercises 13.1 and 13.2:** rename with dry run and undo; 7-Zip as Win32 app with one script call (VLC as setup.exe if time permits).

Sources: Microsoft Learn – [Paging Microsoft Graph data in your app](https://learn.microsoft.com/graph/paging) · [Microsoft Graph throttling guidance](https://learn.microsoft.com/graph/throttling) · [Microsoft Graph service-specific throttling limits](https://learn.microsoft.com/graph/throttling-limits) · [Win32 app management](https://learn.microsoft.com/intune/app-management/deployment/win32) · [Graph win32LobApp resource type](https://learn.microsoft.com/graph/api/resources/intune-apps-win32lobapp?view=graph-rest-1.0).

## Lesson 14 – Generate, don't hand-write

| | Custom compliance | Remediation |
|---|---|---|
| Job | Discover values, compare them with rules | Detect a problem and fix it |
| Files | Discovery script + JSON rules | Detection + optional remediation script |
| Changes the device | No | Yes, after exit 1 |
| Conditional Access | Part of the compliance state | No |
| User sees | Remediation text from the JSON in Company Portal | – |

- **Custom compliance, three parts:** the discovery script returns one line of JSON as its last line (`ConvertTo-Json -Compress`) and needs the Default scope tag; the JSON rules name `SettingName`, `DataType`, `Operator`, `Operand` (`en_US` required, up to 100 rules); the IME evaluates every 8 hours and on Check status in Company Portal. Output over 2,048 characters is cut off – error 65009.
- **Trainer's field experience:** assign custom compliance to device groups – with a user group, evaluation happened only while that user was signed in.
- **Builders** (Labfiles → Builders): custom compliance builder (discovery script + JSON), remediation builder (detection + remediation), dashboard builder, Intune alert builder. They run in the browser and send nothing anywhere. Review what they generate.
- **Portal, script or Device query:** the portal for one object now; a toolbox script for all objects at once; Device query for the live state of one device (registry, services, event logs, files, processes – device online, 15 queries per minute; `WindowsEvent` needs the log name in quotes).
- **Exercise 14.1:** detect, enforce, prove – `HKLM\SOFTWARE\flaneX\Baseline` checked by custom compliance, fixed by a remediation, proven with Device query.

Sources: Microsoft Learn – [Remediations](https://learn.microsoft.com/intune/device-management/tools/deploy-remediations) · [Custom compliance settings](https://learn.microsoft.com/intune/device-security/compliance/custom-settings) · [Custom compliance discovery scripts](https://learn.microsoft.com/intune/device-security/compliance/create-custom-script) · [Custom compliance JSON files](https://learn.microsoft.com/intune/device-security/compliance/create-custom-json) · [Device query](https://learn.microsoft.com/intune/advanced-analytics/device-query) · [Intune data platform schema](https://learn.microsoft.com/intune/advanced-analytics/ref-data-platform-schema).

## Lesson 15 – Report, monitor, alert

| Source | What you get | Use it for |
|---|---|---|
| Admin center reports | Current state; few trend reports | Daily work |
| Graph exportJobs | Admin center reports as CSV; history only where the report has it | Exports, input for scripts |
| Graph resources | Policies, apps, devices, assignments; no history | Automation, inventory |
| Data Warehouse (OData) | Daily snapshot; facts about 30 days, device history 60 days | Trends in Excel and Power BI |
| Log Analytics | Audit, operational, devices, compliance | Change audit, alerts, workbooks |

- **Export jobs:** always select the columns – Microsoft recommends not to automate on the default columns.
- **Data Warehouse:** refreshed once a day; Excel and Power BI read the OData feed (Graph can't be a Power Query source); needs the Intune role permission Intune data warehouse; RBAC scope tags stop there.
- **Log Analytics tables:** `IntuneAuditLogs` and `IntuneOperationalLogs` near real time; `IntuneDeviceComplianceOrg` and `IntuneDevices` every 24 hours with up to 48 hours delay. Enable diagnostic settings at least two days before you need the data.
- **Demo – alerts and a helpdesk view:** the Intune alert builder turns audit events into log search alerts with mail; a daily runbook with a managed identity checks connectors and tokens; the helpdesk page uses delegated Graph, so RBAC, scope tags and Multi Admin Approval apply. Multi Admin Approval prevents, alerts report.
- **Exercise 15.1** answered now, since when and who for CL3 and built a dashboard with the dashboard builder.

Sources: Microsoft Learn – [Export Intune reports using Graph APIs](https://learn.microsoft.com/intune/device-management/reports/export-graph-apis) · [Intune Data Warehouse data model](https://learn.microsoft.com/intune/developer/data-warehouse/ref-data-model) · [Connect to the Data Warehouse with Power BI](https://learn.microsoft.com/intune/developer/data-warehouse/connect-power-bi) · [Send Intune log data to Azure Monitor](https://learn.microsoft.com/intune/governance/integrate-azure-monitor) · [Azure Monitor tables for Intune](https://learn.microsoft.com/azure/azure-monitor/reference/tables-category) · [Use access policies to require multi admin approval](https://learn.microsoft.com/intune/fundamentals/role-based-access-control/multi-admin-approval).

## Lesson 16 – Scripts with AI and the final case

- **Which AI sees what:** Copilot Chat (Basic) knows the web and what you paste – no tenant data. Copilot in Intune uses tenant data and writes KQL for Device query (trainer demo, paid capacity). Community MCP servers for Graph call Graph with your sign-in – your risk. Never paste passwords, tokens, tenant IDs or user data.
- **Prompt pattern:** goal, interface (`Invoke-MgGraphRequest`, no other Graph modules), permissions (delegated, read-only, every scope named), safety (only GET, paging), output (CSV, `;`, UTF-8).
- **Prove it before you run it:** `Invoke-ScriptAnalyzer`; `Find-MgGraphCommand -Uri … -Method GET` and the Graph reference for endpoint and permission; Graph Explorer for the response shape; search for POST, PATCH, PUT, DELETE and ReadWrite scopes; compare one result with the portal. Typical AI errors: beta-only endpoints, invented properties, no paging loop, write scopes "to be safe".
- **Final case (Exercise 16.2):** scope first, then the layers on the client, then the evidence – without the admin center. Root cause, the line or value that proves it, and the fix.

Sources: Microsoft Learn – [Microsoft 365 Copilot Chat overview](https://learn.microsoft.com/copilot/plan/copilot-overview) · [Microsoft Copilot in Intune](https://learn.microsoft.com/intune/copilot/) · [Find-MgGraphCommand](https://learn.microsoft.com/powershell/module/microsoft.graph.authentication/find-mggraphcommand).
