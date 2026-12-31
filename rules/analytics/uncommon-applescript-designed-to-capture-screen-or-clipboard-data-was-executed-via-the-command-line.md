# Uncommon AppleScript designed to capture screen or clipboard data was executed via the command line
Sev: Low
Tactic: Execution (TA0002); Collection (TA0009)
Tech: Command and Scripting Interpreter: AppleScript (T1059.002); Screen Capture (T1113); Clipboard Data (T1115)
ReqData: XDR Agent
Tags: AppleScript Analytics, Sensitive Information Stealing Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-applescript-designed-to-capture-screen-or-clipboard-data-was-executed-via-the-command-line

## Description

The AppleScript interpreter was executed with a script designed to capture screen content or clipboard data.

## Attacker's goals

Capture screen content or clipboard data to steal visible credentials, session tokens, or sensitive information.

## Investigative actions

Determine whether the screen capture or clipboard access was initiated by a legitimate application. Check if the captured data was written to a suspicious location or exfiltrated. Verify whether the user was aware of the screen capture activity.

## Variations (fields that differ from the rule above)

### Uncommon AppleScript designed to capture screen or clipboard data was executed via the command line by an AI agent
