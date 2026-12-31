# Require at least one Special symbol (e.g $ % #) in password
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CONVO_ORGANIZATION
FID: 160002598
FType: At least one Special symbol (e.g $ % #) in password is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-at-least-one-special-symbol-e-g-in-password

## Description

The setting enforces user to set at least one special symbol for all members in organization. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Profile' at the top right corner. Click on the 'Settings' option. Click on 'Security' from the left panel. Click on the 'Password Policy' tab. Navigate to the 'SET PASSWORD STRENGTH' section. Select the suggested value for the 'Require at least one Special symbol (e.g $ % #) in password' checkbox. Click on the 'Apply password policy' button.
