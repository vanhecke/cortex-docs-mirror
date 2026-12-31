# Uncommon net localgroup command execution
Sev: Informational
Tactic: Discovery (TA0007); Persistence (TA0003)
Tech: Permission Groups Discovery (T1069); Create Account (T1136)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-net-localgroup-command-execution

## Description

Uncommon net localgroup command execution which may be used for group and user enumeration and unauthorized user creation.

## Attacker's goals

Attackers may attempt to use the command to find local groups permissions settings or modify local memberships.

## Investigative actions

Check if the queried group is a sensitive one (e.g. administrators). Check whether the initiating process has executed additional discovery commands.

## Variations (fields that differ from the rule above)

### Uncommon net localgroup command execution by an RMM CGO
Sev: Low

**Description:**
Uncommon net localgroup command execution which may be used for group and user enumeration and unauthorized user creation. The CGO of this process was a Remote Monitoring & Management tool.

### Uncommon net localgroup administrators command execution by a web server process or CGO
Sev: Medium

**Description:**
Uncommon net localgroup command execution which may be used for group and user enumeration and unauthorized user creation. When executed from a web server, it might be executed from an installed Webshell.

### Uncommon unsigned net localgroup administrators command execution by an AI agent
Sev: Medium

### Uncommon unsigned net localgroup administrators command execution
Sev: Medium

### Uncommon unsigned net localgroup administrators command execution - fixed localization issues
Sev: Medium

### Uncommon net localgroup administrators command execution
Sev: Low

### Uncommon net localgroup execution
Sev: Low

### Uncommon remote net localgroup execution
Sev: Medium

### Uncommon administrator net localgroup execution by scripting engine or command prompt
Sev: Low
