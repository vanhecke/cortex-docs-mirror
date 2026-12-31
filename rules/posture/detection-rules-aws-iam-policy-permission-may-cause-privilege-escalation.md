# AWS IAM Policy permission may cause privilege escalation
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_POLICY
Clouds: AWS
FID: 60000679
FType: AWS IAM Policy permission may cause privilege escalation
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-iam-policy-permission-may-cause-privilege-escalation

## Description

AWS IAM policies granting excessive permissions may lead to privilege escalation, enabling attackers to compromise accounts and systems. This misconfiguration allows unauthorized access and control over resources. The affected service is AWS Identity and Access Management (IAM). IAM policies define permissions granted to users, roles, and groups. Overly permissive policies, such as those granting 'administrator' or other broad permissions, increase the attack surface. An attacker gaining access to a compromised account with excessive permissions can easily elevate privileges to gain control of the entire AWS environment. The impact of this misconfiguration includes unauthorized access to sensitive data, modification or deletion of resources, and potential disruption of services. Following the principle of least privilege ensures that only necessary permissions are granted, thereby limiting the potential damage from a compromised account. This practice minimizes the impact of successful attacks. Mitigate this risk by regularly reviewing and updating IAM policies. Grant only the minimum necessary permissions for each user, role, and group. Employ strong password policies and multi-factor authentication to further enhance security. Regularly audit access logs to identify and address suspicious activities.

## Remediation

Refer to the following URL to remove below listed weak permissions from reported AWS IAM Policies, https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_manage-attach-detach.html#remove-policies-console Below are the permission which can lead to privilege escalation, iam:CreatePolicyVersion iam:SetDefaultPolicyVersion iam:PassRole iam:CreateAccessKey iam:CreateLoginProfile iam:UpdateLoginProfile iam:AttachUserPolicy iam:AttachGroupPolicy iam:AttachRolePolicy iam:PutUserPolicy iam:PutGroupPolicy iam:PutRolePolicy iam:AddUserToGroup iam:UpdateAssumeRolePolicy iam:*
