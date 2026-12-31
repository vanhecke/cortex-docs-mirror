# Microsoft Office adds a value to autostart Registry key
Sev: Low
Tactic: Persistence (TA0003)
Tech: Boot or Logon Autostart Execution: Registry Run Keys / Startup Folder (T1547.001)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/microsoft-office-adds-a-value-to-autostart-registry-key

## Description

Microsoft Office adds a value to a registry entry (run keys, startup folders) to establish persistence.

## Attacker's goals

Gain persistence on the host using the Window's autostart Mechanism.

## Investigative actions

Check the registry key and determine what process it'll run. Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.
