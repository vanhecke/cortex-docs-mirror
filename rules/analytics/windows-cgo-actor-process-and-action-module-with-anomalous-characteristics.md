# Windows CGO, actor process and action module with anomalous characteristics
Sev: Informational
Tactic: Execution (TA0002)
Tech: User Execution (T1204)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/windows-cgo-actor-process-and-action-module-with-anomalous-characteristics

## Description

Windows CGO, actor process and action module with anomalous characteristics.

## Attacker's goals

Loading modules with anomalous characteristics that commonly appear in malicious activities.

## Investigative actions

Investigate the loaded image and check if it is malicious. Investigate the CGO process and actor process that loaded the module and check if they are malicious.

## Variations (fields that differ from the rule above)

### Windows CGO, actor process and action module with very anomalous characteristics
Sev: Low
