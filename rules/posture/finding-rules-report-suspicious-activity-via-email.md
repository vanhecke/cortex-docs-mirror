# Report suspicious activity via email
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000041
FType: Report suspicious activity via email is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/report-suspicious-activity-via-email

## Description

Enabling email notifications in addition to other identifiers such as a new IP address or new location provides improved accuracy when identifying suspicious activity on an end user's account. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the Admin Console, click Security > General. Go to 'Security notification emails' section and Click 'Edit'. Select the recommended value from the 'Report suspicious activity via email' dropdown. Click 'Save'.
