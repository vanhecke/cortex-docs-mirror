# A compressed file was exfiltrated over SSH
Sev: Informational
Tactic: Exfiltration (TA0010)
Tech: Exfiltration Over Alternative Protocol (T1048)
ReqData: XDR Agent
Tags: Kubernetes - AGENT, Containers
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-compressed-file-was-exfiltrated-over-ssh

## Description

Exfiltration of a compressed file over SSH.

## Attacker's goals

Attackers may try to exfiltrate data over encrypted network protocol.

## Investigative actions

[shared B0244]

## Variations (fields that differ from the rule above)

### A compressed file was exfiltrated over SSH from a Kubernetes pod
