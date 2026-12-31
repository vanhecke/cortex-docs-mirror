# A Redundant Power System is powering a switch
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_MERAKI_ORGANIZATION
FID: 160000791
FType: A Redundant Power System is powering a switch is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/a-redundant-power-system-is-powering-a-switch

## Description

This alert will be triggered if redundant (not modular) power supplies are providing power to a switch. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the Meraki Dashboard. In the left-hand menu, click Network-wide. Under Network-wide, click Configure, Then select Alerts. Select a specific site on which the value need to be edited. Select suggested value for 'A Redundant Power System is powering a switch' checkbox. Click on 'Save' button.
