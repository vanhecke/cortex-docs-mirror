# Uncommon Azure Cosmos DB master key read by identity
Sev: Low
Tactic: Credential Access (TA0006)
Tech: Unsecured Credentials (T1552)
ReqData: Azure Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-azure-cosmos-db-master-key-read-by-identity

## Description

A cloud identity read master keys from an Azure Cosmos DB account, which is uncommon for this identity.

## Attacker's goals

Obtain Cosmos DB master keys to gain full access to the database, allowing data exfiltration, modification, or destruction.

## Investigative actions

Check the identity's actions before and after the key read operation. Verify whether the identity is authorized to access Cosmos DB master keys. Determine if the retrieved keys were used to access or modify data in the Cosmos DB account.
