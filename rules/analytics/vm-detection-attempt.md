# VM Detection attempt

ID: analytics/vm-detection-attempt
Severity: Informational
Type: analytics_bioc
MITRE: Virtualization/Sandbox Evasion: System Checks (T1497.001)
Tactics: Stealth (TA0005), Discovery (TA0007)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

A script has executed commands that can be used to detect VM environments.

## Goal

Avoid malware analysis by identifying execution from within sandboxes and virtual machines.

## Response

Review the script for additional malicious actions. Check for any additional alerts raised within the same context of the script.
