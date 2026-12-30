# Rare binary connected to a rare external host

ID: analytics/rare-binary-connected-to-a-rare-external-host
Severity: Low
Type: analytics_bioc
MITRE: Application Layer Protocol: Web Protocols (T1071.001)
Tactics: Command and Control (TA0011)
Data sources: XDR Agent
Tags: EDR Windows C2 Analytics

Rare binary connected to a rare external host.

## Goal

Communicate with the attacker's Command and Control (C2) infrastructure.

## Response

Check the rare binary file. Get further details about the rare external destination.

## Variation 1: Rare binary executing under an RMM CGO connected to a rare external host

Name: Rare binary executing under an RMM CGO connected to a rare external host
Description: Rare binary executing under an RMM CGO connected to a rare external host.

## Variation 2: Rare unsigned binary connected to a globally rare external host

Name: Rare unsigned binary connected to a globally rare external host
Severity: Medium
Description: Rare unsigned binary connected to a globally rare external host.

## Variation 3: Rare binary connected to a globally rare external host

Name: Rare binary connected to a globally rare external host
Description: Rare binary connected to a globally rare external host.
