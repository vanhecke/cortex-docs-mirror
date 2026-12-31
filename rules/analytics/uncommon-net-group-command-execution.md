# Uncommon net group command execution
Sev: Informational
Tactic: Discovery (TA0007); Persistence (TA0003)
Tech: Permission Groups Discovery (T1069); Create Account (T1136)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-net-group-command-execution

## Description

Uncommon net group command execution which may be used for groups and users enumeration and unauthorized user creation.

## Attacker's goals

Attackers may attempt to use the command to find domain-level group permissions settings or modify domain-level memberships.

## Investigative actions

Check if the queried group is a sensitive one (e.g. administrators). Check whether the initiating process has executed additional discovery commands.

## Variations (fields that differ from the rule above)

### Uncommon unsigned net group administrators command execution
Sev: High

### Uncommon unsigned net group administrators command execution - fixed localization issues
Sev: High

### Uncommon remote net group administrators command execution
Sev: Low

### Uncommon net group administrators command execution by an AI agent
Sev: Medium

### Uncommon net group administrators command execution
Sev: Medium

### Uncommon net group execution
Sev: Low

### Uncommon remote net group execution
Sev: Low

### Uncommon administrator net group execution by scripting engine or command prompt
Sev: Medium
