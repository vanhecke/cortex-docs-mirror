# Unusual process accessed a web browser history file

ID: analytics/unusual-process-accessed-a-web-browser-history-file
Severity: Low
Type: analytics_bioc
MITRE: Browser Information Discovery (T1217), Data from Local System (T1005), Automated Collection (T1119)
Tactics: Discovery (TA0007), Collection (TA0009)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Sensitive Information Stealing Analytics

An unusual process has accessed a web browser history file.

## Goal

Obtain access to the user's browsing history and steal their contents.

## Response

Determine whether it is legitimate for the process to access web browser history. Analyze the process/application that accessed the file. Check for any other suspicious actions that were performed by the process. Look for unusual access of resources using credentials that may be stored in the above file.

## Variation 1: Unusual process accessed a web browser history file on Linux

Name: Unusual process accessed a web browser history file on Linux
