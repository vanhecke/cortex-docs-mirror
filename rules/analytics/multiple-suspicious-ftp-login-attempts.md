# Multiple Suspicious FTP Login Attempts
Sev: Low
Tactic: Initial Access (TA0001); Credential Access (TA0006)
Tech: Brute Force (T1110); Valid Accounts (T1078)
ReqData: Palo Alto Networks Firewall EAL Logs
Tags: NDR FTP Analytics
ActP: 14 Days
TestP: 2 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/multiple-suspicious-ftp-login-attempts

## Description

Multiple suspicious FTP sessions were detected, which may indicate a brute-force attempt.

## Attacker's goals

Attackers may seek access to FTP accounts and use them to exfiltrate data, stage attack tools, or create command and control channels through trusted services.

## Investigative actions

Examine the legitimacy of the application that produced this uncommon FTP connection. Examine the parent process of this application. Verify that the connection attempts were not performed from an illegitimate source.
