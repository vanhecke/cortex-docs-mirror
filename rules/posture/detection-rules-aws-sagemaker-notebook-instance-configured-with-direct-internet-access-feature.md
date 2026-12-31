# AWS SageMaker notebook instance configured with direct internet access feature
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_SAGEMAKER_NOTEBOOK_INSTANCE
Clouds: AWS
FID: 60000437
FType: AWS SageMaker notebook instance configured with direct internet access feature
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-sagemaker-notebook-instance-configured-with-direct-internet-access-feature

## Description

SageMaker notebook instances with direct internet access are vulnerable to unauthorized connections from untrusted IPs, increasing the risk of data breaches and malicious activities. The SageMaker notebook instance's direct internet access setting allows inbound connections from any IP address, bypassing VPC security controls. This misconfiguration exposes the instance to attacks from malicious actors, potentially leading to data exfiltration, unauthorized code execution, and complete system compromise. The impact of this misconfiguration includes sensitive data exposure, unauthorized access to resources within the VPC, and potential financial losses. Restricting internet access to only trusted IPs or using a bastion host significantly reduces the attack surface and enhances the security posture. To mitigate this risk, disable direct internet access for SageMaker notebook instances and enforce access via a VPC. Alternatively, utilize a bastion host or other secure access methods to control and monitor inbound connections. Regularly review and update network security group rules to maintain a strong security posture. For more details: https://docs.aws.amazon.com/sagemaker/latest/dg/appendix-notebook-and-internet-access.html

## Remediation

Manual steps: AWS SageMaker Notebook Instance - Manual remediation steps: AWS SageMaker notebook instance direct internet access feature cannot be disabled once it is created. You need to create a new notebook instance with disabled direct internet access feature; and migrate all required data from the reported notebook instance to the newly created notebook instance before you delete the reported notebook instance. To create a New AWS SageMaker notebook instance, Log in to AWS console Navigate to the AWS SageMaker dashboard Choose Notebook instances and then choose 'Create notebook instance' On the Create notebook instance page, within the 'Network' section, From 'VPC - optional' dropdown list, select the VPC where you want to deploy a new SageMaker notebook instance. Select the 'Disable - Access the internet through a VPC' button under the 'Direct internet access' to disable direct internet access for the new notebook instance. Choose other parameters as per your requirement and Click on the 'Create notebook instance' button To delete reported notebook instance, Log in to AWS console Navigate to the AWS SageMaker dashboard Choose Notebook instances and Choose the reported notebook instance Click on the 'Actions' dropdown menu, select the 'Stop' option, and when instance stops, select the 'Delete' option. Within Delete dialog box, click the Delete button to confirm the action.
