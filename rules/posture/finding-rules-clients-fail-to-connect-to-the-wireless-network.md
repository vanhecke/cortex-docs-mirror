# Clients fail to connect to the wireless network
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_MERAKI_ORGANIZATION
FID: 160000770
FType: Clients fail to connect to the wireless network is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/clients-fail-to-connect-to-the-wireless-network

## Description

Sends an alert if a client using (x) SSID with 'low/medium/high' failure of Assoc/Auth/DHCP/DNS for more than 15 min/30 min/1 hour/2hours. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the Meraki Dashboard. In the left-hand menu, click Network-wide. Under Network-wide, click Configure, Then select Alerts. Select a specific site on which the value need to be edited. Select suggested value for 'Clients fail to connect to the wireless network' checkbox. Click on 'Save' button.
