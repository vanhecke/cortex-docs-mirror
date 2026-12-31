# Allow Network State Change Triggers
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JAMF_PRO_INSTANCE
FID: 160000026
FType: Allow Network State Change Triggers is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-network-state-change-triggers

## Description

Check for policies with a 'Network State Change' trigger when a network change occurs, such as a network connection change, a computer name change, or an IP address change. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Computer management option and go to "Check in " tab. Choose the recommended value for the setting "Allow Network State Change Triggers". [Enable]
