# A cloud instance was stopped
Sev: Informational
Tactic: Impact (TA0040)
Tech: System Shutdown/Reboot (T1529)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/a-cloud-instance-was-stopped

## Description

A cloud compute instance was stopped.

## Attacker's goals

Interrupt business services.

## Investigative actions

Review recent activity related to the identity and the affected cloud instance.
