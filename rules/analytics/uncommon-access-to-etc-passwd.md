# Uncommon access to /etc/passwd

ID: analytics/uncommon-access-to-etc-passwd
Severity: Informational
Type: analytics_bioc
MITRE: File and Directory Discovery (T1083), System Service Discovery (T1007), System Owner/User Discovery (T1033), System Information Discovery (T1082), Account Discovery (T1087), Account Discovery: Local Account (T1087.001), OS Credential Dumping (T1003)
Tactics: Discovery (TA0007), Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: EDR Discovery Analytics, Credentials Grabbing Analytics

A process made an uncommon attempt to access /etc/passwd.

## Goal

Attackers may attempt to access sensitive files to steal credentials, perform reconnaissance on system configurations and users, and find pathways for lateral movement.

## Response

Review the event's context - examine the process, its command line, and its origin to gain a comprehensive understanding of the anomalous access.* Assess the behavior's legitimacy: Given that this is an uncommon event, determine if this file access is an expected and authorized behavior for the actor process.

## Variation 1: Uncommon access to /etc/passwd by a security testing tool

Name: Uncommon access to /etc/passwd by a security testing tool
Severity: Medium

## Variation 2: Uncommon access to /etc/passwd by a potentially known credential dumper or enumeration script

Name: Uncommon access to /etc/passwd by a potentially known credential dumper or enumeration script
Severity: Medium

## Variation 3: Uncommon access to /etc/passwd by a potential Webshell

Name: Uncommon access to /etc/passwd by a potential Webshell
Severity: Medium

## Variation 4: Uncommon link creation to /etc/passwd

Name: Uncommon link creation to /etc/passwd
Severity: Low

## Variation 5: Uncommon access to /etc/passwd with both /etc/passwd and /etc/shadow in the command line

Name: Uncommon access to /etc/passwd with both /etc/passwd and /etc/shadow in the command line
Severity: Low
MITRE: File and Directory Discovery (T1083), System Service Discovery (T1007), System Owner/User Discovery (T1033), System Information Discovery (T1082), Account Discovery (T1087), Account Discovery: Local Account (T1087.001), OS Credential Dumping (T1003), OS Credential Dumping: /etc/passwd and /etc/shadow (T1003.008)

## Variation 6: Uncommon access to /etc/passwd, involving a network utility

Name: Uncommon access to /etc/passwd, involving a network utility
Severity: Low

## Variation 7: Uncommon access to /etc/passwd from temporary or world writable directories

Name: Uncommon access to /etc/passwd from temporary or world writable directories
Severity: Low

## Variation 8: Uncommon access to /etc/passwd with additional sensitive files in the command line

Name: Uncommon access to /etc/passwd with additional sensitive files in the command line
Severity: Low

## Variation 9: Uncommon access to /etc/passwd via a new inline bash script

Name: Uncommon access to /etc/passwd via a new inline bash script
Severity: Low

## Variation 10: Uncommon access to /etc/passwd using an interactive binary

Name: Uncommon access to /etc/passwd using an interactive binary
Severity: Low

## Variation 11: Uncommon access to /etc/passwd using an interactive shell

Name: Uncommon access to /etc/passwd using an interactive shell
Severity: Low
