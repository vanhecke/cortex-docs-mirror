# Execution of an uncommon process at an early startup stage by Windows system binary

ID: analytics/execution-of-an-uncommon-process-at-an-early-startup-stage-by-windows-system-binary
Severity: Low
Type: analytics_bioc
MITRE: Boot or Logon Autostart Execution (T1547)
Tactics: Persistence (TA0003)
Data sources: XDR Agent
Tags: Generic Persistence Analytics

Uncommon execution of an executable found in an early startup stage by Windows system binary.

## Goal

Attackers aim to get persistence to continue operating even after a reboot.

## Response

Check if the Causality Group Owner (CGO) has a related persistence mechanism that may have been abused by an attacker.

## Variation 1: Execution of an uncommon process at an early startup stage by Windows system binary with suspicious characteristics

Name: Execution of an uncommon process at an early startup stage by Windows system binary with suspicious characteristics

## Variation 2: Execution of an uncommon process at an early startup stage by Windows system binary with uncommon characteristics

Name: Execution of an uncommon process at an early startup stage by Windows system binary with uncommon characteristics
