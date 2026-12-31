# New User policy
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000814
FType: New User policy is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/new-user-policy

## Description

Determines how new, unregistered users are treated during authentication. Admins can choose to allow, deny, or enroll users on first login. Helps manage onboarding securely. Useful for avoiding unauthorized access. Recommended Value: Should be equal to [ Require enrollment ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. (This step applies to both existing and new policies.). Navigate to the New User Policy. Select Require Enrollment to enforce device or user enrollment before granting access.
