# Trusted Endpoints
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000817
FType: Trusted Endpoints is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/trusted-endpoints

## Description

Restricts access to devices that are registered and verified (e.g., via Duo certificates). Ensures only managed or known devices can access resources. Often used in BYOD environments. Enhances device-level trust. Recommended Value: Should be equal to [ Block endpoints that are not trusted ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. (This step applies to both existing and new policies.). Navigate to Trusted Endpoints. Require endpoints to be trusted: Only Trusted Endpoints will be permitted to access browser-based applications. Untrusted devices will be blocked. Optionally, specify IP addresses or ranges under Don't require devices to be trusted from these IP addresses to exempt trusted networks from this requirement. Example: 192.0.2.8, 198.51.100.0-198.51.100.20, 203.0.113.0/24. Enable Allow Cisco Secure Endpoint to block compromised endpoints to automatically block devices identified as compromised by Cisco Secure Endpoint.
