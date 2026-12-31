# GCP IAM Service account has admin privileges
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_IAM_MEMBER
Clouds: GCP
FID: 60000146
FType: GCP IAM Service account has admin privileges
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-iam-service-account-has-admin-privileges

## Description

Unnecessarily granting 'roles/owner' or equivalent broad permissions to Google Cloud Platform (GCP) service accounts presents a significant security risk. Service accounts, while automating tasks, should possess only the minimum necessary privileges. Excessive permissions increase the potential impact of compromise. The GCP IAM service account's elevated privileges ('roles/owner') allow the service account to perform any action within the project. An attacker gaining access to this service account could achieve complete control of the project's resources, including data exfiltration, deployment of malicious code, or modification of infrastructure. This risk is amplified if the service account credentials are not securely managed. Compromised service accounts with 'roles/owner' privileges can lead to data breaches, unauthorized resource modifications, and complete project takeover. Restricting permissions to only those required by the application minimizes the potential damage from a successful attack. This principle of least privilege is crucial for maintaining a secure cloud environment. To mitigate this misconfiguration, implement the principle of least privilege. Grant only the specific permissions required for the service account's designated tasks. Regularly review and audit service account permissions to ensure they remain appropriate and identify any unnecessary privileges. Employ strong access controls and utilize secrets management to safeguard service account credentials.

## Remediation

Manual steps: Google Cloud IAM Member - Manual remediation steps: Login to GCP Portal Goto IAM & admin (Left panel) Choose the reported member and click on the edit icon Delete the Admin role and provide appropriate role according to requirement. Click Save
