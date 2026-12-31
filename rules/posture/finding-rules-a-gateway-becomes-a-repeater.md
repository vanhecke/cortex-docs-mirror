# A gateway becomes a repeater
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_MERAKI_ORGANIZATION
FID: 160000768
FType: A gateway becomes a repeater is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/a-gateway-becomes-a-repeater

## Description

Sends an alert if a gateway Access point loses its link to the network and comes online as a repeaterFor more information on this behavior, please refer to our documentation regarding Gateway AP Switches to Repeater. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the Meraki Dashboard. In the left-hand menu, click Network-wide. Under Network-wide, click Configure, Then select Alerts. Select a specific site on which the value need to be edited. Select suggested value for 'A gateway becomes a repeater' checkbox. Click on 'Save' button.
