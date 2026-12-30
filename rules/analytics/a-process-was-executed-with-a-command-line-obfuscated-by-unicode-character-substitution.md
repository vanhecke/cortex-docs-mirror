# A process was executed with a command line obfuscated by Unicode character substitution

ID: analytics/a-process-was-executed-with-a-command-line-obfuscated-by-unicode-character-substitution
Severity: Medium
Type: analytics_bioc
MITRE: Obfuscated Files or Information (T1027)
Tactics: Stealth (TA0005)
Data sources: XDR Agent

A process was executed with a command line obfuscated by Unicode character substitution.

## Goal

Hide its action and avoid detection.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.
