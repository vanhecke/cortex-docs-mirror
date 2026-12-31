# Guest User with Config Access to Sensitive Data
Sev: Medium
Type: Detection
Cat: DATA
Module: DSPM
Assets: AZURE_ACTIVE_DIRECTORY_USER
Clouds: AZURE
GenFinding: no
Tactic: TA0001 (TA0001)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/guest-user-with-config-access-to-sensitive-data

## Description

Identifies Azure guest users that have configuration permissions on one or more assets containing sensitive data. External B2B identities are not governed by the organization's full identity lifecycle and may increase the risk of security control or access policy changes if compromised. Configuration access should be limited to the minimum actions and destination assets required.

## Remediation

Manual steps: Azure Active Directory User - Review and restrict the identity's access across sensitive data assets: Sign in to the Azure portal and locate the source identity {entity}. Review its role assignments across sensitive data assets. Revoke assignments that are not required, and replace remaining access with least-privilege roles scoped to necessary actions and destinations. Validate that {entity} can access only the required sensitive data assets.
