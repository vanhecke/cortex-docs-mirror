# Scheduled Task hidden by registry modification

ID: analytics/scheduled-task-hidden-by-registry-modification
Severity: Low
Type: analytics_bioc
MITRE: Modify Registry (T1112), Hide Artifacts (T1564)
Tactics: Stealth (TA0005), Defense Impairment (TA0112)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

Attackers may try to hide a Scheduled Task by deleting the Scheduled Task's software descriptor (SD) value in the registry.

## Goal

Adversaries may hide their malicious Scheduled Task to evade detection.

## Response

Check the appropriate Scheduled Task to verify its legitimacy. You can also check the executing executable to verify its purpose.
