# Okta ThreatInsight Settings
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000036
FType: Okta ThreatInsight Settings is not properly configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/okta-threatinsight-settings

## Description

Configure Okta ThreatInsight to detect malicious IP addresses that attempt credential-based attacks. Recommended Value: Should be one of these values: [ Log authentication attempts from malicious IPs ], [ Log and enforce security based on threat level ]

## Remediation

Remediation Instructions: In the Admin Console, go to Security > General. In the 'Okta ThreatInsight settings', Click 'Edit'. Select the recommended value from the 'Action' choices. Click 'Save'.
