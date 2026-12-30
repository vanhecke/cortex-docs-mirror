# Multiple Suspicious FTP Login Attempts

ID: analytics/multiple-suspicious-ftp-login-attempts
Severity: Low
Type: analytics
MITRE: Brute Force (T1110), Valid Accounts (T1078)
Tactics: Initial Access (TA0001), Credential Access (TA0006)
Data sources: Palo Alto Networks Firewall EAL Logs
Tags: NDR FTP Analytics

Multiple suspicious FTP sessions were detected, which may indicate a brute-force attempt.

## Goal

Attackers may seek access to FTP accounts and use them to exfiltrate data, stage attack tools, or create command and control channels through trusted services.

## Response

Examine the legitimacy of the application that produced this uncommon FTP connection. Examine the parent process of this application. Verify that the connection attempts were not performed from an illegitimate source.
