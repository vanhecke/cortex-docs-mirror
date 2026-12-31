# AWS KMS Key scheduled for deletion
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_KMS_KEY_ROTATION_STATUS
Clouds: AWS
FID: 60000169
FType: AWS KMS Key scheduled for deletion
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1485 (T1485)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-kms-key-scheduled-for-deletion

## Description

AWS KMS keys scheduled for deletion pose a significant security risk due to the irreversible nature of key deletion. Data encrypted with these keys becomes permanently inaccessible after deletion, leading to data loss and potential business disruption. The AWS KMS service allows scheduling keys for deletion. Incorrectly scheduling a key for deletion, especially those used for critical applications, can result in data unavailability and business interruption. Attackers could exploit this misconfiguration by triggering the deletion of essential encryption keys, rendering sensitive data inaccessible. The impact of this misconfiguration is data loss and potential business disruption. Recovering data encrypted with a deleted key is impossible. The best practice of disabling keys instead of deleting them ensures data remains accessible while preventing unauthorized use. This prevents accidental or malicious data loss. To mitigate this risk, disable keys instead of deleting them unless absolutely certain they are no longer needed. Regularly review scheduled key deletions. Implement robust change management processes to prevent accidental deletion of critical keys. Employ strong access controls to restrict who can schedule key deletions.

## Remediation

Manual steps: AWS KMS Key Rotation Status - Manual remediation steps: You should delete a KMS key only when you are sure that you don't need to use it anymore. To fix this alert, If you sure you no longer need a reported KMS key; dismiss the alert. If you are not sure, consider disabling the KMS key instead of deleting it. To enable KMS CMKs which are scheduled for deletion, perform the following: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to Key Management Service (KMS) Click on 'Customer managed keys' (Left Panel) Select reported KMS Customer managed key Click on 'Key actions' dropdown Click on 'Cancel key deletion' Click on 'Enable'
