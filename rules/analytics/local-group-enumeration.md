# Local group enumeration
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Permission Groups Discovery: Local Groups (T1069.001); Permission Groups Discovery (T1069)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: 5 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/local-group-enumeration

## Description

A user performed an enumeration on local groups to retrieve their details.

## Attacker's goals

An adversary may leverage local groups discovery to identify privileged groups and escalate privileges.

## Investigative actions

Determine the user, hostname, and process that performed the group enumeration. Inspect process, command-line arguments or scripts used. Check for any privilege escalation or lateral movement attempts from the source system. Check if the tool used to enumerate the local groups is a known or an approved tool. Review the logs for suspicious activity from the same host or user.

## Variations (fields that differ from the rule above)

### Local group enumeration for the first time
Sev: Low

### Local group enumeration using a builtin Windows binary
