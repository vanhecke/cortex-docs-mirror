# AWS ECR private repository with cross-account access
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CONTAINER_IMAGE_REPOSITORY
Clouds: AWS
FID: 60001487
FType: AWS ECR private repository with cross-account access
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-ecr-private-repository-with-cross-account-access

## Description

AWS ECR repositories configured for cross-account access pose a significant security risk, potentially leading to unauthorized image access and data breaches. AWS ECR offers private repositories for storing Docker container images. Enabling cross-account access allows accounts outside the owner's to pull or push images. Untrusted accounts gaining access could download sensitive images, deploy malicious containers, or exfiltrate data. This misconfiguration undermines the intended security of private repositories. Compromised images or data leaks could disrupt services, expose sensitive information, and violate compliance regulations. Restricting access to only trusted accounts is crucial to maintain the integrity and confidentiality of container images and their associated data. Implement strong access controls using IAM roles and policies. Limit cross-account access to specific accounts only when absolutely necessary, regularly reviewing and revoking unnecessary permissions. Employ least privilege, granting only the minimum required 'pull' or 'push' access to each authorized account. Monitor access logs for suspicious activity.

## Remediation

To restrict the access to AWS ECR private repository policy, perform the following actions: Log in to the AWS Console In the console, select the specific region from the region drop-down on the top right corner, for which the alert is generated. Navigate to the 'ECR' dashboard from the 'Services' dropdown In the navigation pane, choose 'Repositories' On the Repositories page, Select the repository for which the alert is being generated From the repository image list view, in the navigation pane, choose 'Permissions' from 'Actions' dropdown, and Edit. On the Edit permissions page, Click on 'Edit policy JSON' to modify the JSON so that Principal is restrictive 7a. Remove the statements that grant access to actions to other AWS accounts or 7b. Remove the permitted actions from the statements After modifications, click on 'Save'.
