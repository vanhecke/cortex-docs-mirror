# ServiceNow Asset Enrichment details

When Asset Enrichment is selected, CI records from ServiceNow are matched to existing assets in the Cortex Unified Asset Inventory (UAI). Matching logic evaluates CMDB CI fields against Cortex asset fields in a specific priority order; the first successful match determines the link.

### **Asset matching priority**

Cortex Cloud compares records using the following fields in order. Once a match is found using a high-priority field, it stops searching and links the records.

| Priority | CMDB CI Field            | Notes                                                                                                                                                 |
| -------- | ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1        | object\_id               | Native cloud identifiers such as AWS instance ID, Azure ARM resource ID, or GCP self-link. This is typically populated by ServiceNow Cloud Discovery. |
| 2        | u\_cloud\_instance\_id   | Custom field used by some organizations as an alternative cloud identifier. This is skipped if the field does not exist on the table.                 |
| 3        | host\_name + ip\_address | Compound match where both fields must match. This reduces false positives from hostname reuse.                                                        |
| 4        | fqdn                     | Fully qualified domain name, which is more specific than a bare hostname.                                                                             |
| 5        | ip\_address              | Standalone IP match. There is a risk of stale or reused IPs so this is used only when higher-priority fields are empty.                               |
| 6        | host\_name               | Bare hostname fallback which carries a high false-positive risk in large environments with hostname collisions.                                       |

### **Resolving data conflicts and overlaps**

If identifiers are duplicated or shared across multiple assets, Cortex Cloud applies logical rules to ensure tags are assigned accurately.

* One-to-many matches: If one Cortex asset matches multiple ServiceNow CIs, the CI with the most recent update timestamp is used.
* Many-to-one matches: If multiple Cortex assets match a single CI (for example a cluster CI matching multiple nodes), the tags are applied to all matched Cortex assets.

### **Supported CI tables for automated matching**

While many tables can be used for general enrichment, matching logic runs only against specific CI tables, regardless of which tables you select for tag enrichment. Tables not listed below are used for enrichment only and not for the initial asset matching process.

Tables for Alibaba Cloud and specialized Azure/AWS services are supported if they are inherited subclasses of the categories below.

| Cortex Asset Category     | CMDB CI Tables Eligible for Automated Matching                                                                                                                                                                                              |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| VM instances              | <ul><li>cmdb_ci_vm_instance</li><li>cmdb_ci_ec2_instance</li><li>cmdb_ci_azure_vm_instance</li><li>cmdb_ci_gcp_vm_instance</li><li>cmdb_ci_hyper_v_instance</li><li>cmdb_ci_vmware_instance</li><li>cmdb_ci_alibabacloud_instance</li></ul> |
| General devices           | <ul><li>cmdb_ci_server</li><li>cmdb_ci_linux_server</li><li>cmdb_ci_win_server</li><li>cmdb_ci_unix_server</li><li>cmdb_ci_computer</li><li>cmdb_ci_hardware</li></ul>                                                                      |
| Kubernetes infrastructure | <ul><li>cmdb_ci_k8s_cluster</li><li>cmdb_ci_k8s_node</li></ul>                                                                                                                                                                              |
| Networking and security   | <ul><li>cmdb_ci_cloud_load_balancer</li><li>cmdb_ci_lb</li><li>cmdb_ci_ip_firewall</li><li>cmdb_ci_azure_firewall</li><li>cmdb_ci_azure_load_balancer</li></ul>                                                                             |
