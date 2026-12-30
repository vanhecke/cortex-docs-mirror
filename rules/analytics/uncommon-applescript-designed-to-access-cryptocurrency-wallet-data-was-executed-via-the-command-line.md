# Uncommon AppleScript designed to access cryptocurrency wallet data was executed via the command line

ID: analytics/uncommon-applescript-designed-to-access-cryptocurrency-wallet-data-was-executed-via-the-command-line
Severity: Informational
Type: analytics_bioc
MITRE: Command and Scripting Interpreter: AppleScript (T1059.002), Data from Local System (T1005)
Tactics: Execution (TA0002), Collection (TA0009)
Data sources: XDR Agent
Tags: AppleScript Analytics, Sensitive Information Stealing Analytics

The AppleScript interpreter was executed with a script designed to access cryptocurrency wallet data.

## Goal

Exfiltrate cryptocurrency wallet data and seed phrases for direct financial theft.

## Response

Identify which cryptocurrency wallet application data was targeted. Check if wallet seed phrases, private keys, or transaction data were accessed. Verify whether the process or its children attempted to exfiltrate the wallet data. Determine if the executing user typically uses cryptocurrency applications.

## Variation 1: Uncommon AppleScript designed to access cryptocurrency wallet data was executed via the command line accessed crypto wallet's files

Name: Uncommon AppleScript designed to access cryptocurrency wallet data was executed via the command line accessed crypto wallet's files
Severity: Medium
