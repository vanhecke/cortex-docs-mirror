# Uncommon attempt at discovering a sensitive file

ID: analytics/uncommon-attempt-at-discovering-a-sensitive-file
Severity: Informational
Type: analytics_bioc
MITRE: File and Directory Discovery (T1083), Process Discovery (T1057), System Service Discovery (T1007), System Network Configuration Discovery (T1016), System Owner/User Discovery (T1033), System Network Connections Discovery (T1049), System Information Discovery (T1082)
Tactics: Discovery (TA0007)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: EDR Discovery Analytics

A process made an uncommon attempt to access a file that may contain sensitive information.

## Goal

Attackers may attempt to access sensitive files to steal credentials, perform reconnaissance on system configurations and users, and find pathways for lateral movement.

## Response

Review the event's context - examine the process, its command line, and its origin to gain a comprehensive understanding of the anomalous access.* Assess the behavior's legitimacy: Given that this is an uncommon event, determine if this file access is an expected and authorized behavior for the actor process.

## Variation 1: Uncommon attempt at discovering /etc/hosts

Name: Uncommon attempt at discovering /etc/hosts

## Variation 2: Uncommon attempt at discovering a sensitive file by a security testing tool

Name: Uncommon attempt at discovering a sensitive file by a security testing tool
Severity: Medium

## Variation 3: Uncommon attempt at discovering a sensitive file by a potentially known credential dumper or enumeration script

Name: Uncommon attempt at discovering a sensitive file by a potentially known credential dumper or enumeration script
Severity: Medium

## Variation 4: Uncommon attempt at discovering a sensitive file by a potential Webshell

Name: Uncommon attempt at discovering a sensitive file by a potential Webshell
Severity: Low

## Variation 5: Uncommon attempt at discovering a sensitive file by a script that was executed by a rare causality

Name: Uncommon attempt at discovering a sensitive file by a script that was executed by a rare causality
Severity: Low

## Variation 6: Uncommon attempt at discovering a sensitive file from temporary or world writable directories

Name: Uncommon attempt at discovering a sensitive file from temporary or world writable directories
Severity: Low

## Variation 7: Uncommon attempt at discovering a sensitive file by a rare process that was executed by cron

Name: Uncommon attempt at discovering a sensitive file by a rare process that was executed by cron
Severity: Low

## Variation 8: Uncommon attempt at discovering a sensitive file by a non-GTFOBIN process

Name: Uncommon attempt at discovering a sensitive file by a non-GTFOBIN process
Severity: Low
