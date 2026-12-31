# Idle Timeouts for In network
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WEBEX_ORGANIZATION
FID: 160002131
FType: Idle Timeouts for In network is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/idle-timeouts-for-in-network

## Description

This setting allows to specify how long a Webex App for web user's session can stay idle before they're signed out. This applies to in network and off network Webex App for web users. Recommended Value: Should be equal to [ 30 Minutes ]

## Remediation

Remediation Instructions: Log into the application. Navigate to the 'Management' section from the left panel. Click on the 'Organization Settings'. Navigate to the 'Idle Timeouts' section. Enable the toggle button of 'Webex Web client idle Timeout'. Select the suggested value for the 'In network' drop-down.
