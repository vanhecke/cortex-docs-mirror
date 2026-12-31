# Azure SQL Databases with disabled Email service and co-administrators for Threat Detection misconfig
RuleID: APPSEC_AZURE_27
Sev: LOW
Cat: Monitoring
Subcat: Alerting And Notifications
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
MappedRule: c2ce11a6-a1c2-48f9-9b24-f1384d6ced01
Tags: cortex-cloud; appsec
src: iac-security/monitoring/appsec-azure-27

## Impact

Enable Email Service and Co-administrators to receive security alerts from the SQL server. Providing the email address to receive alerts ensures that any detection of anomalous activities is reported as soon as possible, enabling early mitigation of any potential risk detected.

## How to Fix

Resource: Microsoft.Sql/servers/databases { "type": "Microsoft.Sql/servers/databases", "apiVersion": "2020-08-01-preview", "name": "[variables('dbName')]", "location": "[parameters('location')]", "sku": { "name": "[parameters('sku')]" }, "kind": "v12.0,user", "properties": { "collation": "SQL_Latin1_General_CP1_CI_AS", "maxSizeBytes": "[mul(parameters('maxSizeMB'), 1048576)]", "catalogCollation": "SQL_Latin1_General_CP1_CI_AS", "zoneRedundant": false, "readScale": "Disabled", "storageAccountType": "GRS" }, "resources": [ { "type": "Microsoft.Sql/servers/databases/securityAlertPolicies", "apiVersion": "2014-04-01", "name": "[concat(variables('dbName'), '/current')]", "location": "[parameters('location')]", "dependsOn": [ "[resourceId('Microsoft.Sql/servers/databases', parameters('serverName'), parameters('databaseName'))]" ], "properties": { "state": "Enabled", "disabledAlerts": "", "emailAddresses": "[variables('emailAddresses')[copyIndex()]]", + "emailAccountAdmins": "Enabled" } } ] }
