# A process connected to rare external host

ID: analytics/a-process-connected-to-rare-external-host
Severity: Informational
Type: analytics_bioc
MITRE: Application Layer Protocol: Web Protocols (T1071.001)
Tactics: Command and Control (TA0011)
Data sources: XDR Agent
Tags: EDR Windows C2 Analytics

A process connected to a rare external host.

## Goal

Communicate with the attacker's Command and Control (C2) infrastructure.

## Response

Get further details about the uncommon external destination and the actor process.

## Variation 1: A process connected to globally rare external host

Name: A process connected to globally rare external host
Description: A process connected to a globally rare external host.
