# Webex Control Hub Idle Timeout
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WEBEX_ORGANIZATION
FID: 160002132
FType: Webex Control Hub Idle Timeout is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/webex-control-hub-idle-timeout

## Description

This setting will set the time a Cisco Webex Control Hub user's session will stay idle before automatically signing out. Recommended Value: Should be one of these values: [ 10 Minutes ], [ 20 Minutes ], [ 40 Minutes ]

## Remediation

Remediation Instructions: Log into the application. Navigate to the 'Management' section from the left panel. Click on the 'Organization Settings'. Navigate to the 'Idle Timeouts' section. Enable the toggle button of 'Webex Web client idle Timeout'. Select the suggested value from the 'Webex Control Hub Idle Timeout' drop-down list.
