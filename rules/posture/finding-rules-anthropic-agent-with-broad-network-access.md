# Anthropic Agent with Broad Network Access
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ANTHROPIC_AGENT
FID: 180000015
FType: Agent operating with broad-scope network access
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/anthropic-agent-with-broad-network-access

## Description

We've identified an agent that is operating with broad outbound network access. Its execution environment applies no network restriction or allows top-level-domain wildcard hosts; without scoped hosts, a compromised or prompt-injected agent may reach arbitrary external endpoints and exfiltrate data.

## Remediation

NA
