# ServiceNow Asset Enrichment details

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Vendor-specific data sources and connectors > ServiceNow > ServiceNow Asset Enrichment details
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/servicenow/servicenow/servicenow-asset-enrichment-details
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/servicenow/servicenow/servicenow-asset-enrichment-details
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/servicenow/servicenow/servicenow-asset-enrichment-details
Applies to: Cortex XSIAM, Cortex Cloud

When Asset Enrichment is selected, CI records from ServiceNow are matched to existing assets in the Cortex Unified Asset Inventory (UAI). Matching logic evaluates CMDB CI fields against Cortex asset fields in a specific priority order; the first successful match determines the link.

### **Asset matching priority**

Cortex XSIAM compares records using the following fields in order. Once a match is found using a high-priority field, it stops searching and links the records.

| Priority | CMDB CI Field | Notes |
| --- | --- | --- |
| 1 | object_id | Native cloud identifiers such as AWS instance ID, Azure ARM resource ID, or GCP self-link. This is typically populated by ServiceNow Cloud Discovery. |
| 2 | u_cloud_instance_id | Custom field used by some organizations as an alternative cloud identifier. This is skipped if the field does not exist on the table. |
| 3 | host_name + ip_address | Compound match where both fields must match. This reduces false positives from hostname reuse. |
| 4 | fqdn | Fully qualified domain name, which is more specific than a bare hostname. |
| 5 | ip_address | Standalone IP match. There is a risk of stale or reused IPs so this is used only when higher-priority fields are empty. |
| 6 | host_name | Bare hostname fallback which carries a high false-positive risk in large environments with hostname collisions. |

### **Resolving data conflicts and overlaps**

If identifiers are duplicated or shared across multiple assets, Cortex XSIAM applies logical rules to ensure tags are assigned accurately.

* One-to-many matches: If one Cortex asset matches multiple ServiceNow CIs, the CI with the most recent update timestamp is used.
* Many-to-one matches: If multiple Cortex assets match a single CI (for example a cluster CI matching multiple nodes), the tags are applied to all matched Cortex assets.

### **Supported CI tables for automated matching**

While many tables can be used for general enrichment, matching logic runs only against specific CI tables, regardless of which tables you select for tag enrichment. Tables not listed below are used for enrichment only and not for the initial asset matching process.

Tables for Alibaba Cloud and specialized Azure/AWS services are supported if they are inherited subclasses of the categories below.

- VM instances: cmdb_ci_vm_instance
- VM instances: cmdb_ci_ec2_instance
- VM instances: cmdb_ci_azure_vm_instance
- VM instances: cmdb_ci_gcp_vm_instance
- VM instances: cmdb_ci_hyper_v_instance
- VM instances: cmdb_ci_vmware_instance
- VM instances: cmdb_ci_alibabacloud_instance
- General devices: cmdb_ci_server
- General devices: cmdb_ci_linux_server
- General devices: cmdb_ci_win_server
- General devices: cmdb_ci_unix_server
- General devices: cmdb_ci_computer
- General devices: cmdb_ci_hardware
- Kubernetes infrastructure: cmdb_ci_k8s_cluster
- Kubernetes infrastructure: cmdb_ci_k8s_node
- Networking and security: cmdb_ci_cloud_load_balancer
- Networking and security: cmdb_ci_lb
- Networking and security: cmdb_ci_ip_firewall
- Networking and security: cmdb_ci_azure_firewall
- Networking and security: cmdb_ci_azure_load_balancer
