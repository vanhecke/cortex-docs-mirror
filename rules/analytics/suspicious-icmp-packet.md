# Suspicious ICMP packet
Sev: Low
Tactic: Command and Control (TA0011)
Tech: Protocol Tunneling (T1572)
ReqData: Palo Alto Networks Firewall EAL Logs; XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-icmp-packet

## Description

An ICMP router advertisement was sent by a host.

## Attacker's goals

Make the victim change his routing table.

## Investigative actions

Investigate why the source host sent an ICMP router advertisement and if it changed the destination target routing table.

## Variations (fields that differ from the rule above)

### Suspicious ICMP packet that resemble an ICMP redirect attack
Sev: Informational

**Description:**
ICMP redirect was sent by a user.
