# Encryption Key Without Rotation Used to Encrypt Sensitive Data Assets

ID: posture/detection-rules-encryption-key-without-rotation-used-to-encrypt-sensitive-data-assets
Severity: Medium
Type: Detection
MITRE: T1133 (T1133) (T1133)
Tactics: TA0009 (TA0009) (TA0009)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This rule detects encryption keys that are used to protect sensitive data assets but do not have rotation enabled. Regularly rotating encryption keys helps prevent long-term exposure and limits the impact in the event of key compromise. Stale keys are a common target in ransomware attacks, as attackers may exploit long-lived credentials to maintain persistent access or to encrypt data with a compromised key. Organizations should enforce automatic key rotation policies to enhance the security of encrypted data.

## Response

Manual steps: AWS KMS Key Rotation Status - Enable automatic key rotation: Navigate to the Key Management Service (KMS) dashboard in the AWS environment. On the left panel, click on Customer managed keys. Select the KMS key {entity} used to encrypt sensitive data. In the key details page, scroll down to the Key rotation section. Click on Enable automatic rotation to allow AWS to rotate the key annually.
