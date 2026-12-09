---
redirect_from:
  - /Instructions/Labs/LAB_13_3_prove-when-it-broke.html
  - /Instructions/Exercises/EXERCISE_13_3_prove-when-it-broke.html
title: 'Exercise 15.1 – Prove when it broke'
lab:
    title: 'Exercise 15.1 – Prove when it broke'
    module: 'Day 3 – Automating Intune operations'
---

# Exercise 15.1 – Prove when it broke

**Estimated time:** 45 minutes

> **Draft:** This exercise is new and has not been run in this environment yet. If a step behaves differently, tell the trainer.

**Goal:** Answer the three questions behind every compliance ticket: what's the state now, since when, and who changed what. Then turn the answer into a dashboard you can send.

**Starting point:** Exercise 14.1 made CL3 noncompliant with `flaneX-Custom Compliance` and fixed it, and that's your incident. The scripts are in `C:\Toolbox` (Exercise 12.1). Open Windows PowerShell in `C:\Toolbox` for all commands.

### Part A – Now: a snapshot with Graph

1. List the report presets and export compliance:

   ```powershell
   PowerShell.exe -ExecutionPolicy Bypass -File .\Export-IntuneReport.ps1 -ListPresets
   PowerShell.exe -ExecutionPolicy Bypass -File .\Export-IntuneReport.ps1 -Preset DeviceCompliance
   ```

   A preset is a ready-made request from `ReportPresets.json`: the report name, a column list and, where needed, a filter. Any other report from the Learn list works with `-ReportName` and `-Select`.
2. Open the newest CSV in a grid and type `CL3-yourname` into the **Filter** box. Read `ComplianceState`, `InGracePeriodUntil` and `LastContact`:

   ```powershell
   $csv = Get-ChildItem .\ReportExports\*.csv | Sort-Object LastWriteTime | Select-Object -Last 1
   Import-Csv -Path $csv.FullName -Delimiter (Get-Culture).TextInfo.ListSeparator | Out-GridView
   ```

3. Export the results of your remediation `flaneX-Baseline` from Exercise 14.1. Copy its ID from the browser address bar:

   ```powershell
   PowerShell.exe -ExecutionPolicy Bypass -File .\Export-IntuneReport.ps1 -Preset RemediationResults -PolicyId <remediation ID>
   ```

   If CL3 isn't in it yet, that's expected: per-device remediation data can follow the overview by a long time.

### Part B – Since when

4. Export the daily counts per compliance state for the whole tenant and open the CSV in a grid the same way:

   ```powershell
   PowerShell.exe -ExecutionPolicy Bypass -File .\Export-IntuneReport.ps1 -Preset DeviceComplianceTrend
   ```

   Filter on the noncompliant state. Can you see today's incident yet?
5. Open the Data Warehouse in Excel. In the Intune admin center, go to Reports → Intune Data warehouse → **Data warehouse** and copy the OData feed URL. In a blank Excel workbook, go to Data → Get Data → From Other Sources → **From OData Feed**, paste the URL and sign in with **Organizational account** as `flaneX`.
6. In the **Navigator**, select the table `devices` → **Load**. Filter on `CL3-yourname` and compare `lastSyncDateTime` with Devices → `CL3-yourname` → **Last check-in** in the portal.

7. *Optional:* chart the trend from the Data Warehouse. In a new workbook, go to Data → Get Data → From Other Sources → **Blank Query** and open the **Advanced Editor**. Paste `C:\Toolbox\DataWarehouse\ComplianceTrend.pq`, replace the value of `FeedUrl` with your feed URL without `?api-version=...`, select **Done** and then **Close & Load**. Insert a line chart and compare it with the CSV from step 4.

### Part C – Who changed what

8. In the Intune admin center, go to Tenant administration → **Audit logs** and filter on the last 24 hours. Find the creation of `flaneX-Custom Compliance` and the on-demand run of `flaneX-Baseline` from Exercise 14.1. Who did what, and when?
9. Get the same from Graph, which lets you script it. In Graph Explorer with method **GET**, replace the date with today's:

   ```text
   https://graph.microsoft.com/v1.0/deviceManagement/auditEvents?$filter=activityDateTime ge 2026-12-09T00:00:00Z&$select=activityDateTime,activityType,componentName,actor,resources&$top=50
   ```

   Find your own changes from today. Then narrow the query by adding ` and componentName eq 'DeviceConfiguration'` or ` and componentName eq 'MobileApp'` to the filter.

### Part D – One page for the team lead

10. Open the [Dashboard builder](../../Labfiles/Builders/dashboard-builder.html){:target="_blank" rel="noopener"} and fill it in:
    - **Dashboard:** title `flaneX Dashboard`, output file `C:\Temp\flaneX-Dashboard.html`
    - **Which devices:** *Device name starts with* `CL3-yourname,CL4-yourname`, or leave it empty for every device your role shows
    - **Tiles, charts, tables:** for example the tile **Stale devices**, the charts **Encryption** and **Ownership**, and the table **Non-compliant devices**

    Check the Graph permissions the script will request, then download `Get-IntuneDashboard.ps1`.
11. Run it from your Downloads folder, not elevated, and sign in as `flaneX`:

    ```powershell
    PowerShell.exe -ExecutionPolicy Bypass -File "$env:USERPROFILE\Downloads\Get-IntuneDashboard.ps1"
    ```

    The dashboard opens in the browser. Compare its numbers with the CSV from step 1.

### Checkpoint

- [ ] The compliance snapshot is saved as CSV and contains CL3
- [ ] The compliance trend is saved as CSV
- [ ] Excel shows the Data Warehouse device list, and you compared `lastSyncDateTime` with the portal
- [ ] The audit log shows your changes from Exercise 14.1 with time and account, in the portal and through Graph
- [ ] Your dashboard opens with the tiles, charts and tables you chose

Complete the table:

| Question | Graph export | Data Warehouse | Audit log | Dashboard |
|---|---|---|---|---|
| Is CL3 compliant right now? | | | | |
| How many devices were noncompliant per day? | | | | |
| Who created the policy that broke it? | | | | |
| What do I send my team lead? | | | | |

### Good to know

- **Daily refresh:** the Data Warehouse and the compliance trend refresh once a day, so a device that was noncompliant for an hour between two snapshots may be missing. Today's incident often shows up only tomorrow.
- **Shared tenant:** the trend and the dashboard contain every participant's device that your role can see.
- **Why Excel uses the Data Warehouse:** Microsoft Graph can't be a Power Query data source, so Excel and Power BI read the Data Warehouse OData feed.
- **Chart library:** the dashboard loads Chart.js from `cdn.jsdelivr.net`. Without internet access, the tiles and tables still show, but the charts stay empty.

<!-- Ported from a lab that ran in the same training tenant (2026-11-22): Graph exports, Data Warehouse via the OData feed dialog in Excel, dashboard builder. Power BI left out on purpose. -->
<!-- VERIFY: componentName value for compliance policies and for Run remediation in auditEvents; Excel installed on CL3 in this pod; DeviceComplianceTrend value of ComplianceState for noncompliant. -->
