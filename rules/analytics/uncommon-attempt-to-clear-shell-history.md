# Uncommon attempt to clear shell history

ID: analytics/uncommon-attempt-to-clear-shell-history
Severity: Low
Type: analytics_bioc
MITRE: Indicator Removal (T1070)
Tactics: Stealth (TA0005)
Data sources: XDR Agent

An attempt to clear or manipulate shell history files was detected.

## Goal

Attackers may clear or modify shell history files to remove traces of their activities.

## Response

Investigate the user and process that executed the command. Examine other related activities on the host to understand the context of this action.

## Variation 1: Globally uncommon attempt to clear shell history

Name: Globally uncommon attempt to clear shell history
Severity: Medium

## Variation 2: Uncommon attempt to clear shell history, initiated by an AI agent

Name: Uncommon attempt to clear shell history, initiated by an AI agent
