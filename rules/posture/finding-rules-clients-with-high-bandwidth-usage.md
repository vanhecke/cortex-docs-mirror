# Clients with high bandwidth usage
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_MERAKI_ORGANIZATION
FID: 160000769
FType: Clients with high bandwidth usage is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/clients-with-high-bandwidth-usage

## Description

Sends an alert if a client on (x) SSID with 'low/medium/high usage for more than 30 min/2 hour/6 hours/12 hours. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the Meraki Dashboard. In the left-hand menu, click Network-wide. Under Network-wide, click Configure, Then select Alerts. Select a specific site on which the value need to be edited. Select suggested value for 'Clients with high bandwidth usage' checkbox. Click on 'Save' button.
