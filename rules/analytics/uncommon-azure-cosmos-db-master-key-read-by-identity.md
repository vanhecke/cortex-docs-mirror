# Uncommon Azure Cosmos DB master key read by identity

ID: analytics/uncommon-azure-cosmos-db-master-key-read-by-identity
Severity: Low
Type: analytics_bioc
MITRE: Unsecured Credentials (T1552)
Tactics: Credential Access (TA0006)
Data sources: Azure Audit Log
Modules: Cloud

A cloud identity read master keys from an Azure Cosmos DB account, which is uncommon for this identity.

## Goal

Obtain Cosmos DB master keys to gain full access to the database, allowing data exfiltration, modification, or destruction.

## Response

Check the identity's actions before and after the key read operation. Verify whether the identity is authorized to access Cosmos DB master keys. Determine if the retrieved keys were used to access or modify data in the Cosmos DB account.
