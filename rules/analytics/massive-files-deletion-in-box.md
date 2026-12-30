# Massive files deletion in Box

ID: analytics/massive-files-deletion-in-box
Severity: Informational
Type: analytics
MITRE: Data Destruction (T1485)
Tactics: Impact (TA0040)
Data sources: Box Audit Log
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Data Detection & Response

A user deleted a large amount of data in Box. This behavior may indicate that the data is being wiped.

## Goal

An attacker may delete files from a SaaS service to wipe data from the organization.

## Response

Investigate the source account and verify if it was compromised or performed an authorized activity. Review the files that were deleted to determine if they contain sensitive or critical data. Monitor the account for any further suspicious actions.

## Variation 1: Massive files deletion in Box with suspicious parameters

Name: Massive files deletion in Box with suspicious parameters
Severity: Low
Description: A suspicious user deleted a large amount of data in Box. This behavior may indicate that the data is being wiped.
