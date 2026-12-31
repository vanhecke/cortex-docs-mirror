# AWS SageMaker notebook instance with root access enabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_SAGEMAKER_NOTEBOOK_INSTANCE
Clouds: AWS
FID: 60000522
FType: AWS SageMaker notebook instance with root access enabled
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-sagemaker-notebook-instance-with-root-access-enabled

## Description

SageMaker notebook instances with root access enabled pose a significant security risk, allowing users to perform unauthorized actions and potentially compromise the entire instance. SageMaker notebook instances provide computing environments for machine learning tasks. Enabling root access grants users complete control, including the ability to install malicious software, modify system files, or escalate privileges. This misconfiguration bypasses standard security controls and exposes the instance to various attacks, leading to data breaches or complete system compromise. The impact of this misconfiguration could be severe, ranging from data exfiltration to complete system takeover. Maintaining least privilege access is crucial; disabling root access minimizes the potential damage from compromised user accounts and reduces the attack surface. Restricting access to only necessary privileges ensures that even if a user account is compromised, the attacker's capabilities are limited. To mitigate this risk, disable root access on all SageMaker notebook instances unless required for specific lifecycle configurations. Regularly review and audit notebook instance configurations to ensure root access is only enabled when strictly necessary and promptly disable it once the task requiring root access is complete. Implement strong access controls and regularly monitor for suspicious activity.

## Remediation

Manual steps: AWS SageMaker Notebook Instance - Manual remediation steps: Log in to AWS console Navigate to the AWS SageMaker dashboard Choose Notebook instances (Left panel) Click on the reported SageMaker notebook instance Note: To update root access for SageMaker notebook instances; Instances need to be stopped. So stop running instance before editing. In the 'Notebook instance settings' section, click on 'Edit' On the Edit notebook instance page, within the 'Permissions and encryption' section, From the 'Root access - optional' options, select 'Disable - Don't give users root access to the notebook' Click on the 'Update notebook instance'
