# Rare MS-Update Server was detected

ID: analytics/rare-ms-update-server-was-detected
Severity: Informational
Type: analytics_bioc
MITRE: Trusted Relationship (T1199)
Tactics: Initial Access (TA0001)
Data sources: Palo Alto Networks Firewall EAL Logs

The endpoint requested an MS-Update operation from a rare update server.

## Goal

The Windows Server Update Services enable machines to discover and download software updates from a dedicated update server. Attackers may use the MS-Update protocol to execute unauthorized code through Microsoft binaries.

## Response

Inspect the legitimacy of the server as a WSUS functioning server. Verify that your MS-Update network routine is HTTPS enforced* Verify that this MS-Update server is not a newly deployed server as part of a legitimate IT activity.

## Variation 1: Rare MS-Update Server was detected
