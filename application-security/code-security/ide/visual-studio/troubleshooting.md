---
description: Diagnose unreliable scans and resolve errors in the Visual Studio extension.
tags:
  - cortex-cloud
  - appsec
---

# Troubleshooting

### Diagnostic checklist for unreliable scans

1. **Verify connection**: Select More Actions (⋯) > Check Connection.
2. **Confirm scan scope**: Inspect History to verify whether the latest run was a single-file scan or a full project scan.
3. **Inspect output logs**: Check View > Output > Cortex Cloud for CLI execution failures or missing dependencies.
4. **Verify filters**: Ensure category chips are active and **Has Fix** is unselected.
5. **Check Node.js runtime**: Ensure **Node.js v22+** is installed and recognized in the system path (`node --version`).

### Error messages and resolution matrix

| Banner error message                                           | Probable cause                                                | Recommended resolution                                                                  |
| -------------------------------------------------------------- | ------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| Cortex Cloud: no credentials configured...                     | Missing URL, Key ID, or Secret                                | Open settings and enter all required authentication fields                              |
| Cortex Cloud: connection failed...                             | Invalid credentials or API key set to Advanced security level | Verify API key parameters and ensure Standard security level is selected                |
| <p>Cortex Cloud: a scan is already in progress:</p><p><br></p> | A full scan or scan on save is already running                | Wait for the current scan to finish; the Home view shows Scanning... until it completes |
| Cortex Cloud: connection timed out...                          | Network connectivity or firewall restriction                  | Verify network routes to the Cortex Cloud API endpoint                                  |
| Cortex Cloud: scan failed...                                   | CLI error during scan execution                               | Inspect the Output window and run the scan from History with debug logging enabled      |

### Collect support logs

To generate a diagnostic archive:

1. Navigate to **More Actions (⋯) > Collect Support Logs**.
2. Select **Open folder** in the confirmation banner.
3. Locate **cortex-support-\<date>-\<time>.zip** on your Desktop and attach it to your support request.
