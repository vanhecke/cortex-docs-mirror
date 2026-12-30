# Execution of an uncommon process with a local/domain user SID at early startup by a system binary

ID: analytics/execution-of-an-uncommon-process-with-a-local-domain-user-sid-at-early-startup-by-a-system-binary
Severity: Low
Type: analytics_bioc
MITRE: Boot or Logon Autostart Execution (T1547)
Tactics: Persistence (TA0003)
Data sources: XDR Agent
Tags: Generic Persistence Analytics

Execution of an uncommon process with a local/domain user SID at early startup by a system binary may be an indication of a persistent mechanism on boot that is being actively abused.

## Goal

Attackers aim to get persistence to continue operating even after a reboot.

## Response

Check if the Causality Group Owner (CGO) has a related persistence mechanism that may have been abused by an attacker.

## Variation 1: Execution of an uncommon process with a local/domain user SID at early startup by a system binary - Explorer CGO

Name: Execution of an uncommon process with a local/domain user SID at early startup by a system binary - Explorer CGO
Severity: Informational
Response: Check if the user is responsible for the action process creation; otherwise, examine the Run//RunOnce (Autoruns) registry keys for possible persistence.

## Variation 2: Execution of an uncommon process with a local/domain user SID at early startup with suspicious characteristics

Name: Execution of an uncommon process with a local/domain user SID at early startup with suspicious characteristics

## Variation 3: Execution of an uncommon process with a local/domain user SID at early startup with uncommon characteristics

Name: Execution of an uncommon process with a local/domain user SID at early startup with uncommon characteristics
