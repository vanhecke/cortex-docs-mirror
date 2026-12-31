# GCP IAM Users have overly permissive service account privileges
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_IAM_MEMBER
Clouds: GCP
FID: 60000149
FType: GCP IAM Users have overly permissive service account privileges
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-iam-users-have-overly-permissive-service-account-privileges

## Description

Overly permissive service account privileges assigned to GCP IAM users present a significant security risk. A single user possessing both 'Service Account Admin' and 'Service Account User' roles enables them to create, delete, manage, and utilize service accounts, facilitating unauthorized access and actions. The 'Service Account Admin' role grants extensive control over service accounts, allowing for their creation and modification. The 'Service Account User' role permits assigning these accounts to applications and compute instances. Combining these roles allows a malicious actor to create a service account with excessive privileges, then utilize it for lateral movement or data exfiltration. This circumvents typical access controls and increases the attack surface. Compromise of a user with these combined roles could result in complete control over GCP resources, leading to data breaches, unauthorized resource usage, and significant financial losses. Separating these duties limits the potential damage from any single compromised account, improving the overall security posture. To mitigate this risk, ensure no single user possesses both 'Service Account Admin' and 'Service Account User' roles. Implement least privilege access, assigning only the necessary permissions to each user. Regularly review and audit IAM roles, promptly removing any unnecessary or overly permissive assignments. Employ multi-factor authentication (MFA) for all IAM users to enhance security.

## Remediation

Login to GCP Portal Go to IAM & Admin (Left Panel) Select IAM From the list of users, choose the reported IAM user Click on Edit permissions pencil icon For member having 'Service Account admin' and 'Service Account User' roles granted/assigned, Click on the Delete Bin icon to remove the role from a member
