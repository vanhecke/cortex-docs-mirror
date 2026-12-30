# Local group enumeration

ID: analytics/local-group-enumeration
Severity: Informational
Type: analytics
MITRE: Permission Groups Discovery: Local Groups (T1069.001), Permission Groups Discovery (T1069)
Tactics: Discovery (TA0007)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

A user performed an enumeration on local groups to retrieve their details.

## Goal

An adversary may leverage local groups discovery to identify privileged groups and escalate privileges.

## Response

Determine the user, hostname, and process that performed the group enumeration. Inspect process, command-line arguments or scripts used. Check for any privilege escalation or lateral movement attempts from the source system. Check if the tool used to enumerate the local groups is a known or an approved tool. Review the logs for suspicious activity from the same host or user.

## Variation 1: Local group enumeration for the first time

Name: Local group enumeration for the first time
Severity: Low

## Variation 2: Local group enumeration using a builtin Windows binary

Name: Local group enumeration using a builtin Windows binary
