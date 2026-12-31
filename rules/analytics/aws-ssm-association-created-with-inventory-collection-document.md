# AWS SSM association created with inventory collection document
Sev: Informational
Tactic: Discovery (TA0007); Execution (TA0002)
Tech: Remote System Discovery (T1018); Cloud Administration Command (T1651)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: SSM Remote Management Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/aws-ssm-association-created-with-inventory-collection-document

## Description

An identity created an AWS Systems Manager State Manager association using the AWS-GatherSoftwareInventory document. This document collects software inventory from managed instances and can be used by attackers for host discovery and enumeration.

## Attacker's goals

Enumerating managed hosts and installed software across the environment to identify targets for lateral movement or further exploitation.

## Investigative actions

Verify if the identity intended to create the SSM association. Examine the targets of the association to determine the scope of inventory collection. Follow further actions taken by the identity to detect potential lateral movement.

## Variations (fields that differ from the rule above)

### Unusual AWS SSM association created with inventory collection document
Sev: Low
