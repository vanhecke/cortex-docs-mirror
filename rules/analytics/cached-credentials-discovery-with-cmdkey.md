# Cached credentials discovery with cmdkey
Sev: Low
Tactic: Credential Access (TA0006); Discovery (TA0007)
Tech: OS Credential Dumping (T1003); Account Discovery (T1087)
ReqData: XDR Agent
Tags: LOLBIN Execution Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/cached-credentials-discovery-with-cmdkey

## Description

Cmdkey is a built-in Windows tool that can cache domain user credentials for use on specific target machines, Attackers can access cached user credentials using cmdkey /list.

## Attacker's goals

Access cached user credentials.

## Investigative actions

Check the initiator process for additional suspicious activity. Check if the host is a shared host that multiple users' credentials can be extracted from.

## Variations (fields that differ from the rule above)

### The process cmdkey runs with modified name and extract cached credentials
Sev: High

### Transfer cached credentials with cmdkey to other standard output by an AI agent
Sev: Medium

### Transfer cached credentials with cmdkey to other standard output
Sev: Medium
