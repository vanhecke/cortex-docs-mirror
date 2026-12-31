# LOLBAS executable injects into another process
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Process Injection (T1055)
ReqData: XDR Agent
Tags: Injection Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/lolbas-executable-injects-into-another-process

## Description

A signed binary, which can be abused to run code, injected code to another process.

## Attacker's goals

Gain code execution on the host and evade security controls.

## Investigative actions

Check whether the injecting process is benign, and if this was a desired behavior as part of its normal execution flow.

## Variations (fields that differ from the rule above)

### LOLBAS executable injects into another process under an uncommon CGO
Sev: Low
