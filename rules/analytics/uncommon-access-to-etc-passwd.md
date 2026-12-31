# Uncommon access to /etc/passwd
Sev: Informational
Tactic: Discovery (TA0007); Credential Access (TA0006)
Tech: File and Directory Discovery (T1083); System Service Discovery (T1007); System Owner/User Discovery (T1033); System Information Discovery (T1082); Account Discovery (T1087); Account Discovery: Local Account (T1087.001); OS Credential Dumping (T1003)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: EDR Discovery Analytics, Credentials Grabbing Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-access-to-etc-passwd

## Description

A process made an uncommon attempt to access /etc/passwd.

## Attacker's goals

Attackers may attempt to access sensitive files to steal credentials, perform reconnaissance on system configurations and users, and find pathways for lateral movement.

## Investigative actions

Review the event's context - examine the process, its command line, and its origin to gain a comprehensive understanding of the anomalous access.* Assess the behavior's legitimacy: Given that this is an uncommon event, determine if this file access is an expected and authorized behavior for the actor process.

## Variations (fields that differ from the rule above)

### Uncommon access to /etc/passwd by a security testing tool
Sev: Medium

### Uncommon access to /etc/passwd by a potentially known credential dumper or enumeration script
Sev: Medium

### Uncommon access to /etc/passwd by a potential Webshell
Sev: Medium

### Uncommon link creation to /etc/passwd
Sev: Low

### Uncommon access to /etc/passwd with both /etc/passwd and /etc/shadow in the command line
Sev: Low
Tech: File and Directory Discovery (T1083); System Service Discovery (T1007); System Owner/User Discovery (T1033); System Information Discovery (T1082); Account Discovery (T1087); Account Discovery: Local Account (T1087.001); OS Credential Dumping (T1003); OS Credential Dumping: /etc/passwd and /etc/shadow (T1003.008)

### Uncommon access to /etc/passwd, involving a network utility
Sev: Low

### Uncommon access to /etc/passwd from temporary or world writable directories
Sev: Low

### Uncommon access to /etc/passwd with additional sensitive files in the command line
Sev: Low

### Uncommon access to /etc/passwd via a new inline bash script
Sev: Low

### Uncommon access to /etc/passwd using an interactive binary
Sev: Low

### Uncommon access to /etc/passwd using an interactive shell
Sev: Low
