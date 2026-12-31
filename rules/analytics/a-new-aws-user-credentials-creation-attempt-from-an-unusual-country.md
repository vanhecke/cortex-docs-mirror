# A new AWS user credentials creation attempt from an unusual country
Sev: Low
Tactic: Persistence (TA0003)
Tech: Create Account: Cloud Account (T1136.003); Create Account (T1136); Account Manipulation: Additional Cloud Credentials (T1098.001)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-new-aws-user-credentials-creation-attempt-from-an-unusual-country

## Description

A new AWS user was created from an unusual country and a login profile or access key credential-creation attempt was subsequently made for that user. This combination of activities from an unfamiliar location may indicate an attacker establishing persistent access.

## Attacker's goals

Create a backdoor IAM user with usable credentials from an unfamiliar location, establishing persistent access to the AWS environment.

## Investigative actions

Verify whether the identity that created the user is legitimate and authorized. Investigate the source country - determine if it belongs to a known VPN, proxy, or threat actor. Check what additional API calls were made by the identity. Examine the newly created user permissions and any subsequent activity. Review whether the created credentials have been used.

## Variations (fields that differ from the rule above)

### A new AWS user with successfully created credentials from an unusual country
Sev: Medium

**Attacker's goals:**
Create a backdoor IAM user with usable credentials from an unfamiliar location, establishing persistent access to the AWS environment. Maintain persistence in cloud environments.

**Investigative actions:**
Verify whether the identity that created the user is legitimate and authorized. Investigate the source country - determine if it belongs to a known VPN, proxy, or threat actor. Check what additional API calls were made by the identity. Examine the newly created user permissions and any subsequent activity. Review whether the created credentials have been used. Examine what additional API calls were made by the newly created credentials.
