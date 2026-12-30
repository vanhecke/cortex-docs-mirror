# Disable Microsoft Defender Antivirus via registry

ID: analytics/disable-microsoft-defender-antivirus-via-registry
Severity: Low
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685)
Tactics: Defense Impairment (TA0112)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

Disable Microsoft Defender Antivirus via registry.

## Goal

Adversary may attempt to disable defender antivirus to execute malicious tools and move through the network without triggering alarms.

## Response

Investigate the process that set or create the registry key.
