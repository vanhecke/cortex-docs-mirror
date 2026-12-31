# Uncommon AppleScript designed to access cryptocurrency wallet data was executed via the command line
Sev: Informational
Tactic: Execution (TA0002); Collection (TA0009)
Tech: Command and Scripting Interpreter: AppleScript (T1059.002); Data from Local System (T1005)
ReqData: XDR Agent
Tags: AppleScript Analytics, Sensitive Information Stealing Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-applescript-designed-to-access-cryptocurrency-wallet-data-was-executed-via-the-command-line

## Description

The AppleScript interpreter was executed with a script designed to access cryptocurrency wallet data.

## Attacker's goals

Exfiltrate cryptocurrency wallet data and seed phrases for direct financial theft.

## Investigative actions

Identify which cryptocurrency wallet application data was targeted. Check if wallet seed phrases, private keys, or transaction data were accessed. Verify whether the process or its children attempted to exfiltrate the wallet data. Determine if the executing user typically uses cryptocurrency applications.

## Variations (fields that differ from the rule above)

### Uncommon AppleScript designed to access cryptocurrency wallet data was executed via the command line accessed crypto wallet's files
Sev: Medium
