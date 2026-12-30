# MongoDB Atlas Organization Without API Key IP Access List Required

ID: posture/finding-rules-mongodb-atlas-organization-without-api-key-ip-access-list-required
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

The MongoDB Atlas organization does not require an IP access list for API keys, so a leaked programmatic API key can be used from any network location to manage the organization's projects and clusters.
