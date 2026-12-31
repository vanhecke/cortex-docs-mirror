# Install Update Deadline (In Hours)
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: AUTOMOX_ORGANIZATION
FID: 160002997
FType: Install Update Deadline (In Hours) is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/install-update-deadline-in-hours

## Description

Deadline by which the user must install. Deferrals allow end-users to postpone a patch installation for a limited time. If enabled, when the install notification pops up, the user is given options like “Install Now” or “Defer 1 hour/4 hours/etc.”. Recommended Value: At most [ 9 ]

## Remediation

Remediation Instructions: Login to 'Automox' application Click on 'Automate' dropdown on top menu Click on 'Policies' Edit or Add policy Navigate to 'Deferral Settings' Select recommended option for setting for 'Hourly Deferral Options'
