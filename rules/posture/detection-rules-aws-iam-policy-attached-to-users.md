# AWS IAM policy attached to users
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_USER_MANAGED_POLICY
Clouds: AWS
FID: 60000017
FType: AWS IAM policy attached to users
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-iam-policy-attached-to-users

## Description

Unnecessarily permissive IAM policies attached to individual users create a significant security risk. IAM policies granting excessive permissions directly to users increase the blast radius of a compromised account. AWS Identity and Access Management (IAM) allows granular control over access to resources. Attaching policies directly to users, rather than groups, bypasses the organizational structure and control offered by groups. This misconfiguration increases the risk of unauthorized access and data breaches if a user account is compromised, as attackers gain access to all resources specified in the user's policy. The impact of this misconfiguration could be severe, potentially leading to data exfiltration, unauthorized resource modification, or complete account takeover. Following best practices of using groups for policy management ensures a centralized control point, simplifying management and reducing the risk of misconfigurations. Mitigate this risk by removing policies directly attached to users and instead assign those policies to IAM groups. Then, add users to the relevant groups. Regularly review and minimize the permissions assigned to both groups and users. Implement least privilege principles to restrict access to only the resources necessary for each user's role.

## Remediation

Manual steps: AWS IAM User Managed Policy - Manual remediation steps: Sign in to the AWS Console Navigate to the 'IAM' service. In the Navigation Panel, Under the Access management section, select the Users. Select the reported user, go to their Permissions tab, and remove the directly attached policy by selecting the Policy name and click Remove button. If a group with a similar policy already exists, put the user into that group. If such a group does not exist, create a new group with relevant policy and assign the user to the group.
