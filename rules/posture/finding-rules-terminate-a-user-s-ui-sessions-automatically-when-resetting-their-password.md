# Terminate a User’s UI Sessions Automatically When Resetting Their Password
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000171
FType: Terminate a User’s UI Sessions Automatically When Resetting Their Password is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/terminate-a-user-s-ui-sessions-automatically-when-resetting-their-password

## Description

Indicates what happens to a user's UI sessions when an admin resets that user's password. If true, all of the user's UI sessions are terminated. If false, no UI sessions are terminated. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the Setup page search 'Session Settings' in the quick find box and go to it. Set the suggested value for the 'Terminate all of a user’s sessions when an admin resets that user’s password' check box. Click 'save' at the bottom of the page.
