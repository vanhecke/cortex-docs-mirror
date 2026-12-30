# Unusual process accessed a messaging app's files

ID: analytics/unusual-process-accessed-a-messaging-app-s-files
Severity: Low
Type: analytics_bioc
MITRE: Data from Local System (T1005), Gather Victim Host Information (T1592)
Tactics: Collection (TA0009), Reconnaissance (TA0043)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Sensitive Information Stealing Analytics

An unusual process has accessed files belonging to a messaging app.

## Goal

Obtain access to the user's message history and steal their contents.

## Response

Determine whether it is legitimate for the process to access such files. Analyze the process/application that accessed the file. Check for any other suspicious actions that were performed by the process. Look for unusual access of resources using credentials that may have been associated with the above messaging app.
