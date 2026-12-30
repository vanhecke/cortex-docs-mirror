# Execution of an uncommon process at an early startup stage

ID: analytics/execution-of-an-uncommon-process-at-an-early-startup-stage
Severity: Informational
Type: analytics_bioc
MITRE: Boot or Logon Autostart Execution (T1547)
Tactics: Persistence (TA0003)
Data sources: XDR Agent
Tags: Generic Persistence Analytics

Uncommon execution of an executable found in an early startup stage.

## Goal

Adversaries continuously find and develop new undetectable, novel methods of launching malware during startup. Attackers aim to get persistence to continue operating even after a reboot.

## Response

Check if the CGO (causality group owner) is familiar and if one of it configuration/parameters/registry keys has been modified.

## Variation 1: Execution of an uncommon process at an early startup stage with suspicious characteristics

Name: Execution of an uncommon process at an early startup stage with suspicious characteristics
Severity: Low

## Variation 2: Execution of an uncommon process at an early startup stage with uncommon characteristics

Name: Execution of an uncommon process at an early startup stage with uncommon characteristics
Severity: Low
