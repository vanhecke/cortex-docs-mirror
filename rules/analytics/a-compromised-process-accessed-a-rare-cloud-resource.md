# A compromised process accessed a rare cloud resource

ID: analytics/a-compromised-process-accessed-a-rare-cloud-resource
Severity: Informational
Type: analytics
MITRE: Application Layer Protocol (T1071)
Tactics: Command and Control (TA0011)
Data sources: XDR Agent, XDR Agent with eXtended Threat Hunting (XTH)
Tags: EDR Windows C2 Analytics

A compromised process accessed a rare cloud resource.

## Goal

Communicate with the attacker's Command and Control (C2) infrastructure while leveraging a compromised process to evade detection.

## Response

Investigate the compromised process. Identify the rare cloud resource accessed, is it managed by your organization?

## Variation 1: An injected process accessed a rare cloud resource

Name: An injected process accessed a rare cloud resource
Description: An injected process accessed a rare cloud resource.

## Variation 2: A process sideloading a DLL accessed a rare cloud resource with unusual parameters

Name: A process sideloading a DLL accessed a rare cloud resource with unusual parameters
Severity: Medium
Description: A process sideloading a DLL accessed a rare cloud resource with unusual parameters.

## Variation 3: A process compromised by DLL sideloading accessed a rare cloud resource

Name: A process compromised by DLL sideloading accessed a rare cloud resource
Description: A process compromised by DLL sideloading accessed a rare cloud resource.
