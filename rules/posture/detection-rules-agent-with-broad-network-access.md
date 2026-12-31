# Agent with Broad Network Access
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: ANTHROPIC_AGENT
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/agent-with-broad-network-access

## Description

We've identified an agent that is operating with broad outbound network access. Its execution environment applies no network restriction or allows top-level-domain wildcard hosts; without scoped hosts, a compromised or prompt-injected agent may reach arbitrary external endpoints and exfiltrate data.

## Remediation

Remediation Instructions: Navigate to the Anthropic Console environments page. Select the environment that the agent is deployed to. Open the environment's Network settings and set the networking type to Limited. Review the Allowed hosts list and remove broad wildcard entries such as * or *.com. Add only the specific hosts the agent needs, such as api.github.com. Save the environment configuration, noting that the environment is shared by every agent deployed to it.
