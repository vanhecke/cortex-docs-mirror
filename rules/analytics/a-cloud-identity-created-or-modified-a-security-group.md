# A cloud identity created or modified a security group

ID: analytics/a-cloud-identity-created-or-modified-a-security-group
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify System Firewall: Cloud Firewall (T1686.001)
Tactics: Defense Impairment (TA0112)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud

A cloud identity created or modified a security group.

## Goal

Bypass network security controls to gain access to restricted cloud resources.

## Response

Check which security rules were added or modified. Check whether the identity that modified the security group rules is permitted to perform such action. Check which cloud resources can be affected by the security group.

## Variation 1: A cloud identity opened a security group to the Internet

Name: A cloud identity opened a security group to the Internet
Severity: Medium
Description: A cloud identity modified a security group to allow network access from the Internet.

## Variation 2: A cloud identity opened a security group to an unknown IP

Name: A cloud identity opened a security group to an unknown IP
Severity: Low
Description: A cloud identity modified a security group to allow network access from an unknown IP.
