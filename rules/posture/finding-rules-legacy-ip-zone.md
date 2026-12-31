# Legacy IP Zone
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000050
FType: Legacy IP Zone is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/legacy-ip-zone

## Description

In Okta, the Legacy IP Zone is a system default network zone that's primarily used for authentication with Integrated Windows Authentication (IWA) agents. You can use the LegacyIpZone in routing rules to control which IP addresses a rule applies to. For example, you can route sign-in requests from IP addresses in the LegacyIpZone to the Okta Identity Provider. Recommended Value: Should be equal to [ ACTIVE ]

## Remediation

Remediation Instructions: In the Admin Console, go to "Security Networks". Click "Add Zone" and then select "Add IP Zone". Enter the name for the routing rule that you created in the "Configure a Legacy IP Zone" routing rule procedure. Enter the Gateway IP addresses and Proxy IP addresses. Separate IPs and IP ranges with a newline or comma; you can add single IPs, IP ranges, or use CIDR notation. Click save.
