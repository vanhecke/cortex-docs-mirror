# MpCmdRun.exe was used to download files into the system
Sev: Low
Tactic: Command and Control (TA0011)
Tech: Ingress Tool Transfer (T1105)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/mpcmdrun-exe-was-used-to-download-files-into-the-system

## Description

Attackers might be using legitimate Windows Defender executables to download malicious code onto the system.

## Attacker's goals

Download malicious tools onto the host for more activities.

## Investigative actions

Check if the downloaded file is malicious. Verify if the process executing the command is malicious. Check for more suspicious actions done by the user and process.
