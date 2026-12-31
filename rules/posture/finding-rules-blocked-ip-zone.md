# Blocked Ip Zone
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000048
FType: Blocked Ip Zone is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/blocked-ip-zone

## Description

Create an IP zone that defines network perimeters around a set of IP addresses; an IP zone is comprised of both gateway and proxy IP addresses. Recommended Value: Should be equal to [ ACTIVE ]

## Remediation

Remediation Instructions: In the Admin Console, go to Security Networks. Select the "IP Zone" option from the Add Zone dialog. In the "Zone Name" field, enter a name for the IP zone. Optional. Select Block access from IPs matching conditions listed in this zone to prevent matching IPs from accessing Okta; this also includes IP addresses found in the zone and IP chains. Enter the Gateway IP addresses and Trusted Proxy IP addresses. Separate IP addresses and ranges with a new line or a comma. You can add single IP addresses, IP ranges, or use CIDR notation. Click, save.
