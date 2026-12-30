# Uncommon attempt at grabbing credentials from a sensitive file

ID: analytics/uncommon-attempt-at-grabbing-credentials-from-a-sensitive-file
Severity: Informational
Type: analytics_bioc
MITRE: OS Credential Dumping (T1003), Unsecured Credentials: Credentials In Files (T1552.001), Unsecured Credentials (T1552), Credentials from Password Stores (T1555), Account Discovery (T1087)
Tactics: Credential Access (TA0006), Discovery (TA0007)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Credentials Grabbing Analytics

A process made an uncommon attempt to access a file that may contain sensitive information.

## Goal

Attackers may attempt to access sensitive files to steal credentials, perform reconnaissance on system configurations and users, and find pathways for lateral movement.

## Response

Review the event's context - examine the process, its command line, and its origin to gain a comprehensive understanding of the anomalous access.* Assess the behavior's legitimacy: Given that this is an uncommon event, determine if this file access is an expected and authorized behavior for the actor process.

## Variation 1: Uncommon attempt at grabbing credentials from a sensitive file by a security testing tool

Name: Uncommon attempt at grabbing credentials from a sensitive file by a security testing tool
Severity: High

## Variation 2: Uncommon attempt at grabbing credentials from a sensitive file by a potentially known credential dumper or enumeration script

Name: Uncommon attempt at grabbing credentials from a sensitive file by a potentially known credential dumper or enumeration script
Severity: Medium

## Variation 3: Uncommon attempt at grabbing credentials from an SSH private key

Name: Uncommon attempt at grabbing credentials from an SSH private key
Severity: Low
MITRE: OS Credential Dumping (T1003), Unsecured Credentials: Credentials In Files (T1552.001), Unsecured Credentials (T1552), Credentials from Password Stores (T1555), Account Discovery (T1087), Unsecured Credentials: Private Keys (T1552.004)

## Variation 4: Uncommon attempt at grabbing credentials from a sensitive file by a potential Webshell

Name: Uncommon attempt at grabbing credentials from a sensitive file by a potential Webshell
Severity: Low

## Variation 5: Uncommon attempt at grabbing credentials from a sensitive file using a script with a rare causality, initiated by an AI agent

Name: Uncommon attempt at grabbing credentials from a sensitive file using a script with a rare causality, initiated by an AI agent
Severity: Low

## Variation 6: Uncommon attempt at grabbing credentials from a sensitive file using a script with a rare causality

Name: Uncommon attempt at grabbing credentials from a sensitive file using a script with a rare causality
Severity: Low

## Variation 7: Uncommon attempt at grabbing credentials from a sensitive file from temporary or world writable directories

Name: Uncommon attempt at grabbing credentials from a sensitive file from temporary or world writable directories
Severity: Low

## Variation 8: Uncommon attempt at grabbing credentials from a sensitive file by a rare process that was executed by cron

Name: Uncommon attempt at grabbing credentials from a sensitive file by a rare process that was executed by cron
Severity: Low

## Variation 9: Uncommon attempt at grabbing credentials from a sensitive file by a non-GTFOBIN process

Name: Uncommon attempt at grabbing credentials from a sensitive file by a non-GTFOBIN process
Severity: Low
