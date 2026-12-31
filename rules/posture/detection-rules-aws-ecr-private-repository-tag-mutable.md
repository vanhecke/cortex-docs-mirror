# AWS ECR private repository tag mutable
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CONTAINER_IMAGE_REPOSITORY
Clouds: AWS
FID: 60000923
FType: AWS ECR private repository tag mutable
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-ecr-private-repository-tag-mutable

## Description

ECR private repositories without tag immutability enabled are vulnerable to unauthorized image modification. This misconfiguration allows attackers to overwrite existing images with malicious versions, potentially leading to deployment of compromised containers. AWS ECR's tag immutability setting controls whether image tags can be updated after initial push. Disabling this setting removes a critical security control, allowing attackers to replace legitimate images with altered ones. This could lead to data breaches, denial-of-service attacks, or the execution of arbitrary code within containers. Compromised images can result in significant operational disruptions and security incidents. Maintaining image integrity is vital for application security and preventing supply chain attacks. Enabling tag immutability ensures that only authorized personnel can deploy trusted container images. To mitigate this risk, enable tag immutability on all ECR private repositories. Regularly review and update your ECR configuration. Utilize automated security scanning and monitoring tools to identify and address potential misconfigurations promptly.

## Remediation

Manual steps: Container Image Repository - Manual remediation steps: To enable tag immutability for an ECR repository, follow the below steps: Log into the AWS console and navigate to the ECR dashboard. In the navigation pane, choose 'Repositories' under 'Private registry'. Select the repository you want to edit and choose 'Edit' from the 'Actions' dropdown. Make 'Tag immutability' to 'enabled'. Choose 'Save'.
