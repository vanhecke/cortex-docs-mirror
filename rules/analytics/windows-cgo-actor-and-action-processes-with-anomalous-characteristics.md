# Windows CGO, actor and action processes with anomalous characteristics

ID: analytics/windows-cgo-actor-and-action-processes-with-anomalous-characteristics
Severity: Informational
Type: analytics_bioc
MITRE: User Execution (T1204)
Tactics: Execution (TA0002)
Data sources: XDR Agent
Tags: Process Anomaly Analytics

Windows CGO, actor and action processes with anomalous characteristics.

## Goal

Processes anomalous characteristics which commonly appear in malicious activities.

## Response

Investigate the executed process image and check if it is malicious. Investigate the CGO and actor processes that executed the process and check if they are malicious.

## Variation 1: Windows CGO, actor and action processes with highly anomalous characteristics

Name: Windows CGO, actor and action processes with highly anomalous characteristics
Severity: Low
