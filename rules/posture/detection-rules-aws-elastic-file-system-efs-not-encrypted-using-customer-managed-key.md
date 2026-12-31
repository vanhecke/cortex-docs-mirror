# AWS Elastic File System (EFS) not encrypted using Customer Managed Key
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EFS_MOUNT_TARGET
Clouds: AWS
FID: 60000222
FType: AWS Elastic File System (EFS) not encrypted using Customer Managed Key
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-elastic-file-system-efs-not-encrypted-using-customer-managed-key

## Description

AWS Elastic File System (EFS) instances not encrypted with customer-managed keys represent a significant security risk. Failure to encrypt EFS data using customer-managed keys leaves sensitive data vulnerable to unauthorized access if the default AWS KMS keys are compromised. The AWS Elastic File System service allows encryption at rest using either AWS-managed or customer-managed keys. Using default keys relinquishes control over encryption key management, potentially increasing the risk of data breaches. An attacker gaining access to the default keys could decrypt and exfiltrate sensitive data stored within the EFS. A misconfiguration allowing unencrypted EFS access could lead to data loss, regulatory non-compliance, and reputational damage. Customer-managed keys provide granular control and auditable access to encryption keys, enhancing data security and minimizing the blast radius of a potential compromise. Employing customer-managed keys aligns with best practices for data protection and reduces reliance on AWS-managed keys. To mitigate this risk, encrypt all EFS instances with customer-managed keys. Regularly rotate these keys to further enhance security. Implement robust access control mechanisms for the KMS keys, granting only necessary permissions to authorized personnel. Monitor and audit key usage and access to maintain a secure posture.

## Remediation

Manual steps: EFS Mount Target - Manual remediation steps: AWS EFS Encryption of data at rest can only be enabled during file system creation. So to resolve this alert, create a new EFS with encryption enabled with the customer-managed key, then migrate all required data from the reported EFS to this newly created EFS and delete reported EFS. To create new EFS with encryption enabled, perform the following: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to EFS dashboard Click on 'File systems' (Left Panel) Click on 'Create file system' button On the 'Configure file system access' step, specify EFS details as per your requirements and Click on 'Next Step' On the 'Configure optional settings' step, Under 'Enable encryption' Choose 'Enable encryption of data at rest' and Select customer managed key [i.e. Other than (default)aws/elasticfilesystem] from 'Select KMS master key' dropdown list along with other parameters and Click on 'Next Step' On the 'Review and create' step, Review all your setting and Click on 'Create File System' button To delete reported EFS which does not has encryption, perform the following: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to EFS dashboard Click on 'File systems' (Left Panel) Select the reported file system Click on 'Actions' drop-down Click on 'Delete file system' In the 'Permanently delete file system' popup box, To confirm the deletion enter the file system's ID and Click on 'Delete File System'
