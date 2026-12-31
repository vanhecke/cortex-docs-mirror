# Authentication with Email/Username and Password
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CROWDIN_ORGANIZATION
FID: 160002611
FType: Authentication with Email/Username and Password is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/authentication-with-email-username-and-password

## Description

This setting allows admin to manage how users can sign in and also verify the identity of users. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on the user icon in the top menu bar and select 'Organization Settings'. Click on 'Authentication' from the left side bar. Navigate to the 'Authentication methods' section. Select the suggested value for 'Email/Username and Password' checkbox. Click on the suggested value from confirmation pop up to configure.
