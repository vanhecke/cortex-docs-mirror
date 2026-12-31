# GCP Google Workspace Super Admin not enrolled with 2-step verification
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_DOMAIN_USERS
Clouds: GCP
FID: 60000956
FType: GCP Google Workspace Super Admin not enrolled with 2-step verification
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-google-workspace-super-admin-not-enrolled-with-2-step-verification

## Description

Super Admin accounts in Google Workspace lacking 2-step verification (2SV) pose a significant security risk. These accounts possess extensive privileges, allowing unauthorized access to critical data and settings if compromised. The Google Workspace Super Admin role grants complete control over the Admin console and API. Without 2SV, a stolen password grants immediate and total access to the organization's data, potentially leading to data breaches, account hijacking, and service disruptions. Compromise of these accounts enables attackers to modify configurations, delete data, and deploy malware. A successful attack on an unprotected Super Admin account could result in catastrophic data loss, financial damage, and reputational harm. Enforcing 2SV for Super Admins is crucial to mitigate this risk; it adds an extra layer of authentication, limiting unauthorized access even if credentials are compromised. Implement mandatory 2SV for all Google Workspace Super Admin accounts. Regularly audit account security settings to ensure compliance. Consider using strong password policies and other multi-factor authentication (MFA) methods alongside 2SV for enhanced protection.

## Remediation

Workspace users should be allowed to turn on 2-Step verification (2SV) before enabling 2SV. Follow the steps mentioned below to allow users to turn on 2SV. Sign in to Workspace Admin Console with an administrator account. Go to Menu then 'Security' > 'Authentication' > '2-step verification'. Check the 'Allow users to turn on 2-Step Verification' box. Select 'Enforcement' as per need. Click Save. For more details, please refer to below URL: https://support.google.com/a/answer/9176657 To enable 2-Step Verification for GCP Workspace User accounts, follow the steps below. Open your Google Account. In the navigation panel, select 'Security'. Under 'How you sign in to Google', select '2-Step Verification' > 'Get started'. Follow the on-screen steps. For more details, please refer to below URL: https://support.google.com/accounts/answer/185839
