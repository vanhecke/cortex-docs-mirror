# Uncommon attempt to clear shell history
Sev: Low
Tactic: Stealth (TA0005)
Tech: Indicator Removal (T1070)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-attempt-to-clear-shell-history

## Description

An attempt to clear or manipulate shell history files was detected.

## Attacker's goals

Attackers may clear or modify shell history files to remove traces of their activities.

## Investigative actions

Investigate the user and process that executed the command. Examine other related activities on the host to understand the context of this action.

## Variations (fields that differ from the rule above)

### Globally uncommon attempt to clear shell history
Sev: Medium

### Uncommon attempt to clear shell history, initiated by an AI agent
