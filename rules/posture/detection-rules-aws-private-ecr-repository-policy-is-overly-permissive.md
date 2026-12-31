# AWS Private ECR repository policy is overly permissive
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CONTAINER_IMAGE_REPOSITORY
Clouds: AWS
FID: 60000321
FType: AWS Private ECR repository policy is overly permissive
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-private-ecr-repository-policy-is-overly-permissive

## Description

Overly permissive AWS Private ECR repository policies allow unauthorized access to sensitive Docker images, potentially leading to data breaches or unauthorized deployments. ECR repositories store container images, often containing application code and credentials. A misconfigured policy grants excessive access, exposing these assets to attackers. The ECR registry policy controls access to container images. A permissive policy, such as allowing access from any IP address or granting 'pull' and 'push' permissions broadly, significantly increases the attack surface. Attackers can exploit this to download sensitive images or inject malicious code into the repository, compromising applications and data. The impact of this misconfiguration ranges from data breaches and intellectual property theft to unauthorized deployments of malicious applications, potentially disrupting services or causing financial loss. Restricting access to only authorized users and services is crucial to maintaining the integrity and confidentiality of container images. Implement least privilege access control. Explicitly define allowed principals (e.g., IAM users, roles, or specific IP addresses) and grant only necessary permissions ('pull' for consumers, 'push' for maintainers). Regularly review and audit ECR repository policies to identify and address overly permissive configurations. Employ strong authentication mechanisms and monitor access logs for suspicious activity.

## Remediation

Log in to the AWS Console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated. Navigate to 'ECR' dashboard from 'Services' dropdown Go to 'Repository', from the left panel Select the repository for which alert is being generated Select the 'Permissions' option from left menu below 'repositores' Click on 'Edit policy JSON' to modify the JSON so that Principal is restrictive After modifications, click on 'Save'.
