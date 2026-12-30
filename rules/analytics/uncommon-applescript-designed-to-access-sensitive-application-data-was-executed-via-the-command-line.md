# Uncommon AppleScript designed to access sensitive application data was executed via the command line

ID: analytics/uncommon-applescript-designed-to-access-sensitive-application-data-was-executed-via-the-command-line
Severity: High
Type: analytics_bioc
MITRE: Command and Scripting Interpreter: AppleScript (T1059.002), Data from Local System (T1005)
Tactics: Execution (TA0002), Collection (TA0009)
Data sources: XDR Agent
Tags: AppleScript Analytics, Sensitive Information Stealing Analytics

The AppleScript interpreter was executed with a script designed to access sensitive application data such as Telegram messages, Apple Notes, or cached data.

## Goal

Access sensitive application data such as messaging history and notes for intelligence gathering or data exfiltration.

## Response

Identify which sensitive application data was targeted (Telegram, Apple Notes, cached data, etc.). Check if application databases or message stores were copied or exfiltrated. Verify the legitimacy of the data access attempt and whether it aligns with the user's normal activity. Examine child processes for signs of data exfiltration.
