# A rare FTP user has been detected on an existing FTP server

ID: analytics/a-rare-ftp-user-has-been-detected-on-an-existing-ftp-server
Severity: Low
Type: analytics_bioc
MITRE: Data from Information Repositories (T1213), Valid Accounts (T1078)
Tactics: Initial Access (TA0001), Collection (TA0009)
Data sources: Palo Alto Networks Firewall EAL Logs
Tags: NDR FTP Analytics

A rare or new FTP user has been detected on an existing FTP server.

## Goal

Attackers may seek to access FTP resources to exfiltrate data, stage attack tools or create a command and control channel through a trusted service.

## Response

Verify that the new username is legitimate.* Examine the legitimacy of the application that produced this uncommon FTP. Examine the parent process of this application. Check the logs on the FTP server for a new user creation.

## Variation 1: Possible FTP User Scanning Detected

Name: Possible FTP User Scanning Detected
