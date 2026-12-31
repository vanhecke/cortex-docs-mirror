# DSPM Resource Group Connector Role (dspmConnectorRGRole-{suffix})
> Review the Microsoft Azure permissions that Cortex requests for the DSPM Resource Group Connector Role (dspmConnectorRGRole-{suffix}) in the Data Security Posture Management (DSPM) capability.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/data-security-posture-management-dspm/dspm-resource-group-connector-role-dspmconnectorrgrole-suffix, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/data-security-posture-management-dspm/dspm-resource-group-connector-role-dspmconnectorrgrole-suffix, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/data-security-posture-management-dspm/dspm-resource-group-connector-role-dspmconnectorrgrole-suffix, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/data-security-posture-management-dspm/dspm-resource-group-connector-role-dspmconnectorrgrole-suffix, data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/data-security-posture-management-dspm/dspm-resource-group-connector-role-dspmconnectorrgrole-suffix

Custom Azure RBAC role granting permission to manage scanning infrastructure inside the Cortex-created resource group: virtual networks, route tables, network security groups, SQL servers, SQL databases, and SQL managed instances. All write and delete actions are scoped to the Cortex resource group and cannot affect customer-owned resources outside of it.

[only XSIAM XDR CLOUD-PM DSPM]

Created when: DSPM capability enabled.
Assigned to: Cortex Service Principal.
Assignment scope: The Cortex-created resource group.
Used by: DSPM scanner to provision and tear down the network and SQL infrastructure used for the clone-scan workflow inside the Cortex resource group.

[/only]

[only CLOUD-RT]

Created when: DSPM capability enabled.
Assigned to: Cortex Cloud Service Principal.
Assignment scope: The Cortex Cloud-created resource group.
Used by: Cortex Cloud DSPM scanner to provision and tear down the network and SQL infrastructure used for the clone-scan workflow inside the Cortex Cloud resource group.

[/only]

**`dspmConnectorRGRole-{suffix}` permissions:**

| Permission | Description |
|---|---|
| Microsoft.Network/networkSecurityGroups/delete | Delete network security groups within Cortex-managed resource groups. Cortex uses this to clean up temporary network security configurations after data classification operations are complete, ensuring no stale security resources remain. |
| Microsoft.Network/networkSecurityGroups/join/action | Associate network security groups with subnets or network interfaces within Cortex-managed resource groups. Cortex uses this to apply network access controls to scanning infrastructure, ensuring secure and isolated communication for data classification operations. |
| Microsoft.Network/networkSecurityGroups/securityRules/delete | Delete a Network Security Group (NSG) rule to stop overly permissive outbound traffic. Cortex uses this to remediate issues detected by the "Azure Network Security Group with overly permissive outbound rule" rule. This automated remediation tightens network security by removing rules that allow excessive access. Required for command: azure-nsg-security-rule-delete. |
| Microsoft.Network/networkSecurityGroups/securityRules/write | Modify or creates Network Security Group (NSG) rules to stop overly permissive outbound traffic. Cortex uses this to remediate issues detected by the "Azure Network Security Group with overly permissive outbound rule" rule. This automated remediation restricts network access to only what is necessary. Required for command: azure-nsg-security-rule-create. |
| Microsoft.Network/networkSecurityGroups/write | Create or updates network security groups within Cortex-managed resource groups. Cortex uses this to configure network access controls for scanning infrastructure, ensuring that only authorized traffic flows between scanning components. |
| Microsoft.Network/routeTables/delete | Delete route tables within Cortex-managed resource groups. Cortex uses this to clean up temporary routing configurations after data classification operations are complete, ensuring no stale network resources remain. |
| Microsoft.Network/routeTables/join/action | Associate route tables with subnets within Cortex-managed resource groups. Cortex uses this to apply routing configurations to scanning network segments, ensuring proper traffic management for data classification operations. |
| Microsoft.Network/routeTables/write | Create or updates route tables within Cortex-managed resource groups. Cortex uses this to configure network routing for scanning infrastructure, ensuring proper traffic flow between scanning components and database resources. |
| Microsoft.Network/virtualNetworks/delete | Delete virtual networks within Cortex-managed resource groups. Cortex uses this to clean up temporary network infrastructure after data classification operations are complete, ensuring no stale network resources remain in the environment. |
| Microsoft.Network/virtualNetworks/join/action | Associate virtual networks with subnets within Cortex-managed resource groups. Cortex uses this to establish network connectivity for scanning infrastructure used in data classification operations. |
| Microsoft.Network/virtualNetworks/subnets/delete | Delete virtual network subnets within Cortex-managed resource groups. Cortex uses this to clean up temporary network infrastructure after data classification operations are complete, ensuring no stale network resources remain. |
| Microsoft.Network/virtualNetworks/subnets/join/action | Associate subnets with resources within Cortex-managed resource groups. Cortex uses this to connect scanning VMs and database resources to the appropriate network segments for secure data classification operations. |
| Microsoft.Network/virtualNetworks/subnets/write | Create or updates subnets within Cortex-managed virtual networks. Cortex uses this to configure network segmentation for scanning infrastructure, ensuring secure and isolated communication between scanning components. |
| Microsoft.Network/virtualNetworks/write | Create or updates virtual networks within Cortex-managed resource groups. Cortex uses this to provision network infrastructure required for secure connectivity between scanning VMs and temporary database resources used for data classification. |
| Microsoft.Sql/managedInstances/\* | Perform administrative actions on Azure SQL Managed Instances within Cortex-managed resource groups, including creation, configuration, and data management. Cortex uses this to provision and manage temporary SQL Managed Instance infrastructure for data classification of managed instance databases. |
| Microsoft.Sql/servers/databases/delete | Delete Palo Alto Networks' Azure SQL server databases that are no longer needed. Cortex uses this to clean up temporary database copies after data classification operations are complete, ensuring no stale data assets remain in the environment. |
| Microsoft.Sql/servers/databases/read | Read SQL server databases. Cortex uses this for comprehensive asset discovery and security posture assessment across the Azure environment. |
| Microsoft.Sql/servers/databases/resume/action | Resume paused Azure SQL databases within Cortex-managed resource groups. Cortex uses this to manage the lifecycle of temporary database copies used for data classification, ensuring databases are available when scanning operations need to proceed. |
| Microsoft.Sql/servers/databases/write | Copy and manages SQL databases within Palo Alto Networks' Azure SQL servers. Cortex uses this to create temporary database copies for data classification and sensitive data discovery, enabling scanning without impacting production databases. |
| Microsoft.Sql/servers/delete | Delete Palo Alto Networks' Azure SQL servers that are no longer needed. Cortex uses this to clean up temporary SQL server infrastructure after data classification operations are complete, ensuring no stale resources remain in the environment. |
| Microsoft.Sql/servers/PrivateEndpointConnectionsApproval/action | Approve private endpoint connections to Palo Alto Networks' Azure SQL servers. Cortex uses this to establish secure, private connectivity between scanning infrastructure and temporary SQL servers, ensuring data classification operations occur over private network paths. |
| Microsoft.Sql/servers/virtualNetworkRules/write | Configure virtual network rules on Palo Alto Networks' Azure SQL servers to enable network accessibility from scanning VMs. Cortex uses this to establish secure network connectivity between scanning infrastructure and temporary SQL servers used for data classification. |
| Microsoft.Sql/servers/write | Create and manages Palo Alto Networks' Azure SQL servers within Cortex-managed resource groups. Cortex uses this to provision temporary SQL server infrastructure required for data classification operations, enabling secure scanning of customer database content. |
| \*/read | Provide read-only access to get metadata of all managed data assets. Cortex uses this broad read permission to inventory and assess the security posture of all Azure resources without making any modifications. |
