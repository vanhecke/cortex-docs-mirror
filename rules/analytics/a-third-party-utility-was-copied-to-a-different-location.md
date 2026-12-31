# A third-party utility was copied to a different location
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Masquerading: Rename Legitimate Utilities (T1036.003)
ReqData: XDR Agent
Tags: EDR Windows Disguised Processes
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-third-party-utility-was-copied-to-a-different-location

## Description

To evade detection, attackers may copy a third-party utility executable to a different location.

## Attacker's goals

Detection avoidance via file rename.

## Investigative actions

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow. Check the destination path of the third-party utility and try to see if it's benign.
