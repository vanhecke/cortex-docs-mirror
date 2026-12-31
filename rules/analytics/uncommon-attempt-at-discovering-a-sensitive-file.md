# Uncommon attempt at discovering a sensitive file
Sev: Informational
Tactic: Discovery (TA0007)
Tech: File and Directory Discovery (T1083); Process Discovery (T1057); System Service Discovery (T1007); System Network Configuration Discovery (T1016); System Owner/User Discovery (T1033); System Network Connections Discovery (T1049); System Information Discovery (T1082)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: EDR Discovery Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-attempt-at-discovering-a-sensitive-file

## Description

A process made an uncommon attempt to access a file that may contain sensitive information.

## Attacker's goals

Attackers may attempt to access sensitive files to steal credentials, perform reconnaissance on system configurations and users, and find pathways for lateral movement.

## Investigative actions

Review the event's context - examine the process, its command line, and its origin to gain a comprehensive understanding of the anomalous access.* Assess the behavior's legitimacy: Given that this is an uncommon event, determine if this file access is an expected and authorized behavior for the actor process.

## Variations (fields that differ from the rule above)

### Uncommon attempt at discovering /etc/hosts

### Uncommon attempt at discovering a sensitive file by a security testing tool
Sev: Medium

### Uncommon attempt at discovering a sensitive file by a potentially known credential dumper or enumeration script
Sev: Medium

### Uncommon attempt at discovering a sensitive file by a potential Webshell
Sev: Low

### Uncommon attempt at discovering a sensitive file by a script that was executed by a rare causality
Sev: Low

### Uncommon attempt at discovering a sensitive file from temporary or world writable directories
Sev: Low

### Uncommon attempt at discovering a sensitive file by a rare process that was executed by cron
Sev: Low

### Uncommon attempt at discovering a sensitive file by a non-GTFOBIN process
Sev: Low
