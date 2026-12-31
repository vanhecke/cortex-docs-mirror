# Uncommon jsp file write by a Java process
Sev: Medium
Tactic: Persistence (TA0003)
Tech: Server Software Component: Web Shell (T1505.003)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-jsp-file-write-by-a-java-process

## Description

An uncommon jsp file was written by a Java process.

## Attacker's goals

Persistence on the host.

## Investigative actions

Check if the file was added during regular java process actions. Check if the jsp file contains malicious content.

## Variations (fields that differ from the rule above)

### Uncommon jsp file write by a Java process by an AI agent
