# AWS SageMaker notebook instance not configured with data encryption at rest using KMS key
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_SAGEMAKER_NOTEBOOK_INSTANCE
Clouds: AWS
FID: 60000438
FType: AWS SageMaker notebook instance not configured with data encryption at rest using KMS key
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-sagemaker-notebook-instance-not-configured-with-data-encryption-at-rest-using-kms-key

## Description

Unencrypted data stored on AWS SageMaker notebook instances risks unauthorized access and data breaches. SageMaker notebook instances, by default, may not encrypt data at rest. This leaves sensitive data vulnerable to various attacks if the underlying storage is compromised. AWS SageMaker offers encryption at rest for notebook instances using customer-managed or AWS-managed KMS keys. Failure to enable this setting exposes data to potential theft or unauthorized modification. Attackers gaining access to the underlying storage could easily exfiltrate sensitive information. A data breach resulting from this misconfiguration could lead to significant financial losses, regulatory penalties, and reputational damage. Encrypting data at rest ensures that even if the storage is compromised, the data remains unreadable without the appropriate decryption key, significantly reducing the risk of data breaches. Implement encryption at rest for all SageMaker notebook instances using an AWS managed KMS key. Regularly review and audit the encryption settings to ensure they remain properly configured and aligned with security best practices. Employ strong access controls for the KMS key itself to further limit access. For more details: https://docs.aws.amazon.com/sagemaker/latest/dg/encryption-at-rest.html

## Remediation

Manual steps: AWS SageMaker Notebook Instance - Manual remediation steps: AWS SageMaker notebook instance cannot be configured with data encryption at rest once it is created. You need to create a new notebook instance with encryption at rest using the KMS key; migrate all required data from the reported notebook instance to the newly created notebook instance before you delete the reported notebook instance. To create a New AWS SageMaker notebook instance, Log in to AWS console Navigate to the AWS SageMaker dashboard Choose Notebook instances and then choose 'Create notebook instance' On the Create notebook instance page, From the 'Permissions and encryption' section, select the KMS key from the 'Encryption key - optional' dropdown list. If no KMS keys already, you have to create a KMS key first. Choose other parameters as per your requirement and click on the 'Create notebook instance' button To delete reported notebook instance, Log in to AWS console Navigate to the AWS SageMaker dashboard Choose Notebook instances and Choose the reported notebook instance Click on the 'Actions' dropdown menu and, select the 'Stop' option, and when instance stops, select the 'Delete' option. Within Delete dialog box, click the Delete button to confirm the action.
