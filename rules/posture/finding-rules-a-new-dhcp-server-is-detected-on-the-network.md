# A new DHCP server is detected on the network
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_MERAKI_ORGANIZATION
FID: 160000786
FType: A new DHCP server is detected on the network is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/a-new-dhcp-server-is-detected-on-the-network

## Description

Sends an alert if a DHCP offer, ACK, or NACK message from a new MAC address (not seen in the last month) is observed by the switch. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the Meraki Dashboard. In the left-hand menu, click Network-wide. Under Network-wide, click Configure, Then select Alerts. Select a specific site on which the value need to be edited. Select suggested value for 'A new DHCP server is detected on the network' checkbox. Click on 'Save' button.
