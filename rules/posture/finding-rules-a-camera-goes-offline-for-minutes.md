# A camera goes offline for minutes
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_MERAKI_ORGANIZATION
FID: 160000794
FType: A camera goes offline for minutes is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/a-camera-goes-offline-for-minutes

## Description

Sends an alert if a camera is unreachable from the dashboard for the configured number of minutes. Please note that the camera may still be functioning, this only indicates that it is unable to contact the dashboard.A "camera online" alert is only sent if the camera comes online within 60 minutes of the "camera offline" alert. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the Meraki Dashboard. In the left-hand menu, click Network-wide. Under Network-wide, click Configure, Then select Alerts. Select a specific site on which the value need to be edited. Select suggested value for '"A camera goes offline for minutes"' checkbox. Click on 'Save' button.
