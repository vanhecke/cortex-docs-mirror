# AWS SSM association created with inventory collection document

ID: analytics/aws-ssm-association-created-with-inventory-collection-document
Severity: Informational
Type: analytics_bioc
MITRE: Remote System Discovery (T1018), Cloud Administration Command (T1651)
Tactics: Discovery (TA0007), Execution (TA0002)
Data sources: AWS Audit Log
Modules: Cloud
Tags: SSM Remote Management Analytics

An identity created an AWS Systems Manager State Manager association using the AWS-GatherSoftwareInventory document. This document collects software inventory from managed instances and can be used by attackers for host discovery and enumeration.

## Goal

Enumerating managed hosts and installed software across the environment to identify targets for lateral movement or further exploitation.

## Response

Verify if the identity intended to create the SSM association. Examine the targets of the association to determine the scope of inventory collection. Follow further actions taken by the identity to detect potential lateral movement.

## Variation 1: Unusual AWS SSM association created with inventory collection document

Name: Unusual AWS SSM association created with inventory collection document
Severity: Low
