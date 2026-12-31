# Single Sign-On / SAML
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SUMOLOGIC_INSTANCE
FID: 160003061
FType: SSO is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/single-sign-on-saml

## Description

SAML 2.0 - based single sign-on gives your team members access to Sumo Logic by integrating with Bitium, Google Apps, Okta, OneLogin, AWS SSO, Azure AD and permission with ADFS. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Administration' option from the left panel. Click on 'Security' under the 'Administration' section. Navigate to the 'SAML' tab. Click the plus (+) icon to create a new configuration. 'Add Configuration' page appears. Configure all the details required to set up SAML.
