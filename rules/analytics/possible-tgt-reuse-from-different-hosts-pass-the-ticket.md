# Possible TGT reuse from different hosts (pass the ticket)

ID: analytics/possible-tgt-reuse-from-different-hosts-pass-the-ticket
Severity: Informational
Type: analytics
MITRE: Use Alternate Authentication Material: Pass the Ticket (T1550.003)
Tactics: Lateral Movement (TA0008)
Data sources: XDR Agent
Modules: Identity Analytics

We observed two different hosts sending TGS using the same TGT. This may indicate a TGT was stolen and passed to another host.

## Goal

Lateral movement using stolen user-account credentials.

## Response

Check if the mentioned hosts are not the same, and investigate if the ticket was stolen from one of them.

## Variation 1: TGT reuse from different hosts (pass the ticket)

Name: TGT reuse from different hosts (pass the ticket)
Severity: Low
