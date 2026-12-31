# Windows CGO, actor and action processes with anomalous characteristics
Sev: Informational
Tactic: Execution (TA0002)
Tech: User Execution (T1204)
ReqData: XDR Agent
Tags: Process Anomaly Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/windows-cgo-actor-and-action-processes-with-anomalous-characteristics

## Description

Windows CGO, actor and action processes with anomalous characteristics.

## Attacker's goals

Processes anomalous characteristics which commonly appear in malicious activities.

## Investigative actions

Investigate the executed process image and check if it is malicious. Investigate the CGO and actor processes that executed the process and check if they are malicious.

## Variations (fields that differ from the rule above)

### Windows CGO, actor and action processes with highly anomalous characteristics
Sev: Low
