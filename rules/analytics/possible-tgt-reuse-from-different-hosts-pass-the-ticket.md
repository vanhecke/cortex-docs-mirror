# Possible TGT reuse from different hosts (pass the ticket)
Sev: Informational
Tactic: Lateral Movement (TA0008)
Tech: Use Alternate Authentication Material: Pass the Ticket (T1550.003)
ReqData: XDR Agent
DetMods: Identity Analytics
ActP: 14 Days
TestP: 10 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-tgt-reuse-from-different-hosts-pass-the-ticket

## Description

We observed two different hosts sending TGS using the same TGT. This may indicate a TGT was stolen and passed to another host.

## Attacker's goals

Lateral movement using stolen user-account credentials.

## Investigative actions

Check if the mentioned hosts are not the same, and investigate if the ticket was stolen from one of them.

## Variations (fields that differ from the rule above)

### TGT reuse from different hosts (pass the ticket)
Sev: Low
