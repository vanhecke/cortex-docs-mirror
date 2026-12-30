# XQL query entities

Path: Cortex Cloud Runtime Security > Cases and issues > Investigation and response > Build XQL queries > XQL query entities
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/build-xql-queries/legacy-query-builder
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/build-xql-queries/legacy-query-builder
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/reference-and-developer-docs/cortex-xdr-xql/build-xql-queries/legacy-query-builder
Applies to: Cortex Cloud, Cortex XDR
Products: cortex-cloud, cortex-cloud-runtime
Summary: Learn more about the entities in the Legacy Query Builder.

With the Legacy Query Builder, you can build complex queries for entities and entity attributes so that you can surface and identify connections between them. Cortex Cloud provides Cortex Query Language (XQL) queries for different types of entities in XQL Search that search predefined datasets. These queries search the raw data and logs stored in Cortex Cloud tenant and for the entities and attributes you specify, it returns up to 1,000,000 results.

### Switch to Legacy mode

XQL Search opens in **Default mode**, where you can use the Query Builder templates and search the full Cortex Data Model (XDM). The entity queries described here are available in **Legacy mode** only, which searches predefined datasets. To switch to Legacy mode:

1. Select **Investigation & Response** → **Search** → **Query Templates**.
2. Click the vertical ellipsis (⋮) and select **Switch to Legacy mode**.

Cortex Cloud remembers the mode you selected in this browser. To return to Default mode, click the vertical ellipsis (⋮) and select **Switch to Default mode**.

> **Note:** When you create or edit a BIOC rule, the Query Builder always opens in Legacy mode.

### Legacy Query Builder entities

The **Legacy Query Builder** provides queries for the following types of entities:

* **Process**: Search on process execution and injection by process name, hash, path, command line arguments, and more. See [Create process query](#UUID-d4b20590-de41-217a-7e53-017b59b9a8f5).
* **File**: Search on file creation and modification activity by file name and path. See [Create file query](#UUID-f00a18fe-0b9e-db51-a844-09ec3ef50f97).
* **Network**: Search network activity by IP address, port, host name, protocol, and more. See [Create network query](#UUID-21491250-6de0-4323-a9b9-55846d093c20).
* **Image Load**: Search on module load into process events by module IDs and more. See [Create image load query](#UUID-3f0d8c22-b647-145e-ec59-698d9a78dc4e).
* **Registry**: Search on registry creation and modification activity by key, key value, path, and data. See [Create registry query](#UUID-30525edd-afa3-3d1c-60e4-9d64ce6c8ce2).
* **Event Log**: Search Windows event logs and Linux system authentication logs by username, log event ID (Windows only), log level, and message. See [Create event log query](#UUID-5dce157d-b851-d31f-ecd3-648773cc15ec).
* **Network Connections**: Search security event logs by firewall logs, endpoint raw data over your network. See [Create network connections query](#UUID-b7cbcdd5-cb02-8a32-378d-9c9670dbc06b).
* **Authentications**: Search on authentication events by identity, target outcome, and more. See [Create authentication query](#UUID-b93af69f-d407-8cc9-fe7b-6c4990f3e080).
* **All Actions**: Search across all network, registry, file, and process activity by endpoint or process. See [Query across all entities](#UUID-e28e376c-6bd2-cf9a-c1b6-e160c3c418f5).

**XQL Search** also provides flexibility for both on-demand query generation and scheduled queries.
