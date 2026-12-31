# Rare binary connected to a rare cloud resource
Sev: Low
Tactic: Command and Control (TA0011)
Tech: Application Layer Protocol: Web Protocols (T1071.001)
ReqData: XDR Agent
Tags: EDR Windows C2 Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/rare-binary-connected-to-a-rare-cloud-resource

## Description

Rare binary connected to a rare cloud resource.

## Attacker's goals

Communicate with the attacker's Command and Control (C2) infrastructure.

## Investigative actions

Check the binary file. Get further details about the uncommon external cloud resource.

## Variations (fields that differ from the rule above)

### Software development tool connected to a rare cloud resource
Sev: Informational

**Description:**
Software development tool connected to a rare cloud resource.

### Recently downloaded rare binary connected to a rare cloud resource
Sev: Medium

**Description:**
Recently downloaded rare binary connected to a rare cloud resource.
