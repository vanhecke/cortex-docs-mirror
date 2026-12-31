# Microsoft Entra ID SSO computer account with old password
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_MACHINE_ACCOUNT
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/microsoft-entra-id-sso-computer-account-with-old-password

## Description

Checks the Microsoft Entra ID SSO computer account (AZUREADSSOACC) to determine if the password has been rotated in the last 90 days. The password for this account is not automatically changed every 30 days. If the password for this account is compromised, an attacker could generate a Ticket Granting Service (TGS) request to the AZUREADSSOACC account as any user, which has the effect of generating a ticket to Entra ID and impersonating that user.

## Remediation

Rotate the Kerberos decryption key of the AZUREADSSOACC computer account. Use the Azure AD Connect wizard or follow Microsoft's documentation to update the Seamless SSO Kerberos decryption key. This should be done at least every 90 days to maintain security.
