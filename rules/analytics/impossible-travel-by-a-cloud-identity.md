# Impossible travel by a cloud identity
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts: Cloud Accounts (T1078.004)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: OCI Analytics
ActP: 14 Days
TestP: 2 Hours
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/impossible-travel-by-a-cloud-identity

## Description

Cloud identity activity detected from distant geographic regions within an short time window. This suggests unauthorized use of credentials, possibly indicating a compromised account.

## Attacker's goals

Obtain and abuse credentials of cloud accounts.

## Investigative actions

Verify if the identity's credentials have been compromised. Examine the recent activity of the identity in question.

## Variations (fields that differ from the rule above)

### Impossible travel by an unusual cloud identity
Sev: Low
