# Member space limit exceptions list
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DROPBOX_TEAM
FID: 160000916
FType: Password for new links shared outside your team is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/member-space-limit-exceptions-list

## Description

These members won’t be included in space limits and will have unlimited space. To set custom limits, do so on the individual’s member page. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the dropbox application. Click on 'Admin console' menu from left menu bar. Click on 'Settings' menu from left menu bar. Click on 'Member space limit' option under 'Content' section. Select suggested value for 'Exceptions list' dropdown. Click on 'Save' button.
