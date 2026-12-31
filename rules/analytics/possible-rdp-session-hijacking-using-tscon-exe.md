# Possible RDP session hijacking using tscon.exe
Sev: Medium
Tactic: Lateral Movement (TA0008)
Tech: Remote Service Session Hijacking: RDP Hijacking (T1563.002)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-rdp-session-hijacking-using-tscon-exe

## Description

The executable tscon.exe can be used to hijack other sessions on the same computer. The attacker may use another user's credentials to proceed with the lateral movement or disguise the activity.

## Attacker's goals

Attackers might hijack existing sessions on the same host to gain access to private data or leverage the logged-in user credentials to laterally move across the network.

## Investigative actions

Verify if the executing process is suspicious. Investigate if the interactive user did any more suspicious or malicious actions.

## Variations (fields that differ from the rule above)

### Possible RDP session hijacking using tscon.exe by an AI agent
