# AWS Elastic File System (EFS) with encryption for data at rest is disabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EFS_MOUNT_TARGET
Clouds: AWS
FID: 60000171
FType: AWS Elastic File System (EFS) with encryption for data at rest is disabled
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-elastic-file-system-efs-with-encryption-for-data-at-rest-is-disabled

## Description

AWS Elastic File System (EFS) instances lacking encryption at rest present a significant security risk. Sensitive data stored within these file systems is vulnerable to unauthorized access if the system is compromised. EFS offers server-side encryption using AWS-managed keys ('aws:kms') or customer-managed keys ('customer:kms'). Disabling this feature exposes data to potential breaches, data exfiltration, and non-compliance issues. Attackers gaining unauthorized access could steal sensitive information or disrupt operations. The impact of this misconfiguration is severe, potentially leading to data breaches, regulatory fines, and reputational damage. Encrypting data at rest ensures that even if an attacker compromises the EFS instance, the data remains unreadable without the appropriate decryption keys. This is a critical security best practice for protecting sensitive data. To mitigate this, ensure that all EFS instances are configured with server-side encryption. Choose either AWS-managed keys or customer-managed keys based on your organization's key management strategy. Regularly audit your EFS configurations to ensure encryption remains enabled and correctly configured.

## Remediation

Manual steps: EFS Mount Target - Manual remediation steps: AWS EFS Encryption of data at rest can only be enabled during file system creation. So to resolve this alert, create a new EFS with encryption enabled, then migrate all required file data from the reported EFS to this newly created EFS and delete reported EFS. To create a new EFS with encryption enabled, perform the following: Sign in to the AWS console In the console, select the specific region from the region drop-down on the top right corner, for which the alert is generated Navigate to the EFS dashboard Click on 'File systems' (Left Panel) Click on the 'Create file system' button On the 'Create file system' pop-up window, Click on 'Customize' button to replicate the configurations of alerted file system as required Ensure 'Enable encryption of data at rest' is selected On the 'Review and create' step, Review all your setting and click on the 'Create' button To delete reported EFS which does not has encryption, perform the following: Sign in to the AWS console In the console, select the specific region from the region drop-down on the top right corner, for which the alert is generated Navigate to the EFS dashboard Click on 'File systems' (Left Panel) Select the reported file system Click on 'Delete' button In the 'Delete file system' popup box, To confirm the deletion enter the file system's ID and Click on 'Confirm'
