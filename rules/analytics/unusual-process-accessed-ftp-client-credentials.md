# Unusual process accessed FTP Client credentials
Sev: Low
Tactic: Credential Access (TA0006)
Tech: Unsecured Credentials: Credentials In Files (T1552.001)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Credentials Grabbing Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-process-accessed-ftp-client-credentials

## Description

An unusual process has accessed a third-party FTP client's credential file.

## Attacker's goals

Obtain access to passwords stored in the FTP client.

## Investigative actions

Determine whether it is legitimate for the process to access FTP passwords directly. Analyze the process/application that accessed the credentials. Check for any other suspicious actions that were performed by the process. Look for unusual access to resources using credentials cached in the FTP client.
