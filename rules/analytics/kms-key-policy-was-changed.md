# KMS key policy was changed

ID: analytics/kms-key-policy-was-changed
Severity: Low
Type: analytics_bioc
MITRE: Account Manipulation (T1098), Account Manipulation: Additional Cloud Credentials (T1098.001)
Tactics: Privilege Escalation (TA0004), Persistence (TA0003)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Data Detection & Response

A cloud identity modified an AWS KMS key policy.

## Goal

Modify KMS key policies to gain unauthorized access to encrypted data or to deny access to resources encrypted using this key.

## Response

Investigate any unusual activity originating from the suspected identity. Confirm if the identity is authorized to modify KMS key policies. Review the KMS key policy changes to ensure they are legitimate.

## Variation 1: KMS key policy was modified to include a foreign principal

Name: KMS key policy was modified to include a foreign principal
Severity: Medium
Description: A cloud identity modified a KMS key policy to include a foreign principal in an unknown account while bypassing the AWS PutKeyPolicy safety check. This could lead to a 'lockout' state where no users in the account have permission to manage or use the key, effectively making encrypted data irrecoverable.
Goal: Grant access to encryption keys to an external account under their control. Permanently deny access to encrypted data by creating a key policy lockout state, typical of data destruction or ransomware attacks.
Response: Verify if the foreign principal is authorized to have access to this key. Investigate the relationship between the current account and the foreign account. Review the extent of permissions granted to the foreign principal.
MITRE: Data Encrypted for Impact (T1486), Data Destruction (T1485)
Tactics: Impact (TA0040)

## Variation 2: Unusual KMS key policy modification

Name: Unusual KMS key policy modification
Severity: Medium
Description: A Cloud identity that usually does not perform this action modified an AWS KMS key policy.

## Variation 3: Failed attempt to change KMS key policy

Name: Failed attempt to change KMS key policy
Description: A cloud identity failed to modify an AWS KMS key policy.
