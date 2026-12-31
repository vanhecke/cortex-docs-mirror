# Legacy Query Builder
> Use Legacy Query Builder to query security data entities in Cortex.
Applies to: XSIAM AGENTIX
Other versions: XSIAM `../../../detect-investigate-and-respond-to-threats/investigation-and-response/build-xql-queries/legacy-query-builder.md`
src: cortex-xsiam/reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/legacy-query-builder, cortex-agentix/reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/legacy-query-builder

**Note:**
The Legacy Query Builder searches predefined datasets only. To use the Query Builder templates and search the full Cortex Data Model (XDM), switch to **Default mode** in XQL Search.

### Switch to Legacy mode

XQL Search opens in **Default mode**. To use the Legacy Query Builder:

1. Select **Investigation & Response** → **Search** → **Query Templates**.
2. On the **Query Templates** page, click the vertical ellipsis (⋮) and select **Switch to Legacy mode**.

Cortex remembers the mode you selected in this browser. To return to Default mode, click the vertical ellipsis (⋮) and select **Switch to Default mode**.

[only XSIAM]

**Note:**
When you create or edit a BIOC rule, the Query Builder always opens in Legacy mode.

[/only]

### Legacy Query Builder entities

The **Legacy Query Builder** provides queries for the following types of entities:

[only XSIAM]

* **Process**: Search on process execution and injection by process name, hash, path, command line arguments, and more. See [Create process query](legacy-query-builder/create-process-query.md).
* **File**: Search on file creation and modification activity by file name and path. See [Create file query](legacy-query-builder/create-file-query.md).
* **Network**: Search network activity by IP address, port, host name, protocol, and more. See [Create network query](legacy-query-builder/create-network-query.md).
* **Image Load**: Search on module load into process events by module IDs and more. See [Create image load query](legacy-query-builder/create-image-load-query.md).
* **Registry**: Search on registry creation and modification activity by key, key value, path, and data. See [Create registry query](legacy-query-builder/create-registry-query~xsiam.md).
* **Event Log**: Search Windows event logs and Linux system authentication logs by username, log event ID (Windows only), log level, and message. See [Create event log query](legacy-query-builder/create-event-log-query.md).
* **Network Connections**: Search security event logs by firewall logs, endpoint raw data over your network. See [Create network connections query](legacy-query-builder/create-network-connections-query.md).
* **Authentications**: Search on authentication events by identity, target outcome, and more. See [Create authentication query](legacy-query-builder/create-authentication-query.md).
* **All Actions**: Search across all network, registry, file, and process activity by endpoint or process. See [Query across all entities](legacy-query-builder/query-across-all-entities~xsiam.md).

[/only]

[only AGENTIX]

* **Process**: Search on process execution and injection by process name, hash, path, command line arguments, and more. See [Create process query](legacy-query-builder/create-process-query.md).
* **File**: Search on file creation and modification activity by file name and path. See [Create file query](legacy-query-builder/create-file-query.md).
* **Network**: Search network activity by IP address, port, host name, protocol, and more. See [Create network query](legacy-query-builder/create-network-query.md).
* **Image Load**: Search on module load into process events by module IDs and more. See [Create image load query](legacy-query-builder/create-image-load-query.md).
* **Registry**: Search on registry creation and modification activity by key, key value, path, and data. See [Create registry query](legacy-query-builder/create-registry-query.md).
* **Event Log**: Search Windows event logs and Linux system authentication logs by username, log event ID (Windows only), log level, and message. See [Create event log query](legacy-query-builder/create-event-log-query.md).
* **Network Connections**: Search security event logs by firewall logs and raw data over your network. See [Create network connections query](legacy-query-builder/create-network-connections-query.md).
* **Authentications**: Search on authentication events by identity, target outcome, and more. See [Create authentication query](legacy-query-builder/create-authentication-query.md).
* **All Actions**: Search across all network, registry, file, and process activity by host or process. See [Query across all entities](legacy-query-builder/query-across-all-entities.md).

[/only]

**XQL Search** also provides flexibility for both on-demand query generation and scheduled queries.
