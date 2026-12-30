# Possible RDP session hijacking using tscon.exe

ID: analytics/possible-rdp-session-hijacking-using-tscon-exe
Severity: Medium
Type: analytics_bioc
MITRE: Remote Service Session Hijacking: RDP Hijacking (T1563.002)
Tactics: Lateral Movement (TA0008)
Data sources: XDR Agent

The executable tscon.exe can be used to hijack other sessions on the same computer. The attacker may use another user's credentials to proceed with the lateral movement or disguise the activity.

## Goal

Attackers might hijack existing sessions on the same host to gain access to private data or leverage the logged-in user credentials to laterally move across the network.

## Response

Verify if the executing process is suspicious. Investigate if the interactive user did any more suspicious or malicious actions.

## Variation 1: Possible RDP session hijacking using tscon.exe by an AI agent

Name: Possible RDP session hijacking using tscon.exe by an AI agent
