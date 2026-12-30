# My SQL server disables geo-redundant backups misconfiguration detected in code

ID: appsec/appsec_azure_94
Severity: Low
Tags: cortex-cloud, appsec

Ensure that your Microsoft Azure My SQL database servers have geo-redundant backups enabled, to allow you to restore your My SQL servers to a different Azure region in the event of a regional outage or a disaster. Geo-restore is the default recovery option when your My SQL database server is unavailable because of a large-scale incident, such as a natural disaster, occurs in the region where the database server is hosted. During geo-restore, the My SQL server configuration can be changed. These configuration changes include compute generation, vCore, backup retention period and backup redundancy options.

## Response

Resource: azurerm_mysql_server Arguments: geo_redundant_backup_enabled resource "azurerm_mysql_server" "example" { ... + geo_redundant_backup_enabled = true }
