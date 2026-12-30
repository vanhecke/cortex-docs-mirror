# Download a script using the python requests module

ID: analytics/download-a-script-using-the-python-requests-module
Severity: Low
Type: analytics_bioc
MITRE: Command and Scripting Interpreter: Python (T1059.006)
Tactics: Execution (TA0002)
Data sources: XDR Agent

Download a shell script from a remote location using the Python requests module.

## Goal

Adversaries may abuse Python commands and scripts to download additional malicious files or for exfiltration.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.
