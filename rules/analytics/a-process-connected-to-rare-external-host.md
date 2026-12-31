# A process connected to rare external host
Sev: Informational
Tactic: Command and Control (TA0011)
Tech: Application Layer Protocol: Web Protocols (T1071.001)
ReqData: XDR Agent
Tags: EDR Windows C2 Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-process-connected-to-rare-external-host

## Description

A process connected to a rare external host.

## Attacker's goals

Communicate with the attacker's Command and Control (C2) infrastructure.

## Investigative actions

Get further details about the uncommon external destination and the actor process.

## Variations (fields that differ from the rule above)

### A process connected to globally rare external host

**Description:**
A process connected to a globally rare external host.
