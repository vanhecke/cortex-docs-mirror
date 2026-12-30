# SNC Access Control Plugin

ID: posture/finding-rules-snc-access-control-plugin
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Activate the SNC Access Control plugin to control access to your instances by ServiceNow Support personnel. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_plugins.list'. Use search field to locate the plugin with id 'com.snc.snc_access_control'. If the plugin is installed, it will appear in the search results. Check the activation status of the plugin. If the plugin is activated the property 'Active' will be 'true', otherwise it will be 'false. If the plugin is not installed it wont appear in search result, follow these steps to install the plugin : https://docs.servicenow.com/bundle/washingtondc-platform-security/page/administer/security/task/t_ActivateSNCAccessControl.html.
