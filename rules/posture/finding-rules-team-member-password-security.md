# Team member Password Security
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZENDESK_INSTANCE
FID: 160002240
FType: Team member Password Security is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/team-member-password-security

## Description

This setting defines the complexity rules and expiry for team member passwords. Recommended Value: Should be equal to [ Recommended ]

## Remediation

Remediation Instructions: Log in to your Zendesk instance as an admin. Open the Admin Center from the top-right product tray. Navigate to Account → Security → Team member authentication. Under Password Policy, set the minimum length to 12 characters. Enable requirements for uppercase, lowercase, digits, and symbols. Enable breached password detection checkbox. Click Save to apply changes.
