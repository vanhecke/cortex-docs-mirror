# Execution of an uncommon process with a local/domain user SID at an early startup stage

ID: analytics/execution-of-an-uncommon-process-with-a-local-domain-user-sid-at-an-early-startup-stage
Severity: Informational
Type: analytics_bioc
MITRE: Boot or Logon Autostart Execution (T1547)
Tactics: Persistence (TA0003)
Data sources: XDR Agent
Tags: Generic Persistence Analytics

Execution of an uncommon process with a local/domain user SID at an early startup stage may be an indication of a persistent mechanism on boot that is being actively abused.

## Goal

Attackers aim to get persistence to continue operating even after a reboot.

## Response

Check if the CGO (causality group owner) is familiar and if any configuration, parameters, or registry keys have been modified.

## Variation 1: Execution of an uncommon process with a local/domain user SID at an early startup stage with suspicious characteristics

Name: Execution of an uncommon process with a local/domain user SID at an early startup stage with suspicious characteristics
Severity: Low

## Variation 2: Execution of an uncommon process with a local/domain user SID at an early startup stage with uncommon characteristics

Name: Execution of an uncommon process with a local/domain user SID at an early startup stage with uncommon characteristics
Severity: Low
