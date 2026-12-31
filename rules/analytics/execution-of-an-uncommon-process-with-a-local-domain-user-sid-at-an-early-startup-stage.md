# Execution of an uncommon process with a local/domain user SID at an early startup stage
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Boot or Logon Autostart Execution (T1547)
ReqData: XDR Agent
Tags: Generic Persistence Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/execution-of-an-uncommon-process-with-a-local-domain-user-sid-at-an-early-startup-stage

## Description

Execution of an uncommon process with a local/domain user SID at an early startup stage may be an indication of a persistent mechanism on boot that is being actively abused.

## Attacker's goals

Attackers aim to get persistence to continue operating even after a reboot.

## Investigative actions

Check if the CGO (causality group owner) is familiar and if any configuration, parameters, or registry keys have been modified.

## Variations (fields that differ from the rule above)

### Execution of an uncommon process with a local/domain user SID at an early startup stage with suspicious characteristics
Sev: Low

### Execution of an uncommon process with a local/domain user SID at an early startup stage with uncommon characteristics
Sev: Low
