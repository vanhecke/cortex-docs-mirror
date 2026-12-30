# Azure Front Door does not have the Azure Web application firewall (WAF) enabled misconfiguration det

ID: appsec/appsec_azure_121
Severity: Low
Tags: cortex-cloud, appsec

WAF is a security feature that provides protection for web applications by inspecting incoming traffic and blocking malicious requests before they reach the application. When WAF is enabled on an Azure Front Door, it analyzes incoming traffic to the front door and blocks requests that are determined to be malicious based on a set of rules. This can help to protect your application from a variety of threats, such as SQL injection attacks, cross-site scripting (XSS) attacks, and other types of attacks.

## Response

Resource: azurerm_frontdoor Arguments: web_application_firewall_policy_link_id resource "azurerm_frontdoor" "example" { ... + web_application_firewall_policy_link_id = "this_is_id" ... }
