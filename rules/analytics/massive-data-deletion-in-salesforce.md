# Massive data deletion in Salesforce

ID: analytics/massive-data-deletion-in-salesforce
Severity: Informational
Type: analytics
MITRE: Data Destruction (T1485)
Tactics: Impact (TA0040)
Data sources: Salesforce
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Data Detection & Response, Salesforce

A user deleted a large amount of data in Salesforce. This behavior may indicate that the data is being wiped.

## Goal

An attacker may delete files from a SaaS service to wipe data from the organization.

## Response

Investigate the source account and verify if it was compromised or performed an authorized activity. Review the files that were deleted to determine if they contain sensitive or critical data. Monitor the account for any further suspicious actions.

## Variation 1: Excessive data deletion in Salesforce with risky characteristics

Name: Excessive data deletion in Salesforce with risky characteristics
Severity: Low
Description: A suspicious user deleted a large amount of data in Salesforce. This behavior may indicate that the data is being wiped.

## Variation 2: Excessive data deletion in Salesforce by Agentforce with risky characteristics

Name: Excessive data deletion in Salesforce by Agentforce with risky characteristics
Severity: Low
Description: A suspicious user deleted a large amount of data in Salesforce. This behavior may indicate that the data is being wiped.
