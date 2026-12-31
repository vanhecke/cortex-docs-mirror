# A commonly abused process connected to a rare external host
Sev: Low
Tactic: Command and Control (TA0011)
Tech: Application Layer Protocol: Web Protocols (T1071.001)
ReqData: XDR Agent
Tags: EDR Windows C2 Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-commonly-abused-process-connected-to-a-rare-external-host

## Description

A commonly abused process connected to a rare external host.

## Attacker's goals

Communicate with the attacker's Command and Control (C2) infrastructure.

## Investigative actions

Investigate the actor process connected to the external host. Get further details about the uncommon external destination. Assess whether this communication pattern is expected or not.

## Variations (fields that differ from the rule above)

### A commonly abused renamed process connected to a rare external host
Sev: Medium

**Description:**
A commonly abused renamed process connected to a rare external host.

### A commonly abused process connected to a globally rare external host

**Description:**
A commonly abused process connected to a globally rare external host.

### A commonly abused rare process connected to a rare external host

**Description:**
A commonly abused rare process connected to a rare external host.
