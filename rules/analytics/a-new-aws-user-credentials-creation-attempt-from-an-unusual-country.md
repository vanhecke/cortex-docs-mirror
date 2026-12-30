# A new AWS user credentials creation attempt from an unusual country

ID: analytics/a-new-aws-user-credentials-creation-attempt-from-an-unusual-country
Severity: Low
Type: analytics
MITRE: Create Account: Cloud Account (T1136.003), Create Account (T1136), Account Manipulation: Additional Cloud Credentials (T1098.001)
Tactics: Persistence (TA0003)
Data sources: AWS Audit Log
Modules: Cloud

A new AWS user was created from an unusual country and a login profile or access key credential-creation attempt was subsequently made for that user. This combination of activities from an unfamiliar location may indicate an attacker establishing persistent access.

## Goal

Create a backdoor IAM user with usable credentials from an unfamiliar location, establishing persistent access to the AWS environment.

## Response

Verify whether the identity that created the user is legitimate and authorized. Investigate the source country - determine if it belongs to a known VPN, proxy, or threat actor. Check what additional API calls were made by the identity. Examine the newly created user permissions and any subsequent activity. Review whether the created credentials have been used.

## Variation 1: A new AWS user with successfully created credentials from an unusual country

Name: A new AWS user with successfully created credentials from an unusual country
Severity: Medium
Goal: Create a backdoor IAM user with usable credentials from an unfamiliar location, establishing persistent access to the AWS environment. Maintain persistence in cloud environments.
Response: Verify whether the identity that created the user is legitimate and authorized. Investigate the source country - determine if it belongs to a known VPN, proxy, or threat actor. Check what additional API calls were made by the identity. Examine the newly created user permissions and any subsequent activity. Review whether the created credentials have been used. Examine what additional API calls were made by the newly created credentials.
