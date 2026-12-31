# Suspicious Network Connection Originating from AWS SSM Agent
Sev: Medium
Tactic: Command and Control (TA0011); Exfiltration (TA0010)
Tech: Application Layer Protocol (T1071); Exfiltration Over C2 Channel (T1041)
ReqData: XDR Agent
DetMods: Cloud
Tags: SSM Remote Management Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-network-connection-originating-from-aws-ssm-agent

## Description

A process spawned by the AWS SSM agent connected to an anonymous tunnel or TOR IP outside AWS. This may indicate the SSM agent was abused for command and control or data exfiltration.

## Attacker's goals

Abuse the Amazon SSM agent to establish a covert command and control channel or exfiltrate data outside the cloud environment.

## Investigative actions

Verify the process spawned by SSM agent and validate its legitimacy. Inspect the destination IP and ASN in threat intelligence feeds. Review recent SSM document executions on the affected host.
