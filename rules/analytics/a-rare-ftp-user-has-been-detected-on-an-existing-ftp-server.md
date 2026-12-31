# A rare FTP user has been detected on an existing FTP server
Sev: Low
Tactic: Initial Access (TA0001); Collection (TA0009)
Tech: Data from Information Repositories (T1213); Valid Accounts (T1078)
ReqData: Palo Alto Networks Firewall EAL Logs
Tags: NDR FTP Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-rare-ftp-user-has-been-detected-on-an-existing-ftp-server

## Description

A rare or new FTP user has been detected on an existing FTP server.

## Attacker's goals

Attackers may seek to access FTP resources to exfiltrate data, stage attack tools or create a command and control channel through a trusted service.

## Investigative actions

Verify that the new username is legitimate.* Examine the legitimacy of the application that produced this uncommon FTP. Examine the parent process of this application. Check the logs on the FTP server for a new user creation.

## Variations (fields that differ from the rule above)

### Possible FTP User Scanning Detected
