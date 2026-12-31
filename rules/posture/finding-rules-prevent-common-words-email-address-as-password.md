# Prevent common words/email address as password
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BOX_ORGANIZATION
FID: 160000712
FType: Common words/email address as password is not prevented
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/prevent-common-words-email-address-as-password

## Description

The setting allows preventing common words or email address as user passwords. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Admin Console' at the bottom left corner. Click on 'Enterprise Settings' in the left menu. Click on 'Security' under the navigation tab. Navigate to the 'Password requirements' section. Enable the 'Prevent common words/email address' checkbox. Click on the 'Save' button.
