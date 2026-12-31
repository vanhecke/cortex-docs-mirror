# SecurePort
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_MERAKI_ORGANIZATION
FID: 160000761
FType: SecurePort is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/secureport

## Description

Automate dynamic, secure connections between Meraki access points and meraki switches within the same organization. A SecurePort MS port will detect an MR that is plugged in and will have it securely authenticated and automatically configured. By selecting ‘Enabled’, SecurePort will be enabled for all supported MRs and MSs within this network. , (Please see the documentation for supported MS Models). Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the Meraki Dashboard. In the left-hand menu, click Network-wide. Under Network-wide, click Configure, Then select General. Select a specific site on which the value need to be edited. Select suggested value for 'SecurePort' checkbox. Click on 'Save' button.
