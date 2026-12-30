# Uncommon user management via net command

ID: analytics/uncommon-user-management-via-net-command
Severity: Informational
Type: analytics_bioc
MITRE: Account Discovery (T1087), Create Account (T1136)
Tactics: Discovery (TA0007), Persistence (TA0003)
Data sources: XDR Agent

The net command is used to add, delete, and otherwise manage the users on a computer. Adversaries may attempt to use the command to discover or add local and domain user accounts.

## Goal

Attackers may attempt to use the command to discover or add local and domain user accounts. The created accounts are to gain additional access to endpoints within your network.

## Response

Check whether the command line executed is benign or normal for the host and/or user performing it. Check whether the user from the command line is an administrator or other sensitive account.

## Variation 1: Uncommon user management via net command by a renamed lolbin

Name: Uncommon user management via net command by a renamed lolbin
Severity: Medium
Description: The net command is used to add, delete, and otherwise manage the users on a computer. Adversaries may attempt to use the command to discover or add local and domain user accounts. The actor process's PE original file name identifies it as a known lolbin, but its on-disk file name differs, indicating the lolbin was renamed - a technique malware and malicious actors often use to evade detection.

## Variation 2: Uncommon user management via net command by a web server process or CGO

Name: Uncommon user management via net command by a web server process or CGO
Severity: Medium
Description: The net command is used to add, delete, and otherwise manage the users on a computer. Adversaries may attempt to use the command to discover or add local and domain user accounts. When executed from a web server, it might be executed from an installed Webshell.

## Variation 3: Uncommon user management via net command by an untrusted CGO

Name: Uncommon user management via net command by an untrusted CGO
Severity: Medium
Description: The net command is used to add, delete, and otherwise manage the users on a computer by an untrusted CGO. Adversaries may attempt to use the command to discover or add local and domain user accounts.

## Variation 4: Uncommon user management via net command by an untrusted actor process

Name: Uncommon user management via net command by an untrusted actor process
Severity: Low
Description: The net command is used to add, delete, and otherwise manage the users on a computer by an untrusted actor process. Adversaries may attempt to use the command to discover or add local and domain user accounts.

## Variation 5: Uncommon user management via net command by a remote management tool (RMM)

Name: Uncommon user management via net command by a remote management tool (RMM)
Severity: Low
Description: The net command is used to add, delete, and otherwise manage the users on a computer by a remote management tool (RMM). Adversaries may attempt to use the command to discover or add local and domain user accounts.
