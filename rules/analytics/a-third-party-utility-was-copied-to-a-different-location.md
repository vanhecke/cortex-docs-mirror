# A third-party utility was copied to a different location

ID: analytics/a-third-party-utility-was-copied-to-a-different-location
Severity: Informational
Type: analytics_bioc
MITRE: Masquerading: Rename Legitimate Utilities (T1036.003)
Tactics: Stealth (TA0005)
Data sources: XDR Agent
Tags: EDR Windows Disguised Processes

To evade detection, attackers may copy a third-party utility executable to a different location.

## Goal

Detection avoidance via file rename.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow. Check the destination path of the third-party utility and try to see if it's benign.
