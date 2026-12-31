# Local user enumeration via SAMR
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Account Discovery: Local Account (T1087.001)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/local-user-enumeration-via-samr

## Description

A user enumerated local users via SAMR.

## Attacker's goals

An adversary may leverage local user discovery to identify privileged users and escalate privileges.

## Investigative actions

Determine the user, hostname, and process that performed the user enumeration. Inspect process, command-line arguments or scripts used. Check for any privilege escalation or lateral movement attempts from the source system. Check if the tool used to enumerate the local users is a known or an approved tool. Review the logs for suspicious activity from the same host or user.

## Variations (fields that differ from the rule above)

### Local user enumeration via SAMR on an internet facing server
Sev: Low
