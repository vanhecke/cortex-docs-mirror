# A user accessed an abnormal number of files on a remote shared folder
Sev: Informational
Tactic: Discovery (TA0007)
Tech: File and Directory Discovery (T1083)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Threat Module
Tags: Data Detection & Response
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-user-accessed-an-abnormal-number-of-files-on-a-remote-shared-folder

## Description

A user remotely accessed an abnormal number of files on a remote shared folder. This might indicate an attempt to collect data before exfiltration.

## Attacker's goals

Collect valuable data about the organization for exfiltration purposes.

## Investigative actions

Check for other suspicious activity made by the user at the time of the event. Go over the list of files and check if such user should have access to those files.
