# Uncommon RDP connection

ID: analytics/uncommon-rdp-connection
Severity: Informational
Type: analytics_bioc
MITRE: Remote Services: Remote Desktop Protocol (T1021.001)
Tactics: Lateral Movement (TA0008)
Data sources: XDR Agent
Tags: Enhanced RDP Analytics

RDP is used by attackers to laterally move to new hosts. Standard processes do not usually implement RDP on their own, and attackers might inject or tunnel using a non-standard process.

## Goal

Use an account that was possibly compromised to gain access to the network.

## Response

Validate if the process is a legitimate IT software. Verify if the process is known to be malicious. Look into actions done on the remote host.
