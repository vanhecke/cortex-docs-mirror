# Massive files sharing to external user in Slack
Sev: Informational
Tactic: Exfiltration (TA0010)
Tech: Exfiltration Over Web Service (T1567)
ReqData: Slack Audit Log
DetMods: Identity Threat Module
Tags: Slack
ActP: 14 Days
TestP: 3 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/massive-files-sharing-to-external-user-in-slack

## Description

A user shared a large amount of data in Slack. This behavior may indicate that the data is being exfiltrated.

## Attacker's goals

An attacker may share files from a SaaS service to exfiltrate data from the organization.

## Investigative actions

Investigate the source account and verify if it was compromised or performed an authorized activity. Review the files that were shared to determine if they contain sensitive or critical data. Review the recipients of the share to determine if they are authorized to receive the data. Monitor the account for any further suspicious actions.

## Variations (fields that differ from the rule above)

### Massive file sharing to external user in Slack with suspicious characteristics
Sev: Low

**Description:**
A suspicious user shared a large amount of data in Slack. This behavior may indicate that the data is being exfiltrated.
