# A user printed an unusual number of files

ID: analytics/a-user-printed-an-unusual-number-of-files
Severity: Informational
Type: analytics
MITRE: Exfiltration Over Physical Medium (T1052)
Tactics: Exfiltration (TA0010)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Threat Module

A user printed an unusual number of files. This may be indicative of malicious activity and an attempt to exfiltrate data.

## Goal

In an attempt to exfiltrate data, a malicious insider might print an unusual number of files.

## Response

Check for any other suspicious activity related to the host and the user involved in the alert.
