# A LOLBIN was copied to a different location
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Masquerading: Rename Legitimate Utilities (T1036.003)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 6 Hours
src: analytics-alerts/alerts-by-name/a-lolbin-was-copied-to-a-different-location

## Description

To evade detection, attackers may copy a LOLBIN executable to a different location.

## Attacker's goals

Command execution via lolbins and detection avoidance via file rename.

## Investigative actions

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow. Check the destination path of the lolbin and try to see if it's benign.

## Variations (fields that differ from the rule above)

### A LOLBIN was copied to a different location using a rare command line
Sev: High

### A LOLBIN was copied to a different location using a rare command line via a commonly used method
Sev: Low
