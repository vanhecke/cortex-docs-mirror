# Discovery of host users via WMIC

ID: analytics/discovery-of-host-users-via-wmic
Severity: Informational
Type: analytics_bioc
MITRE: System Owner/User Discovery (T1033)
Tactics: Discovery (TA0007)
Data sources: XDR Agent

Attackers may use wmic.exe to list the users of a host, and potentially its owner.

## Goal

Attackers can attempt to use the command to discover host users and enumerate a huge amount of information.

## Response

Verify whether the command that was executed is benign or normal for the host and/or user performing it (for example, it may be an IT script).
