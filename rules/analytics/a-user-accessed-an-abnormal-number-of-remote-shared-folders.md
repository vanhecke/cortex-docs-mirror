# A user accessed an abnormal number of remote shared folders

ID: analytics/a-user-accessed-an-abnormal-number-of-remote-shared-folders
Severity: Informational
Type: analytics
MITRE: Data from Network Shared Drive (T1039)
Tactics: Collection (TA0009)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Threat Module
Tags: Data Detection & Response

A user accessed an abnormal number of remote shared folders. This might indicate an attempt to collect data before exfiltration.

## Goal

Collect valuable data about the organization for exfiltration purposes.

## Response

Check for other suspicious activity made by the user at the time of the event. Inspect the shared folder and verify if the user should have accessed to that folder. Go over the list of files and check if such user should have access to those files.

## Variation 1: A user accessed an abnormal number of remote shared folders for the first time

Name: A user accessed an abnormal number of remote shared folders for the first time
Severity: Low
Description: A user accessed for the first time to an abnormal number of remote shared folders. This might indicate an attempt to collect data before exfiltration.
