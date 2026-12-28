---
description: >-
  Review the Microsoft Azure permissions that Cortex Cloud requests for the DSPM
  Read Role (dspmRole-{suffix}) in the Data Security Posture Management (DSPM)
  capability.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# DSPM Read Role (dspmRole-{suffix})

Custom Azure RBAC role granting read access to customer data-store metadata and the ability to sample data content from supported data services for security posture assessment.

|                  |                                                                                                                                           |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Created when     | DSPM capability enabled.                                                                                                                  |
| Assigned to      | Cortex Cloud Service Principal.                                                                                                           |
| Assignment scope | Subscription.                                                                                                                             |
| Used by          | Cortex Cloud DSPM scanner, to discover customer data assets, retrieve the keys needed to scan them, and read the data for classification. |

**`dspmRole-{suffix}` permissions:**

| Permission                                                           | Description                                                                                       |
| -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Microsoft.CognitiveServices/accounts/AIServices/agents/read          | Read AI Services agent configurations to inventory AI agents for DSPM posture assessment          |
| Microsoft.CognitiveServices/accounts/AIServices/connections/read     | Read AI Services connections to map data flows and integration points for DSPM                    |
| Microsoft.CognitiveServices/accounts/AIServices/fine\_tuning/read    | Read AI Services fine-tuning data to discover and classify training data for DSPM                 |
| Microsoft.CognitiveServices/accounts/OpenAI/files/read               | Read OpenAI files to discover and classify data within Azure OpenAI deployments for DSPM          |
| Microsoft.CognitiveServices/accounts/OpenAI/fine-tunes/read          | Read OpenAI fine-tuning data to discover and classify training data for DSPM                      |
| Microsoft.CognitiveServices/accounts/OpenAI/models/read              | Read OpenAI model metadata to inventory AI models for DSPM posture assessment                     |
| Microsoft.DocumentDB/databaseAccounts/readOnlyKeys/action            | Read Cosmos DB read-only keys to authenticate data access for DSPM scanning of document databases |
| Microsoft.Storage/storageAccounts/blobServices/containers/blobs/read | Read blob data to perform DSPM data classification and sensitive data discovery scanning          |
| Microsoft.Storage/storageAccounts/blobServices/containers/read       | Read blob container metadata to discover and inventory blob data stores for DSPM scanning         |
| Microsoft.Storage/storageAccounts/fileServices/fileShares/files/read | Read file share data to perform DSPM data classification and sensitive data discovery scanning    |
| Microsoft.Storage/storageAccounts/fileServices/shares/read           | Read file share metadata to discover and inventory file share data stores for DSPM scanning       |
| Microsoft.Storage/storageAccounts/read                               | Read storage account properties to discover and inventory data stores for DSPM scanning           |

**DSPM Read Role - Outpost Scan Mode: `dspmRole-{suffix}` (outpost variant)**

Custom Azure RBAC role granting read access to customer data-store metadata on outposts and the ability to sample data content from supported data services for security posture assessment. The outpost has the targeted read-only and authentication permissions required to securely discover, index, and classify sensitive data entirely from within your environment.

|                  |                                                                                                                                                   |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Created when     | DSPM capability enabled for outposts.                                                                                                             |
| Assigned to      | Cortex Cloud Service Principal.                                                                                                                   |
| Assignment scope | Subscription.                                                                                                                                     |
| Used by          | Cortex Cloud DSPM outpost scanner, to discover customer data assets, retrieve the keys needed to scan them, and read the data for classification. |

**`dspmRole-{suffix}` (outpost variant) permissions:**

| Permission                                                                | Description                                                                                       |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Microsoft.CognitiveServices/accounts/AIServices/agents/read               | Read AI Services agent configurations to inventory AI agents for DSPM posture assessment          |
| Microsoft.CognitiveServices/accounts/AIServices/connections/read          | Read AI Services connections to map data flows and integration points for DSPM                    |
| Microsoft.CognitiveServices/accounts/AIServices/fine\_tuning/read         | Read AI Services fine-tuning data to discover and classify training data for DSPM                 |
| Microsoft.CognitiveServices/accounts/OpenAI/files/read                    | Read OpenAI files to discover and classify data within Azure OpenAI deployments for DSPM          |
| Microsoft.CognitiveServices/accounts/OpenAI/fine-tunes/read               | Read OpenAI fine-tuning data to discover and classify training data for DSPM                      |
| Microsoft.CognitiveServices/accounts/OpenAI/models/read                   | Read OpenAI model metadata to inventory AI models for DSPM posture assessment                     |
| Microsoft.DocumentDB/databaseAccounts/readOnlyKeys/action                 | Read Cosmos DB read-only keys to authenticate data access for DSPM scanning of document databases |
| Microsoft.Search/searchServices/dataSources/read                          | Read Azure AI Search data source configurations to map data lineage for DSPM                      |
| Microsoft.Search/searchServices/indexers/read                             | Read Azure AI Search indexer configurations to understand data ingestion paths for DSPM           |
| Microsoft.Search/searchServices/indexes/documents/read                    | Read Azure AI Search index documents to classify and discover sensitive data for DSPM             |
| Microsoft.Search/searchServices/indexes/read                              | Read Azure AI Search indexes to discover and classify data within search service indexes          |
| Microsoft.Search/searchServices/listAdminKeys/action                      | List admin keys for Azure AI Search to authenticate data access for DSPM scanning                 |
| Microsoft.Search/searchServices/listQueryKeys/action                      | List query keys for Azure AI Search to authenticate read-only data access for DSPM scanning       |
| Microsoft.Search/searchServices/PrivateEndpointConnectionsApproval/action | Approve private endpoint connections to Azure AI Search for secure DSPM scanning                  |
| Microsoft.Search/searchServices/read                                      | Read Azure AI Search service properties to discover search services for DSPM scanning             |
| Microsoft.Storage/storageAccounts/blobServices/containers/blobs/read      | Read blob data to perform DSPM data classification and sensitive data discovery scanning          |
| Microsoft.Storage/storageAccounts/blobServices/containers/read            | Read blob container metadata to discover and inventory blob data stores for DSPM scanning         |
| Microsoft.Storage/storageAccounts/fileServices/fileShares/files/read      | Read file share data to perform DSPM data classification and sensitive data discovery scanning    |
| Microsoft.Storage/storageAccounts/fileServices/shares/read                | Read file share metadata to discover and inventory file share data stores for DSPM scanning       |
| Microsoft.Storage/storageAccounts/read                                    | Read storage account properties to discover and inventory data stores for DSPM scanning           |
