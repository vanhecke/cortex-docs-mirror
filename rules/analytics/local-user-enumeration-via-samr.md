# Local user enumeration via SAMR

ID: analytics/local-user-enumeration-via-samr
Severity: Informational
Type: analytics_bioc
MITRE: Account Discovery: Local Account (T1087.001)
Tactics: Discovery (TA0007)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

A user enumerated local users via SAMR.

## Goal

An adversary may leverage local user discovery to identify privileged users and escalate privileges.

## Response

Determine the user, hostname, and process that performed the user enumeration. Inspect process, command-line arguments or scripts used. Check for any privilege escalation or lateral movement attempts from the source system. Check if the tool used to enumerate the local users is a known or an approved tool. Review the logs for suspicious activity from the same host or user.

## Variation 1: Local user enumeration via SAMR on an internet facing server

Name: Local user enumeration via SAMR on an internet facing server
Severity: Low
