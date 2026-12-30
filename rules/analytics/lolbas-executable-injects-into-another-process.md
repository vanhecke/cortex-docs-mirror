# LOLBAS executable injects into another process

ID: analytics/lolbas-executable-injects-into-another-process
Severity: Informational
Type: analytics_bioc
MITRE: Process Injection (T1055)
Tactics: Stealth (TA0005)
Data sources: XDR Agent
Tags: Injection Analytics

A signed binary, which can be abused to run code, injected code to another process.

## Goal

Gain code execution on the host and evade security controls.

## Response

Check whether the injecting process is benign, and if this was a desired behavior as part of its normal execution flow.

## Variation 1: LOLBAS executable injects into another process under an uncommon CGO

Name: LOLBAS executable injects into another process under an uncommon CGO
Severity: Low
