# An unusual archive file creation by a user

ID: analytics/an-unusual-archive-file-creation-by-a-user
Severity: Informational
Type: analytics_bioc
MITRE: Archive Collected Data: Archive via Utility (T1560.001), Data Staged (T1074)
Tactics: Collection (TA0009)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Threat Module

An archive file was created by a user who doesn't usually create such files. This might indicate an attempt to stage data before exfiltration.

## Goal

Stage data on an endpoint in the organization.

## Response

Check for any other suspicious activity related to the host and the user involved in the alert.

## Variation 1: A user created an archive file for the first time

Name: A user created an archive file for the first time
Description: A user created an archive file for the first time. This might indicate an attempt to stage data before exfiltration.
