# Unusual process accessed FTP Client credentials

ID: analytics/unusual-process-accessed-ftp-client-credentials
Severity: Low
Type: analytics_bioc
MITRE: Unsecured Credentials: Credentials In Files (T1552.001)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Credentials Grabbing Analytics

An unusual process has accessed a third-party FTP client's credential file.

## Goal

Obtain access to passwords stored in the FTP client.

## Response

Determine whether it is legitimate for the process to access FTP passwords directly. Analyze the process/application that accessed the credentials. Check for any other suspicious actions that were performed by the process. Look for unusual access to resources using credentials cached in the FTP client.
