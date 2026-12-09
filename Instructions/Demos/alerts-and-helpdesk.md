---
title: 'Demo – Alerts and a helpdesk view'
---

# Demo – Alerts on Intune changes and a browser helpdesk view (Lesson 15)

**Duration:** 15 minutes (alerts 10, helpdesk view 5)

The trainer shows two things that participants can't run in this tenant, because they need an Azure subscription or an app registration. Both build on Exercise 15.1: the export tells you what happened, and an alert tells you as soon as it happens.

## Part A – Alerts on Intune changes

Built with the [Intune alert builder](../../Labfiles/Builders/intune-alert-builder.html). The Intune audit log goes to a Log Analytics workspace, and log search alert rules check it every few minutes and send a mail. A second template checks connectors and tokens once a day (Apple, Managed Google Play, Mobile Threat Defense, Windows Autopilot), with the runbook [`Send-IntuneConnectorStatus.ps1`](https://github.com/happelm/FL-IntuneTS/blob/main/Labfiles/Demos/Send-IntuneConnectorStatus.ps1).

**Why:** Multi Admin Approval stops a change before it happens, but it covers only some object types, and nobody hears about the changes that go through. An alert tells support and security within minutes that a device was wiped, a script changed or a role assignment moved. An expired Apple token never shows up in the audit log, because nobody changed anything, so the daily check turns the connector status page into a mail.

### Prepare (trainer, before the lesson)

1. In the Azure portal, create a Log Analytics workspace in your subscription.
2. In the Intune admin center, go to Reports → **Diagnostic settings** → Add diagnostic setting, select **AuditLogs** and send them to the workspace.
3. Make one change in Intune, wait up to 30 minutes, and run the check query from step 1 of the builder in the workspace under **Logs**.
4. In the builder, enter the workspace resource ID, the region and your mailbox, keep the default events, and deploy `intune-alerts.json`.
5. Optional: in Part B of the builder, download `intune-connector-check.json` and run the PowerShell block step by step. The Graph application permissions for the managed identity go in a separate PowerShell window, because the Az and Microsoft.Graph modules in one session fail with `MissingMethodException`.

### Show

1. The builder on the projector: the events, why each one matters for support, and the threshold (one wipe is a leaver, five in an hour are a problem).
2. The workspace under **Logs**: run the test query from the builder. The rows show who changed what in the last 7 days.
3. Azure portal → Monitor → **Alerts** → **Alert rules**: one rule per event, each with its query, frequency and action group.
4. Trigger one event, for example **Run remediation** on a lab device, and show the mail after the next evaluation.

**Clean up:** delete the resource group, or at least the alert rules and the diagnostic setting. The workspace and every alert rule cost money.

## Part B – A helpdesk view in the browser

[`helpdesk.html`](../../Labfiles/Demos/helpdesk.html) (draft) is a single page for first-level tasks: find a user, pick a device, check compliance, sync, restart, and read the LAPS password. The helpdesk agent signs in with their own account, so Intune RBAC, scope tags and Multi Admin Approval apply, and the audit log shows the agent.

### Prepare (trainer)

1. In the Entra admin center, register an app with the platform **Single-page application** and the redirect URI `https://happelm.github.io/FL-IntuneTS/Labfiles/Demos/helpdesk.html`.
2. Add the delegated Microsoft Graph permissions the page requests: `User.Read`, `User.ReadBasic.All`, `DeviceManagementManagedDevices.Read.All`, `DeviceManagementConfiguration.Read.All`, `DeviceManagementManagedDevices.PrivilegedOperations.All` and `DeviceLocalCredential.Read.All`. Grant admin consent.
3. Open the page and enter the tenant ID and the client ID. Both are stored only in the browser.

### Show

1. Find a participant's user and open CL3: compliance per policy, last sync, primary user.
2. Run **Sync** and show the entry in the audit log under your account.
3. Point out what the page does not do: it has no server and no stored secret, and it can't do more than the agent's role allows.

**Talking point:** this is Exercise 12.1 with a user interface. Every button is one Graph request you already know.
