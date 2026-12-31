# A user changed the Windows system time
Sev: Informational
Tactic: Discovery (TA0007)
Tech: System Time Discovery (T1124)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Threat Module
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/a-user-changed-the-windows-system-time

## Description

A user changed the Windows system time. This may be indicative of a malicious activity and may affect authentication from the source machine.

## Attacker's goals

A malicious insider might change their Windows system time. This action might affect the machine's ability to authenticate to the domain.

## Investigative actions

Check for any other suspicious activity related to the host and the user involved in the alert.
