# Local group enumeration via RPC
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Permission Groups Discovery: Local Groups (T1069.001); Permission Groups Discovery (T1069)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/local-group-enumeration-via-rpc

## Description

A user enumerated local groups via RPC.

## Attacker's goals

An adversary may leverage local groups discovery to identify privileged groups and escalate privileges.

## Investigative actions

Determine the user, hostname, and process that performed the group enumeration. Inspect process, command-line arguments or scripts used. Check for any privilege escalation or lateral movement attempts from the source system. Check if the tool used to enumerate the local groups is a known or an approved tool. Review the logs for suspicious activity from the same host or user.

## Variations (fields that differ from the rule above)

### Remote local group enumeration via RPC
