# Microsoft Office adds a value to autostart Registry key

ID: analytics/microsoft-office-adds-a-value-to-autostart-registry-key
Severity: Low
Type: analytics_bioc
MITRE: Boot or Logon Autostart Execution: Registry Run Keys / Startup Folder (T1547.001)
Tactics: Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

Microsoft Office adds a value to a registry entry (run keys, startup folders) to establish persistence.

## Goal

Gain persistence on the host using the Window's autostart Mechanism.

## Response

Check the registry key and determine what process it'll run. Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.
