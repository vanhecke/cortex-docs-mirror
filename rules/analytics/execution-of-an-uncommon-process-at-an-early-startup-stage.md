# Execution of an uncommon process at an early startup stage
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Boot or Logon Autostart Execution (T1547)
ReqData: XDR Agent
Tags: Generic Persistence Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/execution-of-an-uncommon-process-at-an-early-startup-stage

## Description

Uncommon execution of an executable found in an early startup stage.

## Attacker's goals

Adversaries continuously find and develop new undetectable, novel methods of launching malware during startup. Attackers aim to get persistence to continue operating even after a reboot.

## Investigative actions

Check if the CGO (causality group owner) is familiar and if one of it configuration/parameters/registry keys has been modified.

## Variations (fields that differ from the rule above)

### Execution of an uncommon process at an early startup stage with suspicious characteristics
Sev: Low

### Execution of an uncommon process at an early startup stage with uncommon characteristics
Sev: Low
