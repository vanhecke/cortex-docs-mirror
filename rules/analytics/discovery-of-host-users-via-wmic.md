# Discovery of host users via WMIC
Sev: Informational
Tactic: Discovery (TA0007)
Tech: System Owner/User Discovery (T1033)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/discovery-of-host-users-via-wmic

## Description

Attackers may use wmic.exe to list the users of a host, and potentially its owner.

## Attacker's goals

Attackers can attempt to use the command to discover host users and enumerate a huge amount of information.

## Investigative actions

Verify whether the command that was executed is benign or normal for the host and/or user performing it (for example, it may be an IT script).
