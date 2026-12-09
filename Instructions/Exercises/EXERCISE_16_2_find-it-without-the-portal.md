---
redirect_from:
  - /Instructions/Labs/LAB_16_1_partner-breaks-you-fix.html
  - /Instructions/Exercises/EXERCISE_16_1_partner-breaks-you-fix.html
title: 'Exercise 16.2 – Find it without the portal'
lab:
    title: 'Exercise 16.2 – Find it without the portal'
    module: 'Day 3 – Automating Intune operations'
---

# Exercise 16.2 – Find it without the portal

**Estimated time:** 40 minutes

> **Draft:** This exercise is new and its scenarios are still being tested. If a step behaves differently, tell the trainer.

**Goal:** Track down a fault you know nothing about with the tools of this course: scope first, then the layers on the client, then the evidence. Do it without the Intune admin center. This is the final case of the course.

**Starting point:** You work in pairs. Each of you draws a scenario card from the trainer. Each card describes one Intune object with exactly one wrong setting. You build it for your partner's CL3 while your partner builds one for yours. Keep your card to yourself.

**The rule:** from step 3 on, find the cause without opening the Intune admin center. Use the scripts in `C:\Toolbox`, Graph Explorer, the Intune Debug Toolkit and the logs on CL3. Open the portal only at the end, to confirm what you found.

**Exception for this exercise:** you assign an object to your partner's group. This is the only time in the course that you touch another participant's group.

1. Build the object exactly as your card describes, name it `flaneX-Case`, and assign it to your partner's group as the card says (`studentYdevices` or `studentYusers`).
2. Give your partner only the helpdesk ticket from your card, not the settings.
3. Read the ticket you received and sync CL3. Start with scope: which objects reach CL3 now that didn't before? Open Windows PowerShell in `C:\Toolbox`:

   ```powershell
   PowerShell.exe -ExecutionPolicy Bypass -File .\Get-IntunePolicyAssignmentsByGroup.ps1 -DeviceName CL3-yourname -ExportCsv
   ```

4. Find the new object and its type. Read its settings with Graph Explorer (Exercise 12.1) or with a script you write in the style of Exercise 16.1.
5. Follow the object on CL3 with the logs and the Intune Debug Toolkit (Exercise 10.1). Compare with what your own objects logged on Days 1 and 2.
6. Write down the root cause, the evidence (log line, registry value, Graph property or script output) and the fix.
7. Now open the Intune admin center and confirm your finding. Then check it against your partner's card, and with the trainer.
8. Delete your `flaneX-Case`.

### Checkpoint

- [ ] Root cause, evidence and fix are written down and match your partner's card
- [ ] The device view from the toolbox revealed the new object
- [ ] You found the cause before you opened the admin center, or you can say exactly which question made you open it
- [ ] `flaneX-Case` is deleted

<details markdown="1">
<summary>Hint 1 – where to start</summary>

Put the device view CSV next to the one from Exercise 12.1. The new row is your partner's object, and its type tells you which log to open. The log map is in the [Appendix](../Appendix.html#log-map).

</details>

<details markdown="1">
<summary>Hint 2 – compare with known-good</summary>

Open the same log for your own object from Exercise 5.1, 6.1 or 4.1 and find the first line where your partner's object behaves differently.

</details>

<details markdown="1">
<summary>Hint 3 – read the object, not the result</summary>

Graph returns every setting of the object. Compare them with your own working object of the same type: exactly one setting differs.

</details>

### Good to know

- **Timing:** your partner's object reaches CL3 like any other assignment, after a sync. An app arrives within minutes.
- **Remediations:** a remediation runs on its schedule. An IME restart doesn't run it, so ask your partner to start **Run remediation** on your CL3 if `HealthScripts.log` shows nothing.

**Background:** In real life, nobody tells you the cause. You know what healthy looks like, and the first deviation shows you where to look. The portal is one view of the evidence, and not always the fastest one.
