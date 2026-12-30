# Possible Persistence via group policy Registry keys

ID: analytics/possible-persistence-via-group-policy-registry-keys
Severity: Medium
Type: analytics_bioc
MITRE: Boot or Logon Autostart Execution: Registry Run Keys / Startup Folder (T1547.001)
Tactics: Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

Group Policy registry keys were read during system startup. This behavior may indicate a persistence mechanism that triggers on reboot to execute malicious code.

## Goal

Establish persistence on the host using Windows Group Policy mechanisms.

## Response

Inspect the registry keys and determine which process or command is configured to run. Verify whether the executing process is benign and expected as part of normal system behavior.
