# Massive data deletion in Salesforce
Sev: Informational
Tactic: Impact (TA0040)
Tech: Data Destruction (T1485)
ReqData: Salesforce
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Data Detection & Response, Salesforce
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/massive-data-deletion-in-salesforce

## Description

A user deleted a large amount of data in Salesforce. This behavior may indicate that the data is being wiped.

## Attacker's goals

An attacker may delete files from a SaaS service to wipe data from the organization.

## Investigative actions

Investigate the source account and verify if it was compromised or performed an authorized activity. Review the files that were deleted to determine if they contain sensitive or critical data. Monitor the account for any further suspicious actions.

## Variations (fields that differ from the rule above)

### Excessive data deletion in Salesforce with risky characteristics
Sev: Low

**Description:**
A suspicious user deleted a large amount of data in Salesforce. This behavior may indicate that the data is being wiped.

### Excessive data deletion in Salesforce by Agentforce with risky characteristics
Sev: Low

**Description:**
A suspicious user deleted a large amount of data in Salesforce. This behavior may indicate that the data is being wiped.
