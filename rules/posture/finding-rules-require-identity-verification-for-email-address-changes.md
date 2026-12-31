# Require identity verification for email address changes
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000122
FType: Identity verification for email address changes is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-identity-verification-for-email-address-changes

## Description

Requires users to log in again and confirm their identity before the change to their email address is applied. Salesforce asks the user to verify identity using a registered verification method, such as Salesforce Authenticator, SMS text message, or email. Note, If the user's identity verification method is email, the verification code is sent to the user's previously registered email address rather than the new email address. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the Setup page search 'Session Settings' in the quick find box and go to it. In the 'General' section set the suggested value for the 'Require identity verification for email address changes' check box. Click 'save' at the bottom of the page.
