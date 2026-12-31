# Commonly abused AutoIT script connects to an external domain
Sev: Medium
Tactic: Exfiltration (TA0010); Execution (TA0002)
Tech: Command and Scripting Interpreter: AutoHotKey & AutoIT (T1059.010); Automated Exfiltration (T1020)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/commonly-abused-autoit-script-connects-to-an-external-domain

## Description

AutoIT scripts have legitimate uses, but are often abused by malware to execute in a signed process context.

## Attacker's goals

Communicate with malware running on your network to control malware activities, perform software updates on the malware, or to take inventory of infected machines.

## Investigative actions

AutoIT scripts have legitimate uses, but are often abused by malware to execute in a signed process context. Identify the process contacting the remote domain and determine whether the traffic is malicious.
