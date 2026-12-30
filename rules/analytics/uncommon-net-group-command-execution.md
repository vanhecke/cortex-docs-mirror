# Uncommon net group command execution

ID: analytics/uncommon-net-group-command-execution
Severity: Informational
Type: analytics_bioc
MITRE: Permission Groups Discovery (T1069), Create Account (T1136)
Tactics: Discovery (TA0007), Persistence (TA0003)
Data sources: XDR Agent

Uncommon net group command execution which may be used for groups and users enumeration and unauthorized user creation.

## Goal

Attackers may attempt to use the command to find domain-level group permissions settings or modify domain-level memberships.

## Response

Check if the queried group is a sensitive one (e.g. administrators). Check whether the initiating process has executed additional discovery commands.

## Variation 1: Uncommon unsigned net group administrators command execution

Name: Uncommon unsigned net group administrators command execution
Severity: High

## Variation 2: Uncommon unsigned net group administrators command execution - fixed localization issues

Name: Uncommon unsigned net group administrators command execution - fixed localization issues
Severity: High

## Variation 3: Uncommon remote net group administrators command execution

Name: Uncommon remote net group administrators command execution
Severity: Low

## Variation 4: Uncommon net group administrators command execution by an AI agent

Name: Uncommon net group administrators command execution by an AI agent
Severity: Medium

## Variation 5: Uncommon net group administrators command execution

Name: Uncommon net group administrators command execution
Severity: Medium

## Variation 6: Uncommon net group execution

Name: Uncommon net group execution
Severity: Low

## Variation 7: Uncommon remote net group execution

Name: Uncommon remote net group execution
Severity: Low

## Variation 8: Uncommon administrator net group execution by scripting engine or command prompt

Name: Uncommon administrator net group execution by scripting engine or command prompt
Severity: Medium
