# Security tools detection attempt

ID: analytics/security-tools-detection-attempt
Severity: Informational
Type: analytics_bioc
MITRE: Virtualization/Sandbox Evasion (T1497), Virtualization/Sandbox Evasion: System Checks (T1497.001)
Tactics: Stealth (TA0005), Discovery (TA0007)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

A script has executed commands that can be used to detect security tools.

## Goal

Avoid detection by identifying execution alongside security tools that may alert on a malicious script.

## Response

Review the script for additional malicious actions. Check for any additional alerts raised within the same context of the script.
