# A LOLBIN was copied to a different location

ID: analytics/a-lolbin-was-copied-to-a-different-location
Severity: Informational
Type: analytics_bioc
MITRE: Masquerading: Rename Legitimate Utilities (T1036.003)
Tactics: Stealth (TA0005)
Data sources: XDR Agent

To evade detection, attackers may copy a LOLBIN executable to a different location.

## Goal

Command execution via lolbins and detection avoidance via file rename.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow. Check the destination path of the lolbin and try to see if it's benign.

## Variation 1: A LOLBIN was copied to a different location using a rare command line

Name: A LOLBIN was copied to a different location using a rare command line
Severity: High

## Variation 2: A LOLBIN was copied to a different location using a rare command line via a commonly used method

Name: A LOLBIN was copied to a different location using a rare command line via a commonly used method
Severity: Low
