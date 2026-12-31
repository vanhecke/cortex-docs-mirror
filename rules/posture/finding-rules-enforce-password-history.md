# Enforce password history
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000115
FType: Password history is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enforce-password-history

## Description

Save users' previous passwords so that they must use a new, unique password when changing passwords. Password history is not saved until you set this value. The default is 3 passwords remembered. You cannot select No passwords remembered unless you select Never expires for the User passwords expire in field. This setting isn't available for Self-Service portals. Recommended Value: At least [ 3 ]

## Remediation

Remediation Instructions: From the Setup page search 'Password Policies' in the quick find box and go to it. Select the suggested value from the 'Enforce password history' drop down. Click 'save' at the bottom of the table.
