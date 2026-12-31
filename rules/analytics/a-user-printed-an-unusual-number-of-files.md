# A user printed an unusual number of files
Sev: Informational
Tactic: Exfiltration (TA0010)
Tech: Exfiltration Over Physical Medium (T1052)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Threat Module
ActP: 14 Days
TestP: 2 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-user-printed-an-unusual-number-of-files

## Description

A user printed an unusual number of files. This may be indicative of malicious activity and an attempt to exfiltrate data.

## Attacker's goals

In an attempt to exfiltrate data, a malicious insider might print an unusual number of files.

## Investigative actions

Check for any other suspicious activity related to the host and the user involved in the alert.
