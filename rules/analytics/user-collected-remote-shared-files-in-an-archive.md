# User collected remote shared files in an archive

ID: analytics/user-collected-remote-shared-files-in-an-archive
Severity: Low
Type: analytics
MITRE: Archive Collected Data: Archive via Utility (T1560.001), Data Staged (T1074)
Tactics: Collection (TA0009)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Threat Module

Multiple files from remote shares were archived in a local file. This may indicate collection of data and staging before exfiltration.

## Goal

Collect data and stage it on an endpoint in the organization.

## Response

Check whether the process that created the archive creates network connections as well. Check whether other users in the organization used the same process for remote archive file activity.
