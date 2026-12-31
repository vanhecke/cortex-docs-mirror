# Host with legacy protocol enabled
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: SERVER
Clouds: ON_PREM
FID: 90000027
FType: Host with legacy protocol enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/host-with-legacy-protocol-enabled

## Description

Identifies hosts (such as Domain Controllers) that have legacy protocols enabled, such as SMBv1 or TLS 1.1. These outdated protocols are vulnerable to attacks and should be disabled.
