# Restore Distributions overview

Path: Cortex XSIAM APIs > Restore Distributions > Restore Distributions overview
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/restore-distributions/restore-distributions-overview
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/restore-distributions/restore-distributions-overview
Applies to: Cortex XSIAM, Cortex XDR
Products: cortex-xsiam

The Restore Distributions API lets you restore a previously deleted agent installation package (distribution) in Cortex XSIAM.

When a distribution is deleted — either via the Delete agent installation packages API or from the **Agent Installations** screen in Cortex XSIAM — agents that reference that package can no longer register. Restoring the distribution re-enables agent registration.

If the distribution is already in an active state, the API returns a message indicating it is already restored rather than returning an error.

Using this API, you can:

* Restore a deleted agent installation package by its distribution ID.

**Required license:** Cortex XSIAM.
