# System shutdown or reboot
Sev: Informational
Tactic: Impact (TA0040)
Tech: System Shutdown/Reboot (T1529)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/system-shutdown-or-reboot

## Description

System shutdown or reboot using shutdown, reboot, halt or poweroff.

## Attacker's goals

Attackers may shut down or reboot hosts to disturb access to those hosts.

## Investigative actions

Verify that this isn't IT activity.
