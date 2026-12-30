# Public KMS Key Used to Encrypt Sensitive Data

ID: posture/detection-rules-public-kms-key-used-to-encrypt-sensitive-data
Severity: High
Type: Detection
MITRE: T1537 (T1537) (T1537)
Tactics: TA0001 (TA0001) (TA0001)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This rule detects public KMS keys that are being used to encrypt sensitive data. Using publicly accessible encryption keys undermines the security of encrypted data by increasing the risk of key misuse or unauthorized decryption. All encryption keys used for sensitive assets should be tightly controlled and restricted to trusted organizational entities.

## Response

Manual steps: AWS KMS Key Rotation Status - Remove the public access to the KMS: Navigate to the Key Management Service (KMS) dashboard in the AWS environment. On the left panel, click on Customer managed keys. Select the KMS key {entity}. Under the Key policy tab, click on Edit to modify permissions. Remove any statements that allow public or overly broad access, then click Save changes. It is also recommended to rotate the key if automatic rotation is not enabled or if compromise is suspected.
