# Cortex Internals
> Use Cortex Internals data with Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
Topics: data-ingestion
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/palo-alto-networks-integrations/cortex-internals, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/palo-alto-networks-integrations/cortex-internals, cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/palo-alto-networks-integrations/cortex-internals, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/palo-alto-networks-integrations/cortex-internals, cortex-agentix/configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/palo-alto-networks-integrations/cortex-internals

**Warning:**
**Important**

[only XSIAM XDR AGENTIX]

[shared B0041]

[/only]

[only CLOUD-PM CLOUD-RT]

[shared B0042]

[/only]

This sub-capability is available with any active Cortex Posture Security, Cortex, or Cortex license.

The Cortex Internals connector provides native locking integrations (Core Lock and Demisto Lock) that prevent concurrent execution of scripts or commands, using a wait-lock-release flow (mutex). Use the lock name argument to support multiple locks in different flows. These are native integrations that do not require configuration.

[shared B0024]

* [Core Lock](https://xsoar.pan.dev/docs/reference/integrations/core-lock): Locking mechanism that prevents concurrent execution of different tasks.
* [Demisto Lock](https://xsoar.pan.dev/docs/reference/integrations/demisto-lock): Locking mechanism that prevents concurrent execution of different tasks.

[shared B0025]
