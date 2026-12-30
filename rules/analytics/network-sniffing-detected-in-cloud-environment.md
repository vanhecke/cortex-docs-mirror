# Network sniffing detected in Cloud environment

ID: analytics/network-sniffing-detected-in-cloud-environment
Severity: Informational
Type: analytics_bioc
MITRE: Network Sniffing (T1040)
Tactics: Credential Access (TA0006), Discovery (TA0007)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud

A network sniffing tool was used in a cloud environment.

## Goal

Adversaries may sniff network traffic to capture information about an environment, including authentication material passed over the network.

## Response

Check the targeted resources and the sniffing policy. Check The cloud identity activity prior/after the network sniffing.

## Variation 1: Unusual Network sniffing detected in Cloud environment

Name: Unusual Network sniffing detected in Cloud environment
Severity: Low

## Variation 2: Successful Network sniffing detected in Cloud environment

Name: Successful Network sniffing detected in Cloud environment
