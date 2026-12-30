# 'public network access enabled' is not set to 'False' for mySQL servers misconfiguration detected in

ID: appsec/appsec_azure_53
Severity: Medium
Tags: cortex-cloud, appsec

By disabling public network access and only allowing connections from trusted IP addresses or networks, you can help to mitigate these risks and ensure that only authorized users and systems are able to connect to the MySQL server. This can help to protect the server and its data from unauthorized access or attacks, and can help to maintain the confidentiality, integrity, and availability of the server and its resources.

## Response

Resource: azurerm_mysql_server Arguments: public_network_access_enabled resource "azurerm_mysql_server" "examplea" { ... + public_network_access_enabled = false }
