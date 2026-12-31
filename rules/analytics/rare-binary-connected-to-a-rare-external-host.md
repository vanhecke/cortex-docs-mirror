# Rare binary connected to a rare external host
Sev: Low
Tactic: Command and Control (TA0011)
Tech: Application Layer Protocol: Web Protocols (T1071.001)
ReqData: XDR Agent
Tags: EDR Windows C2 Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/rare-binary-connected-to-a-rare-external-host

## Description

Rare binary connected to a rare external host.

## Attacker's goals

Communicate with the attacker's Command and Control (C2) infrastructure.

## Investigative actions

Check the rare binary file. Get further details about the rare external destination.

## Variations (fields that differ from the rule above)

### Rare binary executing under an RMM CGO connected to a rare external host

**Description:**
Rare binary executing under an RMM CGO connected to a rare external host.

### Rare unsigned binary connected to a globally rare external host
Sev: Medium

**Description:**
Rare unsigned binary connected to a globally rare external host.

### Rare binary connected to a globally rare external host

**Description:**
Rare binary connected to a globally rare external host.
