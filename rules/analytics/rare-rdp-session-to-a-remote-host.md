# Rare RDP session to a remote host
Sev: Low
Tactic: Lateral Movement (TA0008)
Tech: Remote Services: Remote Desktop Protocol (T1021.001)
ReqData: Palo Alto Networks Firewall traffic Logs; XDR Agent; Third-Party Firewalls
Tags: NDR Lateral Movement Analytics, Enhanced RDP Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 2 Days
src: analytics-alerts/alerts-by-name/rare-rdp-session-to-a-remote-host

## Description

The endpoint performed a rare RDP session to a remote host.

## Attacker's goals

Attackers may attempt to move laterally over the network by using compromised accounts or machines to connect to remote hosts using the RDP protocol.

## Investigative actions

Inspect the legitimacy of the user who initiated the RDP session. Verify that this isn't routine IT activity.

## Variations (fields that differ from the rule above)

### Rare RDP session to a remote host
Sev: Informational
