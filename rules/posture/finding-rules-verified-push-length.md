# Verified Push Length
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000844
FType: Verified Push Length is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/verified-push-length

## Description

Number of digits required for verified push approval (default is 3). Recommended Value: Should be equal to [ 3 ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Navigate to Users > Administrators > Administrator Login Settings. Ensure Verified Duo Push is enabled. Locate the field labeled Verified Push Length. Enter the desired number of digits (e.g., 3 — the default and recommended value). Click Save to apply the setting.
