# Network Configuration permissions

Path: Cortex XSIAM Documentation > Reference and developer docs > Role-Based Access Control > Inventory - Assets permissions > Network Configuration permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/reference-and-developer-docs/role-based-access-control/inventory-assets-permissions/network-configuration-permissions
Products: cortex-xsiam
Summary: Configure network topology, ranges, and trusted networks in Cortex XSIAM.
Network Configuration (**Inventory** → **Assets** → **Network Configuration**) enables administrators to define and manage the organization's network topology, such as internal and external IP address ranges, internal domain suffixes, and trusted networks.

> **Note:** ### Notice
>
> **Note:** External IP address ranges: Requires an ASM or Cortex XSIAM Premium license.
>
> **Note:** Trusted Networks: Requires a Cloud Posture Security or Cortex XSIAM Premium license.

Network topology configuration is frequently shared between the Security and IT Infrastructure teams. Ensure proper coordination before altering IP ranges or trusted network definitions.

For more information, see [Network configurations](../../../detect-investigate-and-respond-to-threats/asset-management/asset-configurations/network-configuration.md).

The Network Configuration permission controls the ability to view, create, and edit network topologies, IP ranges, and trusted domains.

| Permissions | Description | Roles Example |
| --- | --- | --- |
| None | No access to the Network Configuration menu, IP ranges, internal domains, or trusted networks. | SOC Tier-1 Analyst: Does not need access to network configuration. |
| View | Read-only access to view defined IP ranges, internal domains, and trusted networks. | SOC Tier-2 and 3 Analysts, and Threat Hunters: Do not need access to network configuration. |
| View/Edit | Full access to add, edit, and delete IP address ranges, internal domains, and trusted network configurations. | Security Engineer: Responsible for maintaining network configuration. |

**Required and recommended permissions**

Consider adding the following permissions:

| Category | Permissions | Reason |
| --- | --- | --- |
| Asset Inventory | View | Strongly recommended to view assets associated with IP ranges. View/Edit for Asset Management. |
| Agent Administrations | View | Recommended for endpoint details linked to network ranges. |
| Query Center | View | Recommended to run XQL queries on network data. |
