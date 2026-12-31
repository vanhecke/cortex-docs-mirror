# A user accessed an abnormal number of remote shared folders
Sev: Informational
Tactic: Collection (TA0009)
Tech: Data from Network Shared Drive (T1039)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Threat Module
Tags: Data Detection & Response
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-user-accessed-an-abnormal-number-of-remote-shared-folders

## Description

A user accessed an abnormal number of remote shared folders. This might indicate an attempt to collect data before exfiltration.

## Attacker's goals

Collect valuable data about the organization for exfiltration purposes.

## Investigative actions

Check for other suspicious activity made by the user at the time of the event. Inspect the shared folder and verify if the user should have accessed to that folder. Go over the list of files and check if such user should have access to those files.

## Variations (fields that differ from the rule above)

### A user accessed an abnormal number of remote shared folders for the first time
Sev: Low

**Description:**
A user accessed for the first time to an abnormal number of remote shared folders. This might indicate an attempt to collect data before exfiltration.
