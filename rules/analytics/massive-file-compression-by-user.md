# Massive file compression by user
Sev: Informational
Tactic: Collection (TA0009)
Tech: Archive Collected Data: Archive via Utility (T1560.001); Data Staged (T1074)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Threat Module
ActP: 14 Days
TestP: 3 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/massive-file-compression-by-user

## Description

Multiple archive files were created by a user. This might indicate an attempt to stage data before exfiltration.

## Attacker's goals

Stage data on an endpoint in the organization.

## Investigative actions

Check for any other suspicious activity related to the host and the user involved in the alert.
