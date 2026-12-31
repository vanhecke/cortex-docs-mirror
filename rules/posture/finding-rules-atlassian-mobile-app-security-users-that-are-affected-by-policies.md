# Atlassian mobile app security - Users that are affected by policies
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000348
FType: Atlassian mobile app security - Users that are affected by policies is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/atlassian-mobile-app-security-users-that-are-affected-by-policies

## Description

Identify and manage users who are subject to Atlassian mobile app security policies. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To set this policy: Go to Security and Mobile app policy in the Atlassian admin dashboard. Click on "Create mobile app policy" or "edit" (in case a policy already exists). Set the policy to apply to "All users with access to your organization's products
