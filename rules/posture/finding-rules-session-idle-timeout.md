# Session Idle Timeout
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: INFORMATICA_ADDRESS_ORGANIZATION
FID: 160002930
FType: Session Timeout is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/session-idle-timeout

## Description

This setting limits the amount of time an account can be idle. After the specified time, users will be forcefully logged out. Recommended Value: At most [ 30 ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Administrator' on the 'My Services' page. Click on 'Organization' in the left side menu. Navigate to the 'Authentication' section. Select the suggested value from the dropdown against 'Session Idle Timeout'. Click on the 'Save' button which is in the right upper corner.
