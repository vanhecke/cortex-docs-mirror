# Screensaver process executed from Users or temporary folder

ID: analytics/screensaver-process-executed-from-users-or-temporary-folder
Severity: Low
Type: analytics_bioc
MITRE: Event Triggered Execution: Screensaver (T1546.002)
Tactics: Persistence (TA0003)
Data sources: XDR Agent

An executable file with a screensaver extension was executed from the Users or temp folder. This is not a common behavior for screensavers and may indicate a malicious file disguised as a screensaver in the Users or temp folder. It is recommended to further investigate the execution flow for malicious indicators.

## Goal

Gain persistence by configuring a new screensaver.

## Response

Check whether the executing process (with the SCR extension) is benign and if this was a desired behavior as part of its normal execution flow.

## Variation 1: Screensaver process executed from Users or temporary folder by a scripting engine process

Name: Screensaver process executed from Users or temporary folder by a scripting engine process
Severity: High
Description: An executable file with a screensaver extension was executed from the Users or temp folder by a scripting engine process. This is not a common behavior for screensavers and may indicate a malicious file disguised as a screensaver in the Users or temp folder. It is recommended to further investigate the execution flow for malicious indicators.
