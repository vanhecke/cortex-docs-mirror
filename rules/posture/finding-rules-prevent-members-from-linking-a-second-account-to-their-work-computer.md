# Prevent members from linking a second account to their work computer
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DROPBOX_TEAM
FID: 160000912
FType: Sharing Externally is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/prevent-members-from-linking-a-second-account-to-their-work-computer

## Description

Members are allowed by default to link personal and work Dropbox accounts and use both on the same computer. If you turn this setting off, members can still link their accounts but can only use one account on their computer. Recommended Value: Should be equal to [ Off ]

## Remediation

Remediation Instructions: Log into the dropbox application. Click on 'Admin console' menu from left menu bar. Click on 'Settings' menu from left menu bar. Click on 'Multiple accounts' option under 'Devices' section. Select suggested value for 'Multiple accounts' switch button. Click on 'Save' button.
