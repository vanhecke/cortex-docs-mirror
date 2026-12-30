# A compromised process accessed a rare external host

ID: analytics/a-compromised-process-accessed-a-rare-external-host
Severity: Low
Type: analytics
MITRE: Application Layer Protocol (T1071)
Tactics: Command and Control (TA0011)
Data sources: XDR Agent, XDR Agent with eXtended Threat Hunting (XTH)
Tags: EDR Windows C2 Analytics

A compromised process accessed a rare external host.

## Goal

Communicate with the attacker's Command and Control (C2) infrastructure while leveraging a compromised process to evade detection.

## Response

Investigate the compromised process. Check the rare remote host.

## Variation 1: An injected process accessed a rare external host

Name: An injected process accessed a rare external host
Severity: Informational
Description: An injected process accessed a rare external host.

## Variation 2: A process compromised by DLL sideloading accessed a rare external host and transferred a large amount of data

Name: A process compromised by DLL sideloading accessed a rare external host and transferred a large amount of data
Severity: High
Description: A process compromised by DLL sideloading accessed a rare external host and transferred a large amount of data.

## Variation 3: A process sideloading a DLL accessed a rare external host with unusual characteristics

Name: A process sideloading a DLL accessed a rare external host with unusual characteristics
Severity: Medium
Description: A process sideloading a DLL accessed a rare external host with unusual characteristics.

## Variation 4: A process compromised by DLL sideloading accessed a rare external host

Name: A process compromised by DLL sideloading accessed a rare external host
Severity: Informational
Description: A process compromised by DLL sideloading accessed a rare external host.
