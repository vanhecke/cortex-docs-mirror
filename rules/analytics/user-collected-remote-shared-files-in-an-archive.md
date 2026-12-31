# User collected remote shared files in an archive
Sev: Low
Tactic: Collection (TA0009)
Tech: Archive Collected Data: Archive via Utility (T1560.001); Data Staged (T1074)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Threat Module
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/user-collected-remote-shared-files-in-an-archive

## Description

Multiple files from remote shares were archived in a local file. This may indicate collection of data and staging before exfiltration.

## Attacker's goals

Collect data and stage it on an endpoint in the organization.

## Investigative actions

Check whether the process that created the archive creates network connections as well. Check whether other users in the organization used the same process for remote archive file activity.
