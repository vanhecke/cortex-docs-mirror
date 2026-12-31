# Risk-based factor selection
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000834
FType: Risk-based factor selection is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/risk-based-factor-selection

## Description

Automatically selects more secure or multiple factors based on real-time risk evaluation (e.g., location, device health). Improves user experience without compromising security. Recommended Value: Should be equal to [ Limit authentication methods based on risk ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. Navigate to the Risk-Based Factor Selection section. Enable the option to Limit available authentication methods based on risk.
