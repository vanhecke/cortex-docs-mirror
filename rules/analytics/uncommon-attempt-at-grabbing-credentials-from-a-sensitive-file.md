# Uncommon attempt at grabbing credentials from a sensitive file
Sev: Informational
Tactic: Credential Access (TA0006); Discovery (TA0007)
Tech: OS Credential Dumping (T1003); Unsecured Credentials: Credentials In Files (T1552.001); Unsecured Credentials (T1552); Credentials from Password Stores (T1555); Account Discovery (T1087)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Credentials Grabbing Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-attempt-at-grabbing-credentials-from-a-sensitive-file

## Description

A process made an uncommon attempt to access a file that may contain sensitive information.

## Attacker's goals

Attackers may attempt to access sensitive files to steal credentials, perform reconnaissance on system configurations and users, and find pathways for lateral movement.

## Investigative actions

Review the event's context - examine the process, its command line, and its origin to gain a comprehensive understanding of the anomalous access.* Assess the behavior's legitimacy: Given that this is an uncommon event, determine if this file access is an expected and authorized behavior for the actor process.

## Variations (fields that differ from the rule above)

### Uncommon attempt at grabbing credentials from a sensitive file by a security testing tool
Sev: High

### Uncommon attempt at grabbing credentials from a sensitive file by a potentially known credential dumper or enumeration script
Sev: Medium

### Uncommon attempt at grabbing credentials from an SSH private key
Sev: Low
Tech: OS Credential Dumping (T1003); Unsecured Credentials: Credentials In Files (T1552.001); Unsecured Credentials (T1552); Credentials from Password Stores (T1555); Account Discovery (T1087); Unsecured Credentials: Private Keys (T1552.004)

### Uncommon attempt at grabbing credentials from a sensitive file by a potential Webshell
Sev: Low

### Uncommon attempt at grabbing credentials from a sensitive file using a script with a rare causality, initiated by an AI agent
Sev: Low

### Uncommon attempt at grabbing credentials from a sensitive file using a script with a rare causality
Sev: Low

### Uncommon attempt at grabbing credentials from a sensitive file from temporary or world writable directories
Sev: Low

### Uncommon attempt at grabbing credentials from a sensitive file by a rare process that was executed by cron
Sev: Low

### Uncommon attempt at grabbing credentials from a sensitive file by a non-GTFOBIN process
Sev: Low
