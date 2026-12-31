# Suspicious data access by user in Salesforce
Sev: Informational
Tactic: Collection (TA0009)
Tech: Data from Cloud Storage (T1530)
ReqData: Salesforce
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Salesforce
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-data-access-by-user-in-salesforce

## Description

A user accessed an abnormal amount of data in Salesforce.

## Attacker's goals

Attackers aim to exfiltrate sensitive CRM data by exploiting authorized API access.

## Investigative actions

Identify the user who performed the request and validate it is authorized to do it. Check which objects were accessed by the user and verify it is a normal behavior for it. Determine if the volume of data exceeds the user's historical baseline or documented business purpose. Verify the source IP address of the API calls and check if it from a trusted address.

## Variations (fields that differ from the rule above)

### Suspicious data access by user in Salesforce with risky characteristics
Sev: Low

**Description:**
A user accessed an abnormal amount of data in Salesforce. The operation was done with risky characteristics.

### Suspicious data access by user in Salesforce by Agentforce with risky characteristics
Sev: Low

**Description:**
A user accessed an abnormal amount of data in Salesforce. The operation was done with risky characteristics.
