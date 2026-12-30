# Anthropic Agent with Broad Network Access

ID: posture/finding-rules-anthropic-agent-with-broad-network-access
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

We've identified an agent that is operating with broad outbound network access. Its execution environment applies no network restriction or allows top-level-domain wildcard hosts; without scoped hosts, a compromised or prompt-injected agent may reach arbitrary external endpoints and exfiltrate data.

## Response

NA
