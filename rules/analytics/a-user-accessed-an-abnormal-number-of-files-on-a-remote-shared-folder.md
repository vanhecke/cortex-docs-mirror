# A user accessed an abnormal number of files on a remote shared folder

ID: analytics/a-user-accessed-an-abnormal-number-of-files-on-a-remote-shared-folder
Severity: Informational
Type: analytics
MITRE: File and Directory Discovery (T1083)
Tactics: Discovery (TA0007)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Threat Module
Tags: Data Detection & Response

A user remotely accessed an abnormal number of files on a remote shared folder. This might indicate an attempt to collect data before exfiltration.

## Goal

Collect valuable data about the organization for exfiltration purposes.

## Response

Check for other suspicious activity made by the user at the time of the event. Go over the list of files and check if such user should have access to those files.
