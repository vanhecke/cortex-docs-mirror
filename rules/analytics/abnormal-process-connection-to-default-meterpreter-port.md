# Abnormal process connection to default Meterpreter port

ID: analytics/abnormal-process-connection-to-default-meterpreter-port
Severity: Informational
Type: analytics_bioc
MITRE: Non-Standard Port (T1571)
Tactics: Command and Control (TA0011)
Data sources: XDR Agent

This process has probably been compromised by Meterpreter and is now used by it to run malicious commands.

## Goal

Run Metasploits's malicious post-exploitation tool named Meterpreter to further compromise the host.

## Response

Verify if the destination IP is running a Metasploit server. Look for malicious action being done by the suspicious process.

## Variation 1: Abnormal process connection to default Meterpreter port on an internet-facing server

Name: Abnormal process connection to default Meterpreter port on an internet-facing server
Severity: Low
