# Screensaver process executed from Users or temporary folder
Sev: Low
Tactic: Persistence (TA0003)
Tech: Event Triggered Execution: Screensaver (T1546.002)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 6 Hours
src: analytics-alerts/alerts-by-name/screensaver-process-executed-from-users-or-temporary-folder

## Description

An executable file with a screensaver extension was executed from the Users or temp folder. This is not a common behavior for screensavers and may indicate a malicious file disguised as a screensaver in the Users or temp folder. It is recommended to further investigate the execution flow for malicious indicators.

## Attacker's goals

Gain persistence by configuring a new screensaver.

## Investigative actions

Check whether the executing process (with the SCR extension) is benign and if this was a desired behavior as part of its normal execution flow.

## Variations (fields that differ from the rule above)

### Screensaver process executed from Users or temporary folder by a scripting engine process
Sev: High

**Description:**
An executable file with a screensaver extension was executed from the Users or temp folder by a scripting engine process. This is not a common behavior for screensavers and may indicate a malicious file disguised as a screensaver in the Users or temp folder. It is recommended to further investigate the execution flow for malicious indicators.
