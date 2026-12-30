# FTP Connection Using an Anonymous Login or Default Credentials

ID: analytics/ftp-connection-using-an-anonymous-login-or-default-credentials
Severity: Low
Type: analytics_bioc
MITRE: Brute Force (T1110), Valid Accounts (T1078)
Tactics: Initial Access (TA0001), Credential Access (TA0006)
Data sources: Palo Alto Networks Firewall EAL Logs
Tags: NDR FTP Analytics

An FTP connection using an anonymous login was detected.

## Goal

Attackers may seek access to FTP accounts and use them to exfiltrate data, stage attack tools, or create command and control channels through trusted services.

## Response

Examine the legitimacy of the application that produced this FTP. Examine the parent process of this application. Verify that the connection attempts were not performed from an illegitimate source.
