# Windows CGO, actor process and action module with anomalous characteristics

ID: analytics/windows-cgo-actor-process-and-action-module-with-anomalous-characteristics
Severity: Informational
Type: analytics_bioc
MITRE: User Execution (T1204)
Tactics: Execution (TA0002)
Data sources: XDR Agent

Windows CGO, actor process and action module with anomalous characteristics.

## Goal

Loading modules with anomalous characteristics that commonly appear in malicious activities.

## Response

Investigate the loaded image and check if it is malicious. Investigate the CGO process and actor process that loaded the module and check if they are malicious.

## Variation 1: Windows CGO, actor process and action module with very anomalous characteristics

Name: Windows CGO, actor process and action module with very anomalous characteristics
Severity: Low
