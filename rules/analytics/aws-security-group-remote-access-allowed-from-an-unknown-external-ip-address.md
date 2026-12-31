# AWS Security Group remote access allowed from an unknown external IP address
Sev: Low
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify System Firewall: Cloud Firewall (T1686.001)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/aws-security-group-remote-access-allowed-from-an-unknown-external-ip-address

## Description

A cloud identity has modified the ingress rules to allow unfamiliar ip addresses SSH or RDP access.

## Attacker's goals

Obtaining persistency persistence by creating a direct, reliable backdoor that allows them to remotely control the system without needing to re-exploit it.

## Investigative actions

Investigate any unusual activity originating from the suspected identity and any activity performed from the newly added ip addresses.
