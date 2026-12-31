# GCP IAM principals with service account privileges
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_IAM_MEMBER
Clouds: GCP
FID: 60000098
FType: GCP IAM principals with service account privileges
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-iam-principals-with-service-account-privileges

## Description

Improperly configured GCP IAM users granted service account privileges create a significant security risk. Granting a user 'service account user' privileges allows them to assume the identity of a service account, inheriting its potentially extensive permissions. The 'service account user' role within GCP's Identity and Access Management (IAM) allows a user to impersonate a service account. This provides the user with all the permissions assigned to that service account. If a compromised user gains 'service account user' access, attackers can leverage those permissions to access sensitive data, modify configurations, or deploy malware, leading to a full account compromise. Such misconfiguration could result in unauthorized access to sensitive data, modification of cloud resources, and data breaches. Restricting the 'service account user' role to only absolutely necessary users and minimizing the permissions granted to service accounts significantly reduces the impact of a compromised account. Mitigate this risk by implementing the principle of least privilege. Only grant 'service account user' permissions to trusted entities on a need-to-know basis. Regularly review and audit the users with this role, ensuring all assignments are justified and necessary.

## Remediation

Manual steps: Google Cloud IAM Member - Manual remediation steps: This policy identifies GCP IAM Principals with service account privileges. Assigning a principal the Service account role in Google Cloud allows them to impersonate service accounts and use their permissions. This means the principal can perform actions on behalf of the service account, essentially inheriting all permissions granted to that service account. To maintain the security of your information and resources, it is crucial to assign this role only to authorized and trusted IAM Principals.
