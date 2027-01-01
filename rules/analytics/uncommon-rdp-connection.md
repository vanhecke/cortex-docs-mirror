# Uncommon RDP connection
Sev: Informational
Tactic: Lateral Movement (TA0008)
Tech: Remote Services: Remote Desktop Protocol (T1021.001)
ReqData: XDR Agent
Tags: Enhanced RDP Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/uncommon-rdp-connection

## Description

RDP is used by attackers to laterally move to new hosts. Standard processes do not usually implement RDP on their own, and attackers might inject or tunnel using a non-standard process.

## Attacker's goals

[shared B0245]

## Investigative actions

Validate if the process is a legitimate IT software. Verify if the process is known to be malicious. Look into actions done on the remote host.
