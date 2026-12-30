# Suspicious Network Connection Originating from AWS SSM Agent

ID: analytics/suspicious-network-connection-originating-from-aws-ssm-agent
Severity: Medium
Type: analytics_bioc
MITRE: Application Layer Protocol (T1071), Exfiltration Over C2 Channel (T1041)
Tactics: Command and Control (TA0011), Exfiltration (TA0010)
Data sources: XDR Agent
Modules: Cloud
Tags: SSM Remote Management Analytics

A process spawned by the AWS SSM agent connected to an anonymous tunnel or TOR IP outside AWS. This may indicate the SSM agent was abused for command and control or data exfiltration.

## Goal

Abuse the Amazon SSM agent to establish a covert command and control channel or exfiltrate data outside the cloud environment.

## Response

Verify the process spawned by SSM agent and validate its legitimacy. Inspect the destination IP and ASN in threat intelligence feeds. Review recent SSM document executions on the affected host.
