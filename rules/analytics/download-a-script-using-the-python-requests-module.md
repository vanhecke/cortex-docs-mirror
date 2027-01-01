# Download a script using the python requests module
Sev: Low
Tactic: Execution (TA0002)
Tech: Command and Scripting Interpreter: Python (T1059.006)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/download-a-script-using-the-python-requests-module

## Description

Download a shell script from a remote location using the Python requests module.

## Attacker's goals

Adversaries may abuse Python commands and scripts to download additional malicious files or for exfiltration.

## Investigative actions

[shared B0244]
