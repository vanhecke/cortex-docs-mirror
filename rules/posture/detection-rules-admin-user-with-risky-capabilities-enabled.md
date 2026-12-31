# Admin User With Risky Capabilities Enabled
Sev: Low
Type: Detection
Cat: IDENTITY
Module: CIEM
Assets: OCI_IAM_USER
Clouds: OCI
FID: 40005539, 40000001, 40005524
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/admin-user-with-risky-capabilities-enabled

## Description

Identifies OCI IAM users that have administrative permissions and risky user capabilities enabled. Risky capabilities include API signing keys, auth tokens, customer secret keys, database credentials, OAuth2 client credentials, and SMTP credentials. These secondary credential types increase the account's overall exposure. If any of these credentials are leaked or compromised, an attacker can use them to bypass standard console authentication, gain administrative access, or establish long-term persistence. Following the principle of least privilege, unused capabilities should be disabled to minimize the attack surface.

## Remediation

Manual steps: OCI IAM User - Disable unnecessary capabilities for the OCI IAM user: Sign in to the OCI Console, navigate to Identity & Security, then select Domains. Select the identity domain that contains the affected user. In the left navigation pane, click Users and select the affected user. Scroll down to the User capabilities section and click Edit user capabilities. Disable any capabilities that are not required for the user's role by unchecking the corresponding checkboxes (e.g., API keys, Auth tokens, SMTP credentials, Customer secret keys, DB credentials, OAuth 2.0 client credentials). Click Save changes to apply the updated capabilities.
