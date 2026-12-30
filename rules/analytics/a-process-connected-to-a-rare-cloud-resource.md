# A process connected to a rare cloud resource

ID: analytics/a-process-connected-to-a-rare-cloud-resource
Severity: Informational
Type: analytics_bioc
MITRE: Application Layer Protocol: Web Protocols (T1071.001), Exfiltration Over Web Service: Exfiltration to Cloud Storage (T1567.002)
Tactics: Command and Control (TA0011), Exfiltration (TA0010)
Data sources: XDR Agent
Tags: EDR Windows C2 Analytics

A process connected to a rare cloud resource.

## Goal

Communicate with the attacker's Command and Control (C2) infrastructure.

## Response

Investigate the actor process connected to the cloud resource. Determine if the cloud resource is owned by your organization or a known external entity. Assess whether this communication pattern is expected or not.

## Variation 1: A browser process connected to a rare cloud resource

Name: A browser process connected to a rare cloud resource
Description: A browser process connected to a rare cloud resource.

## Variation 2: A process connected to an atypical rare cloud resource

Name: A process connected to an atypical rare cloud resource
Description: A process connected to an atypical rare cloud resource.

## Variation 3: A process connected to a rare cloud resource atypical to this agent

Name: A process connected to a rare cloud resource atypical to this agent
Description: A process connected to a rare cloud resource atypical to this agent.
