# AWS KMS customer managed external key expiring in 30 days or less
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_KMS_KEY_ROTATION_STATUS
Clouds: AWS
FID: 60000168
FType: AWS KMS customer managed external key expiring in 30 days or less
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-kms-customer-managed-external-key-expiring-in-30-days-or-less

## Description

AWS KMS customer-managed external keys expiring within 30 days pose a significant security risk. Failure to renew these keys before expiration renders them unusable, disrupting services dependent on them. AWS KMS manages customer-managed external keys, allowing for external key material import. Improper key management, such as failing to renew expiring keys, results in data encryption key unavailability, leading to service outages and potential data loss. Attackers could exploit this unavailability to gain unauthorized access or disrupt operations. The impact of this misconfiguration is service disruption and potential data loss. Data encrypted with the expired key becomes inaccessible. Regular key rotation is crucial for maintaining data confidentiality and operational resilience. It mitigates risks associated with compromised keys and improves overall security posture. To mitigate this, implement a robust key management process including automated renewal of expiring keys. Configure alerts for upcoming key expirations, at least 30 days prior. Regularly review and update your key management policies to ensure all keys are appropriately managed and rotated before expiration.

## Remediation

Manual steps: AWS KMS Key Rotation Status - Manual remediation steps: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to Key Management Service (KMS) Dashboard Click on Customer managed keys (Left Panel) Click on reported KMS Customer managed key Under 'Key material' section, Delete the existing key material before you reimport the key material by clicking on 'Delete key material' Click on 'Upload key material' Under 'Encrypted key material and import token' section, Reimport same encrypted key material and import token Under 'Expiration option', Select 'Key material expires' and choose new expiration date in 'Key material expires at' date box Click on 'Upload key material' button NOTE: Deleting key material makes all data encrypted under the customer master key (CMK) unrecoverable unless you later import the same key material into the CMK. The CMK is not affected by this operation.
