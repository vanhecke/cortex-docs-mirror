# New cloud identity created with administrative policy
Sev: Low
Tactic: Persistence (TA0003)
Tech: Create Account: Cloud Account (T1136.003); Create Account (T1136); Account Manipulation: Additional Cloud Credentials (T1098.001)
ReqData: AWS Audit Log; Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/new-cloud-identity-created-with-administrative-policy

## Description

New cloud identity was created and assigned administrative policy.

## Attacker's goals

Escalate privileges in cloud environments.

## Investigative actions

Confirm whether this activity was intentional. Check for other API calls that were executed by the identity. Look for any suspicious behavior from the IAM user/role to whom the administrative policy was attached.

## Variations (fields that differ from the rule above)

### Administrative IAM User Created with Credentials

**Attacker's goals:**
Escalate privileges in cloud environments. Maintain persistence in cloud environments.

**Investigative actions:**
Confirm whether this activity was intentional. Check for other API calls that were executed by the identity. Look for any suspicious behavior from the IAM user/role to whom the administrative policy was attached. Examine what additional API calls were made by the identity or by the newly created access token.
