# Commonly abused AutoIT script connects to an external domain

ID: analytics/commonly-abused-autoit-script-connects-to-an-external-domain
Severity: Medium
Type: analytics_bioc
MITRE: Command and Scripting Interpreter: AutoHotKey & AutoIT (T1059.010), Automated Exfiltration (T1020)
Tactics: Exfiltration (TA0010), Execution (TA0002)
Data sources: XDR Agent

AutoIT scripts have legitimate uses, but are often abused by malware to execute in a signed process context.

## Goal

Communicate with malware running on your network to control malware activities, perform software updates on the malware, or to take inventory of infected machines.

## Response

AutoIT scripts have legitimate uses, but are often abused by malware to execute in a signed process context. Identify the process contacting the remote domain and determine whether the traffic is malicious.
