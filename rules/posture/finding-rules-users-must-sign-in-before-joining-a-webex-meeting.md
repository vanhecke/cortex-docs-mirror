# Users must sign in before joining a webex meeting
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WEBEX_ORGANIZATION
FID: 160002133
FType: Users must sign in before joining a webex meeting is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/users-must-sign-in-before-joining-a-webex-meeting

## Description

This setting enforces enhanced authentication, like users must sign in before joining a Webex meeting. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Navigate to the 'Management' section from the left panel. Click on the 'Organization Settings'. Navigate to the 'Authenticated sign in' section. Toggle the 'Users must sign in before joining a webex meeting' to the suggested value.
