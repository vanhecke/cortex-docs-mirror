# GCP IAM primitive roles are in use
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_IAM_MEMBER
Clouds: GCP
FID: 60000076
FType: GCP IAM primitive roles are in use
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-iam-primitive-roles-are-in-use

## Description

GCP projects using primitive IAM roles ('owner', 'editor') exhibit a significant security misconfiguration. These primitive roles grant overly broad access to resources, unlike predefined roles offering granular control. Using primitive roles increases the attack surface, allowing unauthorized access and privilege escalation if compromised. An attacker gaining access with 'owner' or 'editor' privileges could perform destructive actions across the entire project. The impact of this misconfiguration is extensive, potentially leading to data breaches, unauthorized resource modification, and service disruptions. Employing predefined roles significantly reduces the blast radius of a compromised account, limiting the damage from a potential breach. Using predefined roles adheres to the principle of least privilege, a critical security best practice. Mitigate this risk by replacing primitive roles ('owner', 'editor') with predefined roles granting only necessary permissions. Regularly review and audit IAM assignments, revoking unnecessary access. Leverage IAM's predefined roles to enforce least privilege, enhancing security posture and minimizing potential impact from compromised accounts.

## Remediation

Manual steps: Google Cloud IAM Member - Manual remediation steps: Review the projects / resources that have Primitive roles assigned to them and replace them with equivalent Predefined roles. Note: This policy alerts for Service agents which are Google-managed service accounts. Service Agents are by default assigned with some roles by Google cloud and these roles shouldn't be revoked. Reference: https://cloud.google.com/iam/docs/service-agents Do not revoke the roles that are granted to service agents. If you revoke these roles, some Google Cloud services will no longer work.
