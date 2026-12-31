# Execution of an uncommon process with a local/domain user SID at early startup by a system binary
Sev: Low
Tactic: Persistence (TA0003)
Tech: Boot or Logon Autostart Execution (T1547)
ReqData: XDR Agent
Tags: Generic Persistence Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/execution-of-an-uncommon-process-with-a-local-domain-user-sid-at-early-startup-by-a-system-binary

## Description

Execution of an uncommon process with a local/domain user SID at early startup by a system binary may be an indication of a persistent mechanism on boot that is being actively abused.

## Attacker's goals

Attackers aim to get persistence to continue operating even after a reboot.

## Investigative actions

Check if the Causality Group Owner (CGO) has a related persistence mechanism that may have been abused by an attacker.

## Variations (fields that differ from the rule above)

### Execution of an uncommon process with a local/domain user SID at early startup by a system binary - Explorer CGO
Sev: Informational

**Investigative actions:**
Check if the user is responsible for the action process creation; otherwise, examine the Run//RunOnce (Autoruns) registry keys for possible persistence.

### Execution of an uncommon process with a local/domain user SID at early startup with suspicious characteristics

### Execution of an uncommon process with a local/domain user SID at early startup with uncommon characteristics
