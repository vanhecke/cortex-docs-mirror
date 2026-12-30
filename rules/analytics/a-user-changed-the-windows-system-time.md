# A user changed the Windows system time

ID: analytics/a-user-changed-the-windows-system-time
Severity: Informational
Type: analytics_bioc
MITRE: System Time Discovery (T1124)
Tactics: Discovery (TA0007)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Threat Module

A user changed the Windows system time. This may be indicative of a malicious activity and may affect authentication from the source machine.

## Goal

A malicious insider might change their Windows system time. This action might affect the machine's ability to authenticate to the domain.

## Response

Check for any other suspicious activity related to the host and the user involved in the alert.
