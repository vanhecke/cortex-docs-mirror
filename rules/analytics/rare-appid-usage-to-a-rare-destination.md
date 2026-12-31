# Rare AppID usage to a rare destination
Sev: Informational
Tactic: Command and Control (TA0011)
Tech: Application Layer Protocol (T1071); Non-Standard Port (T1571)
ReqData: Palo Alto Networks Firewall traffic Logs; XDR Agent; Third-Party Firewalls
ActP: 14 Days
TestP: N/A (single event)
DedupP: 14 Days
src: analytics-alerts/alerts-by-name/rare-appid-usage-to-a-rare-destination

## Description

Rare AppID with port usage to rare destination.

## Attacker's goals

Attackers might use well-known ports with uncommon applications to avoid being detected by a non-application aware firewall or to bypass firewall rules based only on ports.

## Investigative actions

Investigate the endpoints participating in the session.

## Variations (fields that differ from the rule above)

### Rare AppID usage to a rare destination using an unsigned process
Sev: Low

### Rare AppID usage to a rare destination from an internet-facing server
Sev: Low
