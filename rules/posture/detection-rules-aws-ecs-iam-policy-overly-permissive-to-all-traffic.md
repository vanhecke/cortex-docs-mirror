# AWS ECS IAM policy overly permissive to all traffic
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_POLICY
Clouds: AWS
FID: 60000575
FType: AWS ECS IAM policy overly permissive to all traffic
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-ecs-iam-policy-overly-permissive-to-all-traffic

## Description

Overly permissive IAM policies for Amazon ECS services allow unauthorized access to containerized applications, leading to potential data breaches and service disruptions. These policies grant excessive permissions, enabling attackers to deploy malicious containers or compromise existing ones. Amazon ECS relies on IAM roles to manage access to underlying EC2 instances and other resources. Misconfiguration, such as overly broad policies, allows any entity with access to assume the role to perform unintended actions. Attackers could exploit this to launch unauthorized instances, modify running containers, or exfiltrate sensitive data. The impact of this misconfiguration could range from unauthorized resource consumption and cost overruns to complete service compromise and data theft. Restricting permissions to only those absolutely necessary minimizes the blast radius of a potential compromise, ensuring only authorized users and applications can interact with the ECS environment. Implement the principle of least privilege. Create granular IAM policies granting only the necessary permissions for each ECS task and role. Regularly review and audit existing policies, removing any unnecessary permissions. Use AWS managed policies where appropriate to reduce complexity and maintain compliance.

## Remediation

Login to AWS console Goto IAM Services Click on 'Policies' in left hand panel Search for the Policy for which the Alert is generated and click on it Under Permissions tab, click on Edit policy Under the Visual editor, for each of the 'ECS' Service, click to expand and perform following. 6.a. Click to expand 'Request conditions' 6.b. Under the 'Source IP', remove the row with the entry '0.0.0.0/0' or '::/0'. Add condition with restrictive IP ranges. Click on Review policy and Save changes.
