# Script file added to startup-related Registry keys
Sev: Medium
Tactic: Persistence (TA0003)
Tech: Boot or Logon Autostart Execution (T1547)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/script-file-added-to-startup-related-registry-keys

## Description

An attacker may add a script file to the Registry "Run Keys" or the "Winlogon\Userinit" key to cause it to be executed as the user logs in.

## Attacker's goals

Gain persistence using the legitimate Windows registry run key mechanism, which executes commands on user login or computer boot.

## Investigative actions

Verify if the registered script is malicious. Check if the installed software is a malicious binary or script.

## Variations (fields that differ from the rule above)

### Script file added to startup-related Registry keys by an AI agent
