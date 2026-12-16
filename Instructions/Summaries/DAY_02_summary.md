---
title: 'Day 2 summary – Troubleshooting apps, compliance and support'
---

# Day 2 summary – Troubleshooting apps, compliance and support

> This page recaps the lessons of Day 2 in the order of the slides, with the sources behind each statement. It is not a transcript. Points labeled "trainer's field experience" or "community" don't come from Microsoft documentation.

## At a glance

- Apps and scripts break in the Intune Management Extension (IME), not in MDM. Open `IntuneManagementExtension.log` first, then the component log it points to.
- Installed is the detection rule's verdict, not the installer's exit code.
- A script sees what its context (user or System) and host (32- or 64-bit) let it see – test it in the same setup.
- Only exit 1 from the detection script starts a remediation.
- Intune judges compliance, Entra ID enforces access. The sign-in log names the policy that blocked.
- Without a PRT there is no SSO; `klist` with a cloud TGT proves Microsoft Entra Kerberos.
- Retire or delete on an Entra joined, BitLocker-protected device suspends BitLocker – back up keys first.

## Lesson 5 – App deployment and the Intune Management Extension

- **Two channels on one device:** the MDM client handles configuration and LOB apps; the IME runs what MDM can't – PowerShell scripts, remediations, Win32 and Store apps, custom compliance scripts. Intune installs the IME as soon as one of these targets the user or the device.
- **What wakes the IME:** a change or Sync (IC3 push, within minutes), the 60-minute required-app timer as safety net, a full check-in every 8 hours, a service start, Company Portal sync. The IME repairs itself against `HealthCheck.xml` and writes `ClientHealth.log`.
- **Which IME log:**

| Log | Answers |
|---|---|
| `IntuneManagementExtension.log` | Check-in, which policies arrived, hand-over to components |
| `AppWorkload.log` | Win32 and Store apps: download, install, detection, reporting |
| `AppActionProcessor.log` | Which action the IME decided for an app |
| `AgentExecutor.log` | Platform scripts: command line, exit code, output |
| `HealthScripts.log` | Remediations |

- **Longer history (community):** `HKLM\SOFTWARE\Microsoft\IntuneWindowsAgent\Logging` – `LogMaxHistory`, `LogMaxSize` (bytes), as strings.
- **A Win32 app on the client:** policy → dependencies → detection → requirements → download to Incoming → validate, decrypt, unzip (Staging, Staged) → install → exit code → restart behavior → detection again → state message to Intune.
- **State in the registry (community):** `HKLM\SOFTWARE\Microsoft\IntuneManagementExtension\Win32Apps`, under the user's Entra object ID or all zeros for device-targeted apps. Retries follow the Global Retry Schedule: 3 times 5 minutes apart, then every 24 hours (unofficial, confirmed in the trainer's lab).
- **App protection and app configuration:** app protection policies only take effect on users. Configure each app config key through one channel only – managed devices (MDM) or managed apps (MAM); Learn defines no precedence.
- **Apple Account sign-in:** a Managed Apple Account on a supervised device can browse the App Store but not download; deploy apps as VPP device licenses.
- **Exercise 5.1** followed `flaneX-CMTrace` from assignment to Installed in `AppWorkload.log`, the registry and the portal.

Sources: Microsoft Learn – [Intune management extension (Win32 app management)](https://learn.microsoft.com/intune/device-management/tools/management-extension-windows) · [Troubleshoot Win32 app issues](https://learn.microsoft.com/intune/app-management/deployment/troubleshoot-win32) · [App protection policies overview](https://learn.microsoft.com/intune/app-management/protection/overview) · [App configuration policies](https://learn.microsoft.com/intune/app-management/configuration/overview). Community: [msendpointmgr.com – Win32 app state messages demystified](https://msendpointmgr.com/2023/08/28/win32-app-state-messages-demystified/); anoopcnair.com – Win32 app troubleshooting.

## Lesson 6 – Scripts and remediations

- **Platform scripts:** logged-on credentials Yes = user context, No = System; 32-bit host unless "Run script in 64-bit PowerShell host" = Yes (registry writes land in WOW6432Node); run once, again only when script or policy changes; timeout 30 minutes, smaller than 200 KB; failed scripts retry at the next three IME check-ins, then stop.
- **AgentExecutor** sets the execution policy to AllSigned (signature check Yes) or Bypass (No). Result in `HKLM\SOFTWARE\Microsoft\IntuneManagementExtension\Policies` and in `AgentExecutor.log`.
- **Remediations:** the remediation script runs only after detection exits with 1; any other exit code or empty output means "issue not found". Output up to 2,048 characters, UTF-8, no reboots. Schedule once, hourly or daily; Run remediation on demand needs the device online. Licensing: Windows Enterprise E3/E5, Education A3/A5 or VDA.
- **Typical ticket:** the detection script writes output but exits 0 – the remediation never starts.
- **Exercise 6.1** followed `flaneX-Folder` in `AgentExecutor.log` and `flaneX-Reg` in `HealthScripts.log`: issue found, fixed, detected again.

Sources: Microsoft Learn – [Use PowerShell scripts on Windows devices in Intune](https://learn.microsoft.com/intune/device-management/tools/run-powershell-scripts-windows) · [Remediations](https://learn.microsoft.com/intune/device-management/tools/deploy-remediations).

## Lesson 7 – Compliance and Conditional Access

- **Settings that catch you out:** "Mark devices with no compliance policy assigned as" defaults to Compliant – set Not compliant when you use Conditional Access. Compliance status validity period 30 days (1–120): a device that doesn't report turns noncompliant. Windows offers client-driven evaluation (preview).
- **Intune evaluates, Entra ID enforces:** the compliance state is written to the Entra device object; Conditional Access only reads it there.
- **Tracing a block:** Entra admin center → Sign-in logs, filter on the user and Conditional Access = Failure. The Conditional Access tab names the policy, Device info shows what Entra knew, Troubleshoot event and What If help further. Error 53000 = DeviceNotCompliant, 53001 = DeviceNotDomainJoined, 53003 = BlockedByConditionalAccess. Empty device info: the browser didn't pass the device identity (Edge signed in, or Chrome with the Microsoft Single Sign On extension).
- **Exercise 7.1** made CL3 noncompliant with `flaneX-MinOS`, showed the block on office.com and repaired it.

Sources: Microsoft Learn – [Device compliance get started](https://learn.microsoft.com/intune/device-security/compliance/overview) · [Troubleshooting sign-in problems with Conditional Access](https://learn.microsoft.com/entra/identity/conditional-access/troubleshoot-conditional-access) · [Conditional Access conditions](https://learn.microsoft.com/entra/identity/conditional-access/concept-conditional-access-conditions).

## Lesson 8 – SSO and Microsoft Entra Kerberos

- **Microsoft Entra Kerberos** issues Kerberos tickets for on-premises resources and Azure Files to Entra joined devices. It needs a Kerberos server object per AD domain (`Get-AzureADKerberosServer`, module AzureADHybridAuthenticationManagement).
- **Windows Hello for Business cloud Kerberos trust:** healthy means `klist` shows a krbtgt from `KERBEROS.MICROSOFTONLINE.COM`.
- **The checks, top to bottom:** `dsregcmd /status` → SSO State: `AzureAdPrt`, `CloudTgt`, `OnPremTgt` YES; Kerberos server object current; `klist` shows the cloud TGT and a service ticket for the file server. Compare with a healthy device.
- **Hybrid join with Entra Kerberos (preview):** hybrid join without AD FS and without Entra Connect device sync; needs a domain controller on Windows Server 2025.
- **Web sign-in** isn't supported on hybrid joined or domain-joined devices.
- **Exercise 8.1** reached the lab files on Azure Files with Windows Hello and no password prompt.

Sources: Microsoft Learn – [Passwordless security key sign-in to on-premises resources](https://learn.microsoft.com/entra/identity/authentication/howto-authentication-passwordless-security-key-on-premises) · [Windows Hello for Business cloud Kerberos trust deployment guide](https://learn.microsoft.com/windows/security/identity-protection/hello-for-business/deploy/hybrid-cloud-kerberos-trust) · [Microsoft Entra Kerberos for hybrid identities on Azure Files](https://learn.microsoft.com/azure/storage/files/storage-files-identity-auth-hybrid-identities-enable) · [Troubleshoot devices by using the dsregcmd command](https://learn.microsoft.com/entra/identity/devices/troubleshoot-device-dsregcmd) · [Hybrid join using Microsoft Entra Kerberos](https://learn.microsoft.com/entra/identity/devices/how-to-hybrid-join-using-microsoft-entra-kerberos) · [Web sign-in for Windows](https://learn.microsoft.com/windows/security/identity-protection/web-sign-in/).

## Lesson 9 – Legacy management conflicts (demo)

- **Which client came first decides the authority:** ConfigMgr first → co-management with authority ConfigMgr, sliders work both ways. Intune first → authority stays Intune, the workload sliders do nothing until the authority is switched.
- **Authority key:** `HKLM\SOFTWARE\Microsoft\DeviceManageabilityCSP\Provider\MS DM Server`, value `ConfigInfo`: 1 = Intune, 2 = Configuration Manager. Setting 2 alone isn't enough – a co-management baseline or compliance trigger must recalculate the workload flags (community).
- **Leaving co-management:** remove the device from the enablement collection, then `ccmsetup.exe /uninstall`; the authority falls back to Intune. If devices stay co-managed, clean up the residue.
- **Group Policy or MDM:** Group Policy wins by default; MDM Wins Over GP flips that for Policy CSP settings. Proof: Blocked Group Policies in `MDMDiagReport.html`.

Sources: Microsoft Learn – [Policy CSP ControlPolicyConflict](https://learn.microsoft.com/windows/client-management/mdm/policy-csp-controlpolicyconflict). Community: Microsoft Community Hub – Co-management settings: Windows Autopilot with co-management.

## Lesson 10 – Support, retire and community tools

- **Remove apps and configurations:** uninstall an app or remove a configuration item on one device, temporarily. Restore brings it back; without Restore it returns after 8–24 hours.
- **RDP to Entra joined devices:** mstsc → Advanced → Use a web account. Conditional Access applies to the app Microsoft Remote Desktop, and the client device must satisfy it.
- **Not every problem is in your tenant:** check service health and the message center before you dig (example: IT773677, a known issue with a security baseline on non-English Windows).
- **Retire, wipe, delete:**

| Action | What it does | Watch out for |
|---|---|---|
| Retire | Removes MDM apps, settings and profiles, keeps personal data; runs at the next check-in | Up to 1,000 per tenant per day |
| Wipe | Factory reset | Up to 500 per tenant per day |
| Delete | Removes the device from Intune now; on Windows it also retires the device | Clean up the Entra object separately |
| Pending forever | The device didn't report before the reset or removal | Confirmed done? Delete the device |

- **BitLocker trap:** deleting or retiring the Intune object of an Entra joined, BitLocker-protected device removes the key protectors and suspends BitLocker. Back up the recovery key and the local admin credentials first.
- **Pause Config Refresh** (Windows 11): Remote actions → Pause Config Refresh, up to 1,440 minutes; pause for 0 minutes to resume. Needs Intune Administrator or Remote tasks/Run Pause Configuration Refresh. Graph beta: `pauseConfigurationRefresh`.
- **Intune Debug Toolkit v3 (community, MSEndpointMgr):** one app with IME Diagnostics, Win32 App Re-run / Inspector, Remediations Reader, SyncML Viewer, MDM event log and more. Exercise 10.1 used it against the objects from Exercises 5.1 and 6.1. It speeds you up – the raw log is still the evidence.
- **Letting AI read a log:** remove tenant IDs, user and device names first; check every answer against the log.

Sources: Microsoft Learn – [Remove apps and configurations](https://learn.microsoft.com/intune/device-management/actions/remove-apps-config) · [Connect to remote Microsoft Entra joined device](https://learn.microsoft.com/windows/client-management/client-tools/connect-to-remote-aadj-pc) · [Device action: retire / delete / wipe](https://learn.microsoft.com/intune/device-management/actions/retire) · [Troubleshooting device actions in Intune](https://learn.microsoft.com/troubleshoot/mem/intune/troubleshoot-device-actions) · [Device action: pause Config Refresh](https://learn.microsoft.com/intune/device-management/actions/pause-config-refresh). Community: MSEndpointMgr – Intune Debug Toolkit.
