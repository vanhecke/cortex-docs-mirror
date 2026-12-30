# New FTP Server

ID: analytics/new-ftp-server
Severity: Low
Type: analytics_bioc
MITRE: Data from Information Repositories (T1213), Valid Accounts (T1078)
Tactics: Initial Access (TA0001), Collection (TA0009)
Data sources: Palo Alto Networks Firewall traffic Logs, XDR Agent, Third-Party Firewalls
Tags: NDR FTP Analytics

A new FTP server has been detected.

## Goal

Attackers may seek to access FTP resources to exfiltrate data, stage attack tools or create a command and control channel through a trusted service.

## Response

Verify that the new service is legitimate.* Examine the legitimacy of the application that produced this uncommon FTP. Examine the parent process of this application.

## Variation 1: New FTP Server Accessed Via a Port Scan

Name: New FTP Server Accessed Via a Port Scan
Severity: Informational

## Variation 2: New FTP Server from an external source

Name: New FTP Server from an external source
