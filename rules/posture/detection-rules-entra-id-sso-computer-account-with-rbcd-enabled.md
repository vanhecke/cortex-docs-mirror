# Entra ID SSO computer account with RBCD enabled
Sev: High
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_MACHINE_ACCOUNT
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006); TA0004 (TA0004)
Tech: T1558 (T1558)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/entra-id-sso-computer-account-with-rbcd-enabled

## Description

Identifies the AZUREADSSOACC computer account configured for Resource-Based Constrained Delegation (RBCD). An account with RBCD on the AZUREADSSOACC account could generate a Ticket Granting Service (TGS) request to the Azure tenant on behalf of the AZUREADSSOACC account as any user and impersonate that user.

## Remediation

Remove the RBCD configuration from the AZUREADSSOACC computer account immediately. Clear the msDS-AllowedToActOnBehalfOfOtherIdentity attribute on the AZUREADSSOACC account. Investigate how this configuration was set, as it may indicate a compromise. RBCD on the Entra ID SSO account allows an attacker to impersonate any user to the Azure tenant.
