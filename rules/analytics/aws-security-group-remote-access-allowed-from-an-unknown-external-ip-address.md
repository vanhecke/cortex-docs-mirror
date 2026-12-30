# AWS Security Group remote access allowed from an unknown external IP address

ID: analytics/aws-security-group-remote-access-allowed-from-an-unknown-external-ip-address
Severity: Low
Type: analytics_bioc
MITRE: Disable or Modify System Firewall: Cloud Firewall (T1686.001)
Tactics: Defense Impairment (TA0112)
Data sources: AWS Audit Log
Modules: Cloud

A cloud identity has modified the ingress rules to allow unfamiliar ip addresses SSH or RDP access.

## Goal

Obtaining persistency persistence by creating a direct, reliable backdoor that allows them to remotely control the system without needing to re-exploit it.

## Response

Investigate any unusual activity originating from the suspected identity and any activity performed from the newly added ip addresses.
