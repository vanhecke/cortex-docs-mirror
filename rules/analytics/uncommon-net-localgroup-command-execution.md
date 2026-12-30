# Uncommon net localgroup command execution

ID: analytics/uncommon-net-localgroup-command-execution
Severity: Informational
Type: analytics_bioc
MITRE: Permission Groups Discovery (T1069), Create Account (T1136)
Tactics: Discovery (TA0007), Persistence (TA0003)
Data sources: XDR Agent

Uncommon net localgroup command execution which may be used for group and user enumeration and unauthorized user creation.

## Goal

Attackers may attempt to use the command to find local groups permissions settings or modify local memberships.

## Response

Check if the queried group is a sensitive one (e.g. administrators). Check whether the initiating process has executed additional discovery commands.

## Variation 1: Uncommon net localgroup command execution by an RMM CGO

Name: Uncommon net localgroup command execution by an RMM CGO
Severity: Low
Description: Uncommon net localgroup command execution which may be used for group and user enumeration and unauthorized user creation. The CGO of this process was a Remote Monitoring & Management tool.

## Variation 2: Uncommon net localgroup administrators command execution by a web server process or CGO

Name: Uncommon net localgroup administrators command execution by a web server process or CGO
Severity: Medium
Description: Uncommon net localgroup command execution which may be used for group and user enumeration and unauthorized user creation. When executed from a web server, it might be executed from an installed Webshell.

## Variation 3: Uncommon unsigned net localgroup administrators command execution by an AI agent

Name: Uncommon unsigned net localgroup administrators command execution by an AI agent
Severity: Medium

## Variation 4: Uncommon unsigned net localgroup administrators command execution

Name: Uncommon unsigned net localgroup administrators command execution
Severity: Medium

## Variation 5: Uncommon unsigned net localgroup administrators command execution - fixed localization issues

Name: Uncommon unsigned net localgroup administrators command execution - fixed localization issues
Severity: Medium

## Variation 6: Uncommon net localgroup administrators command execution

Name: Uncommon net localgroup administrators command execution
Severity: Low

## Variation 7: Uncommon net localgroup execution

Name: Uncommon net localgroup execution
Severity: Low

## Variation 8: Uncommon remote net localgroup execution

Name: Uncommon remote net localgroup execution
Severity: Medium

## Variation 9: Uncommon administrator net localgroup execution by scripting engine or command prompt

Name: Uncommon administrator net localgroup execution by scripting engine or command prompt
Severity: Low
