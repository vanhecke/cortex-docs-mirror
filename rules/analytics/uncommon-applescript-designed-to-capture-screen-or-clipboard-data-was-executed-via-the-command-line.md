# Uncommon AppleScript designed to capture screen or clipboard data was executed via the command line

ID: analytics/uncommon-applescript-designed-to-capture-screen-or-clipboard-data-was-executed-via-the-command-line
Severity: Low
Type: analytics_bioc
MITRE: Command and Scripting Interpreter: AppleScript (T1059.002), Screen Capture (T1113), Clipboard Data (T1115)
Tactics: Execution (TA0002), Collection (TA0009)
Data sources: XDR Agent
Tags: AppleScript Analytics, Sensitive Information Stealing Analytics

The AppleScript interpreter was executed with a script designed to capture screen content or clipboard data.

## Goal

Capture screen content or clipboard data to steal visible credentials, session tokens, or sensitive information.

## Response

Determine whether the screen capture or clipboard access was initiated by a legitimate application. Check if the captured data was written to a suspicious location or exfiltrated. Verify whether the user was aware of the screen capture activity.

## Variation 1: Uncommon AppleScript designed to capture screen or clipboard data was executed via the command line by an AI agent

Name: Uncommon AppleScript designed to capture screen or clipboard data was executed via the command line by an AI agent
