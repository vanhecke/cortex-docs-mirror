# AWS SageMaker notebook instance is not placed in VPC
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_SAGEMAKER_NOTEBOOK_INSTANCE
Clouds: AWS
FID: 60000445
FType: AWS SageMaker notebook instance is not placed in VPC
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-sagemaker-notebook-instance-is-not-placed-in-vpc

## Description

AWS SageMaker notebook instances accessible from the public internet represent a significant security risk. These instances should reside within a Virtual Private Cloud (VPC) to restrict access and enhance security. SageMaker notebook instances, by default, can be accessed publicly if not configured within a VPC. This misconfiguration exposes sensitive data and computational resources to unauthorized access and potential attacks. Attackers could exploit this to gain access to sensitive data, conduct reconnaissance, or launch further attacks against your infrastructure. The impact of this misconfiguration is the potential for data breaches, unauthorized access to sensitive information, and compromise of your AWS environment. Restricting access through a VPC is crucial for maintaining data confidentiality, integrity, and availability. A VPC provides a logically isolated section of the AWS cloud, enhancing security posture and minimizing the attack surface. To mitigate this risk, ensure all SageMaker notebook instances are created and run within a VPC. Implement appropriate security groups and network access control lists (ACLs) to further restrict inbound and outbound network traffic to only necessary sources. Regularly review and update your network configurations to maintain a strong security posture. For more details: https://docs.aws.amazon.com/sagemaker/latest/dg/process-vpc.html

## Remediation

Manual steps: AWS SageMaker Notebook Instance - Manual remediation steps: AWS SageMaker notebook instance can be not placed in VPC once it is created. You need to create a new notebook instance placing it in VPC; migrate all required data from the reported notebook instance to the newly created notebook instance before you delete the reported notebook instance. To create a New AWS SageMaker notebook instance, Log in to AWS console Navigate to the AWS SageMaker dashboard Choose Notebook instances and then choose 'Create notebook instance' On the Create notebook instance page, within the 'Network' section, From the 'VPC - optional' dropdown list, select the VPC where you want to deploy a new SageMaker notebook instance. Choose other parameters as per your requirement and click on the 'Create notebook instance' button To delete reported notebook instance, Log in to AWS console Navigate to the AWS SageMaker dashboard Choose Notebook instances and Choose the reported notebook instance Click on the 'Actions' dropdown menu, select the 'Stop' option, and when instance stops, select the 'Delete' option. Within Delete dialog box, click the Delete button to confirm the action.
