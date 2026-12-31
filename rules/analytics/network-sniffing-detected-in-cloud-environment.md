# Network sniffing detected in Cloud environment
Sev: Informational
Tactic: Credential Access (TA0006); Discovery (TA0007)
Tech: Network Sniffing (T1040)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/network-sniffing-detected-in-cloud-environment

## Description

A network sniffing tool was used in a cloud environment.

## Attacker's goals

Adversaries may sniff network traffic to capture information about an environment, including authentication material passed over the network.

## Investigative actions

Check the targeted resources and the sniffing policy. Check The cloud identity activity prior/after the network sniffing.

## Variations (fields that differ from the rule above)

### Unusual Network sniffing detected in Cloud environment
Sev: Low

### Successful Network sniffing detected in Cloud environment
