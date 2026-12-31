# Uncommon AppleScript designed to access sensitive application data was executed via the command line
Sev: High
Tactic: Execution (TA0002); Collection (TA0009)
Tech: Command and Scripting Interpreter: AppleScript (T1059.002); Data from Local System (T1005)
ReqData: XDR Agent
Tags: AppleScript Analytics, Sensitive Information Stealing Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-applescript-designed-to-access-sensitive-application-data-was-executed-via-the-command-line

## Description

The AppleScript interpreter was executed with a script designed to access sensitive application data such as Telegram messages, Apple Notes, or cached data.

## Attacker's goals

Access sensitive application data such as messaging history and notes for intelligence gathering or data exfiltration.

## Investigative actions

Identify which sensitive application data was targeted (Telegram, Apple Notes, cached data, etc.). Check if application databases or message stores were copied or exfiltrated. Verify the legitimacy of the data access attempt and whether it aligns with the user's normal activity. Examine child processes for signs of data exfiltration.
