# Execution of an uncommon process at an early startup stage by Windows system binary
Sev: Low
Tactic: Persistence (TA0003)
Tech: Boot or Logon Autostart Execution (T1547)
ReqData: XDR Agent
Tags: Generic Persistence Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/execution-of-an-uncommon-process-at-an-early-startup-stage-by-windows-system-binary

## Description

Uncommon execution of an executable found in an early startup stage by Windows system binary.

## Attacker's goals

Attackers aim to get persistence to continue operating even after a reboot.

## Investigative actions

Check if the Causality Group Owner (CGO) has a related persistence mechanism that may have been abused by an attacker.

## Variations (fields that differ from the rule above)

### Execution of an uncommon process at an early startup stage by Windows system binary with suspicious characteristics

### Execution of an uncommon process at an early startup stage by Windows system binary with uncommon characteristics
