# Notify owners or specific users when another user is invited as or promoted to an owner
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BUSINESSMAP_INSTANCE
FID: 160002564
FType: Notify owners or specific users when another user is invited as or promoted to an owner notification is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/notify-owners-or-specific-users-when-another-user-is-invited-as-or-promoted-to-an-owner

## Description

If enabled, Account Owners and selected users will receive an email notification when a user has been invited as or promoted to an Account Owner. Recommended Value: Should be equal to [ Owners ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Gear icon' on top right corner. Navigate and click on 'Security & Audit' section. Navigate to the 'Notify owners or specific users when another user is invited as or promoted to an owner' section. Toggle the 'Notify owners or specific users when another user is invited as or promoted to an owner' to the suggested value.
