# Restore Distributions overview

Path: Cortex Cloud APIs > Restore Distributions > Restore Distributions overview
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/restore-distributions/restore-distributions-overview
Products: cortex-cloud
The Restore Distributions API lets you restore a previously deleted agent installation package (distribution) in Cortex Cloud.

When a distribution is deleted — either via the Delete agent installation packages API or from the **Agent Installations** screen in Cortex Cloud — agents that reference that package can no longer register. Restoring the distribution re-enables agent registration.

If the distribution is already in an active state, the API returns a message indicating it is already restored rather than returning an error.

Using this API, you can:

* Restore a deleted agent installation package by its distribution ID.

**Required license:** Cortex Cloud Runtime Security. In Cortex Cloud Posture Security, you need the Cortex Cloud Runtime Security add-on.
