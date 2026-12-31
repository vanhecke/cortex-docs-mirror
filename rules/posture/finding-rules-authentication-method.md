# Authentication Method
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: FIGMA_ORGANIZATION
FID: 160002645
FType: Authentication Method is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/authentication-method

## Description

Setting allow to change how users log in and authenticate to Figma via google account. Recommended Value: Should be one of these values: [ Members must log in with a Google account ], [ Members must log in with SAML SSO ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Admin' in the left sidebar. Select the 'Settings' tab. Navigate to 'Login and provisioning' Click on 'Authentication'. 'Choose the method members of your organization can use to authenticate' setting as per suggested value. Click on 'Save' button.
