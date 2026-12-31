# SAML Authentication
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SLACK_ORGANIZATION
FID: 160001954
FType: SAML Authentication is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/saml-authentication-slack-organization-275224ee-227b-4817-a77a-23965bf1a5a5

## Description

SAML-based single sign-on (SSO) gives members access to Slack through an identity provider (IDP) of the organization's choice. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Manage Organization' in the top right corner. Click on 'Security' from the left panel and click on the 'SSO settings' option. Click on 'Add SSO' button at the top right corner. Enter all the mandatory details required for SAML authentication. Click on the 'Test Configuration' button.
