# GCP Google Workspace User not enrolled with 2-step verification
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_DOMAIN_USERS
Clouds: GCP
FID: 60000955
FType: GCP Google Workspace User not enrolled with 2-step verification
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1556.006 (T1556.006)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-google-workspace-user-not-enrolled-with-2-step-verification

## Description

Google Workspace users lacking 2-step verification are vulnerable to unauthorized account access. The Google Workspace service allows users to enable 2-step verification (2SV) as an added security measure for their accounts. Disabling 2SV weakens account security, making it easier for attackers to gain unauthorized access using stolen or guessed passwords. Successful compromise could lead to data breaches, account takeover, and lateral movement within the organization. Failure to enforce 2SV leaves accounts susceptible to credential stuffing and phishing attacks. Compromised accounts can be used to access sensitive data, deploy malware, or disrupt operations. Mandating 2SV significantly reduces this risk by requiring a second factor of authentication, thus enhancing account protection. To mitigate this misconfiguration, enforce 2-step verification for all Google Workspace users. Regularly review user accounts to ensure 2SV remains enabled. Educate users on the importance of 2SV and the potential consequences of disabling it.

## Remediation

Manual steps: Google Domain Users - Manual remediation steps: Workspace users should be allowed to turn on 2-Step verification (2SV) before enabling 2SV. Follow the steps mentioned below to allow users to turn on 2SV. Sign in to Workspace Admin Console with an administrator account. Go to Menu then 'Security' > 'Authentication' > '2-step verification'. Check the 'Allow users to turn on 2-Step Verification' box. Select 'Enforcement' as per need. Click Save. For more details, please refer to below URL: https://support.google.com/a/answer/9176657 To enable 2-Step Verification for GCP Workspace User accounts, follow the steps below. Open your Google Account. In the navigation panel, select 'Security'. Under 'How you sign in to Google', select '2-Step Verification' > 'Get started'. Follow the on-screen steps. For more details, please refer to below URL: https://support.google.com/accounts/answer/185839
