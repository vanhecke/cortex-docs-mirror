# Uncommon service stop operation
Sev: Informational
Tactic: Impact (TA0040)
Tech: Service Stop (T1489)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-service-stop-operation

## Description

An attempt to stop a service was made using an unusual shell command.

## Attacker's goals

Attackers may disable services to disrupt system functionality and weaken security defenses.

## Investigative actions

[shared B0248]
