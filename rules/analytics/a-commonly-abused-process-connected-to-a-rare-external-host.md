# A commonly abused process connected to a rare external host

ID: analytics/a-commonly-abused-process-connected-to-a-rare-external-host
Severity: Low
Type: analytics_bioc
MITRE: Application Layer Protocol: Web Protocols (T1071.001)
Tactics: Command and Control (TA0011)
Data sources: XDR Agent
Tags: EDR Windows C2 Analytics

A commonly abused process connected to a rare external host.

## Goal

Communicate with the attacker's Command and Control (C2) infrastructure.

## Response

Investigate the actor process connected to the external host. Get further details about the uncommon external destination. Assess whether this communication pattern is expected or not.

## Variation 1: A commonly abused renamed process connected to a rare external host

Name: A commonly abused renamed process connected to a rare external host
Severity: Medium
Description: A commonly abused renamed process connected to a rare external host.

## Variation 2: A commonly abused process connected to a globally rare external host

Name: A commonly abused process connected to a globally rare external host
Description: A commonly abused process connected to a globally rare external host.

## Variation 3: A commonly abused rare process connected to a rare external host

Name: A commonly abused rare process connected to a rare external host
Description: A commonly abused rare process connected to a rare external host.
