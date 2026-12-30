# Uncommon jsp file write by a Java process

ID: analytics/uncommon-jsp-file-write-by-a-java-process
Severity: Medium
Type: analytics_bioc
MITRE: Server Software Component: Web Shell (T1505.003)
Tactics: Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

An uncommon jsp file was written by a Java process.

## Goal

Persistence on the host.

## Response

Check if the file was added during regular java process actions. Check if the jsp file contains malicious content.

## Variation 1: Uncommon jsp file write by a Java process by an AI agent

Name: Uncommon jsp file write by a Java process by an AI agent
