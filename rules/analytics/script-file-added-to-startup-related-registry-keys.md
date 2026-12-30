# Script file added to startup-related Registry keys

ID: analytics/script-file-added-to-startup-related-registry-keys
Severity: Medium
Type: analytics_bioc
MITRE: Boot or Logon Autostart Execution (T1547)
Tactics: Persistence (TA0003)
Data sources: XDR Agent

An attacker may add a script file to the Registry "Run Keys" or the "Winlogon\Userinit" key to cause it to be executed as the user logs in.

## Goal

Gain persistence using the legitimate Windows registry run key mechanism, which executes commands on user login or computer boot.

## Response

Verify if the registered script is malicious. Check if the installed software is a malicious binary or script.

## Variation 1: Script file added to startup-related Registry keys by an AI agent

Name: Script file added to startup-related Registry keys by an AI agent
