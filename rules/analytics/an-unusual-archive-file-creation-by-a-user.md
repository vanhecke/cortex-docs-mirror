# An unusual archive file creation by a user
Sev: Informational
Tactic: Collection (TA0009)
Tech: Archive Collected Data: Archive via Utility (T1560.001); Data Staged (T1074)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Threat Module
ActP: 14 Days
TestP: N/A (single event)
DedupP: 3 Days
src: analytics-alerts/alerts-by-name/an-unusual-archive-file-creation-by-a-user

## Description

An archive file was created by a user who doesn't usually create such files. This might indicate an attempt to stage data before exfiltration.

## Attacker's goals

Stage data on an endpoint in the organization.

## Investigative actions

Check for any other suspicious activity related to the host and the user involved in the alert.

## Variations (fields that differ from the rule above)

### A user created an archive file for the first time

**Description:**
A user created an archive file for the first time. This might indicate an attempt to stage data before exfiltration.
