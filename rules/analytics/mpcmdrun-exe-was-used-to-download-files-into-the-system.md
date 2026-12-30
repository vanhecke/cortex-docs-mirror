# MpCmdRun.exe was used to download files into the system

ID: analytics/mpcmdrun-exe-was-used-to-download-files-into-the-system
Severity: Low
Type: analytics_bioc
MITRE: Ingress Tool Transfer (T1105)
Tactics: Command and Control (TA0011)
Data sources: XDR Agent

Attackers might be using legitimate Windows Defender executables to download malicious code onto the system.

## Goal

Download malicious tools onto the host for more activities.

## Response

Check if the downloaded file is malicious. Verify if the process executing the command is malicious. Check for more suspicious actions done by the user and process.
