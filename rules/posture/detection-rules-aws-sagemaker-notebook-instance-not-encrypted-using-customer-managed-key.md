# AWS SageMaker notebook instance not encrypted using Customer Managed Key
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_SAGEMAKER_NOTEBOOK_INSTANCE
Clouds: AWS
FID: 60000444
FType: AWS SageMaker notebook instance not encrypted using Customer Managed Key
GenFinding: yes
Tactic: TA0009 (TA0009)
Tech: T1530 (T1530)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-sagemaker-notebook-instance-not-encrypted-using-customer-managed-key

## Description

Unencrypted AWS SageMaker notebook instances with Customer Managed Keys (CMKs) present a significant security risk, allowing unauthorized access to sensitive data stored within them. SageMaker notebook instances store sensitive data, including code, models, and datasets. Using AWS-managed keys for encryption provides less granular control than CMKs. Attackers exploiting a misconfiguration could gain access to this data, leading to data breaches, intellectual property theft, or regulatory non-compliance. The impact of this misconfiguration includes unauthorized data access, potential data breaches, and significant financial and reputational damage. Using CMKs allows for more granular control over encryption keys, improving security posture and compliance with data protection regulations. Stronger encryption helps prevent data loss and ensures confidentiality. To mitigate this risk, encrypt all SageMaker notebook instances using CMKs. Regularly audit encryption settings and ensure CMKs are rotated according to security best practices. Implement robust access controls to limit who can manage and access these keys.

## Remediation

Manual steps: AWS SageMaker Notebook Instance - Manual remediation steps: AWS SageMaker notebook instance encryption cannot be modified once it is created. You need to create a new notebook instance with encryption using a custom KMS key; migrate all required data from the reported notebook instance to the newly created notebook instance before you delete the reported notebook instance. To create a New AWS SageMaker notebook instance, Log in to AWS console Navigate to the AWS SageMaker dashboard Choose Notebook instances and then choose 'Create notebook instance' On the Create notebook instance page, within the 'Permissions and encryption' section, From the 'Encryption key - optional' dropdown list, choose a custom KMS key for the new SageMaker notebook instance. Choose other parameters as per your requirement and click on the 'Create notebook instance' button To delete reported notebook instance, Log in to AWS console Navigate to the AWS SageMaker dashboard Choose Notebook instances and Choose the reported notebook instance Click on the 'Actions' dropdown menu, select the 'Stop' option, and when instance stops, select the 'Delete' option. Within Delete dialog box, click the Delete button to confirm the action.
