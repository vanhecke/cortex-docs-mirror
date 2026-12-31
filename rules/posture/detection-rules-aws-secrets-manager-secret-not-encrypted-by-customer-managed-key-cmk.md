# AWS Secrets Manager secret not encrypted by Customer Managed Key (CMK)
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_SECRETS_MANAGER_SECRET
Clouds: AWS
FID: 60000606
FType: AWS Secrets Manager secret not encrypted by Customer Managed Key (CMK)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-secrets-manager-secret-not-encrypted-by-customer-managed-key-cmk

## Description

AWS Secrets Manager secrets encrypted with the default AWS managed key are vulnerable to potential data breaches. Using the default key means AWS controls the encryption, increasing the risk if AWS's key management is compromised. Secrets Manager provides a secure storage service for sensitive data. However, relying on the default AWS managed key for encryption reduces organizational control and increases the risk of unauthorized access. Attackers gaining access to the AWS managed key could decrypt all secrets encrypted with it. A compromised default key could expose all secrets encrypted with it, leading to data breaches, credential theft, and potential service disruptions. Using CMKs provides better control, compliance, and reduces the risk of unauthorized access to sensitive information stored within Secrets Manager. Implement a policy mandating the use of CMKs for all Secrets Manager secrets. Regularly audit secrets' encryption settings to identify and remediate any secrets still using the default AWS managed key. Rotate CMKs according to a defined schedule to further enhance security.

## Remediation

To change the encryption key for a Secrets Manager secret: Open the Secrets Manager console at https://console.aws.amazon.com/secretsmanager/. From the list of secrets, choose the reported secret. On the secret details page, in the Secrets details section, choose Actions, and then choose 'Edit encryption key'. in the 'Encryption key' section choose the Customer Managed Key created and managed by you in AWS Key Management Service (KMS) based on your business requirement. Click 'Save' button to save the changes. Note: When using customer-managed CMKs to encrypt Secrets Manager secret, Ensure authorized entities have access to the key and its associated operations.
