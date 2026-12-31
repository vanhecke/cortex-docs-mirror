# XQL query entities
> Learn more about the entities in the Legacy Query Builder.
Applies to: XDR
Other versions: CLOUD-PM CLOUD-RT `../../../cases-and-issues/investigation-and-response/build-xql-queries/legacy-query-builder.md`; XDR `../../../reference-and-developer-docs/cortex-xdr-xql/build-xql-queries/legacy-query-builder.md`
src: cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/build-xql-queries/legacy-query-builder

With the Legacy Query Builder, you can build complex queries for entities and entity attributes so that you can surface and identify connections between them. Cortex XDR provides Cortex Query Language (XQL) queries for different types of entities in XQL Search that search predefined datasets. These queries search the raw data and logs stored in Cortex XDR tenant and for the entities and attributes you specify, it returns up to 1,000,000 results.

### Switch to Legacy mode

XQL Search opens in **Default mode**, where you can use the Query Builder templates and search the full Cortex Data Model (XDM). The entity queries described here are available in **Legacy mode** only, which searches predefined datasets. To switch to Legacy mode:

1. Select **Investigation & Response** → **Search** → **Query Templates**.
2. Click the vertical ellipsis (⋮) and select **Switch to Legacy mode**.

Cortex XDR remembers the mode you selected in this browser. To return to Default mode, click the vertical ellipsis (⋮) and select **Switch to Default mode**.

**Note:**
When you create or edit a BIOC rule, the Query Builder always opens in Legacy mode.

### Legacy Query Builder entities

The **Legacy Query Builder** provides queries for the following types of entities:

* **Process**: Search on process execution and injection by process name, hash, path, command line arguments, and more. See Create process query.
* **File**: Search on file creation and modification activity by file name and path. See Create file query.
* **Network**: Search network activity by IP address, port, host name, protocol, and more. See Create network query.
* **Image Load**: Search on module load into process events by module IDs and more. See Create image load query.
* **Registry**: Search on registry creation and modification activity by key, key value, path, and data. See Create registry query.
* **Event Log**: Search Windows event logs and Linux system authentication logs by username, log event ID (Windows only), log level, and message. See Create event log query.
* **Network Connections**: Search security event logs by firewall logs, endpoint raw data over your network. See Create network connections query.
* **Authentications**: Search on authentication events by identity, target outcome, and more. See Create authentication query.
* **All Actions**: Search across all network, registry, file, and process activity by endpoint or process. See Query across all entities.

**XQL Search** also provides flexibility for both on-demand query generation and scheduled queries.
