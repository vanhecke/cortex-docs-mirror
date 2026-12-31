# New FTP Server
Sev: Low
Tactic: Initial Access (TA0001); Collection (TA0009)
Tech: Data from Information Repositories (T1213); Valid Accounts (T1078)
ReqData: Palo Alto Networks Firewall traffic Logs; XDR Agent; Third-Party Firewalls
Tags: NDR FTP Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/new-ftp-server

## Description

A new FTP server has been detected.

## Attacker's goals

Attackers may seek to access FTP resources to exfiltrate data, stage attack tools or create a command and control channel through a trusted service.

## Investigative actions

Verify that the new service is legitimate.* Examine the legitimacy of the application that produced this uncommon FTP. Examine the parent process of this application.

## Variations (fields that differ from the rule above)

### New FTP Server Accessed Via a Port Scan
Sev: Informational

### New FTP Server from an external source
