# Massive file compression by user

ID: analytics/massive-file-compression-by-user
Severity: Informational
Type: analytics
MITRE: Archive Collected Data: Archive via Utility (T1560.001), Data Staged (T1074)
Tactics: Collection (TA0009)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Threat Module

Multiple archive files were created by a user. This might indicate an attempt to stage data before exfiltration.

## Goal

Stage data on an endpoint in the organization.

## Response

Check for any other suspicious activity related to the host and the user involved in the alert.
