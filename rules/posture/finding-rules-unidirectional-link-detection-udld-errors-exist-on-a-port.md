# Unidirectional link detection (UDLD) errors exist on a port
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_MERAKI_ORGANIZATION
FID: 160000792
FType: Unidirectional link detection (UDLD) errors exist on a port is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/unidirectional-link-detection-udld-errors-exist-on-a-port

## Description

This alert will be triggered if UDLD errors are seen on a switch port. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the Meraki Dashboard. In the left-hand menu, click Network-wide. Under Network-wide, click Configure, Then select Alerts. Select a specific site on which the value need to be edited. Select suggested value for 'Unidirectional link detection (UDLD) errors exist on a port' checkbox. Click on 'Save' button.
