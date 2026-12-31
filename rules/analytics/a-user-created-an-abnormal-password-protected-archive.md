# A user created an abnormal password-protected archive
Sev: Informational
Tactic: Collection (TA0009)
Tech: Archive Collected Data: Archive via Utility (T1560.001); Data Staged (T1074)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Threat Module
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-user-created-an-abnormal-password-protected-archive

## Description

A user created an abnormal password-protected archive using an archive program.

## Attacker's goals

Collect data and stage it on an endpoint in the organization.

## Investigative actions

Check whether the command line executed is normal for the process and user performing it. Check whether the process that created the archive creates network connections as well. Check whether other users in the organization used the same process for password-protected archive file creation.
