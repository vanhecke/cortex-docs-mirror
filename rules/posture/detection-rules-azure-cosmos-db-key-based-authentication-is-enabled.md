# Azure Cosmos DB key based authentication is enabled

ID: posture/detection-rules-azure-cosmos-db-key-based-authentication-is-enabled
Severity: Medium
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Unauthorized access to Azure Cosmos DB can occur if key-based authentication is enabled without proper controls. Improper configuration of key-based authentication exposes sensitive data and allows attackers to alter database settings. Azure Cosmos DB's key-based authentication allows access using account keys. Disabling metadata write access via account keys enhances security by preventing unauthorized modifications to database resources. Compromised keys could lead to data breaches or service disruptions. The impact of this misconfiguration includes data loss, unauthorized data modification, and potential service disruption. Restricting key-based access minimizes the blast radius of a compromised key, improving overall security posture and ensuring data integrity. Implement role-based access control ('RBAC') to manage access to Azure Cosmos DB resources. Regularly rotate account keys and use strong, unique keys. Consider limiting the number of users with 'read' and 'write' permissions to only authorized personnel.

## Response

As of the current Azure Portal design, there is no direct UI switch or setting within the Azure Cosmos DB blade to disable key-based (local) authentication. This specific security control, can only be managed programmatically. Please use the CLI given below to remediate the misconfiguration: az cosmosdb update --name ${entity} --resource-group ${entity} --disable-key-based-metadata-write-access true
