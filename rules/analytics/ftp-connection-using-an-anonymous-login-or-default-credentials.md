# FTP Connection Using an Anonymous Login or Default Credentials
Sev: Low
Tactic: Initial Access (TA0001); Credential Access (TA0006)
Tech: Brute Force (T1110); Valid Accounts (T1078)
ReqData: Palo Alto Networks Firewall EAL Logs
Tags: NDR FTP Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/ftp-connection-using-an-anonymous-login-or-default-credentials

## Description

An FTP connection using an anonymous login was detected.

## Attacker's goals

Attackers may seek access to FTP accounts and use them to exfiltrate data, stage attack tools, or create command and control channels through trusted services.

## Investigative actions

Examine the legitimacy of the application that produced this FTP. Examine the parent process of this application. Verify that the connection attempts were not performed from an illegitimate source.
