# A user created an abnormal password-protected archive

ID: analytics/a-user-created-an-abnormal-password-protected-archive
Severity: Informational
Type: analytics_bioc
MITRE: Archive Collected Data: Archive via Utility (T1560.001), Data Staged (T1074)
Tactics: Collection (TA0009)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Threat Module

A user created an abnormal password-protected archive using an archive program.

## Goal

Collect data and stage it on an endpoint in the organization.

## Response

Check whether the command line executed is normal for the process and user performing it. Check whether the process that created the archive creates network connections as well. Check whether other users in the organization used the same process for password-protected archive file creation.
