# Cached credentials discovery with cmdkey

ID: analytics/cached-credentials-discovery-with-cmdkey
Severity: Low
Type: analytics_bioc
MITRE: OS Credential Dumping (T1003), Account Discovery (T1087)
Tactics: Credential Access (TA0006), Discovery (TA0007)
Data sources: XDR Agent
Tags: LOLBIN Execution Analytics

Cmdkey is a built-in Windows tool that can cache domain user credentials for use on specific target machines, Attackers can access cached user credentials using cmdkey /list.

## Goal

Access cached user credentials.

## Response

Check the initiator process for additional suspicious activity. Check if the host is a shared host that multiple users' credentials can be extracted from.

## Variation 1: The process cmdkey runs with modified name and extract cached credentials

Name: The process cmdkey runs with modified name and extract cached credentials
Severity: High

## Variation 2: Transfer cached credentials with cmdkey to other standard output by an AI agent

Name: Transfer cached credentials with cmdkey to other standard output by an AI agent
Severity: Medium

## Variation 3: Transfer cached credentials with cmdkey to other standard output

Name: Transfer cached credentials with cmdkey to other standard output
Severity: Medium
