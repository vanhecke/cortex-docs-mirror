# Hot Desk Session Timeout
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: RINGCENTRAL_ACCOUNT
FID: 160002789
FType: Hot Desk Session Timeout is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/hot-desk-session-timeout

## Description

Administrators can configure the Hot Desk Session Timeout which automatically logs Users out of the Common Phone after the set duration. Recommended Value: Should be equal to [ 1 Hour ]

## Remediation

Remediation Instructions: Log into the application. Click on 'More' in the menu bar. Click on 'Security and Compliance'. Click on 'Hot Desk Session Timeout' under 'Security and Compliance'. Click on the dropdown list, then select the suggested value. Click on 'Save'.
