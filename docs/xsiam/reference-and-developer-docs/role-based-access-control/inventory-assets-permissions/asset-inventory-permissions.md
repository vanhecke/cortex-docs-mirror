# Asset Inventory permissions

Path: Cortex XSIAM Documentation > Reference and developer docs > Role-Based Access Control > Inventory - Assets permissions > Asset Inventory permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/reference-and-developer-docs/role-based-access-control/inventory-assets-permissions/asset-inventory-permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/reference-and-developer-docs/role-based-access-control/inventory-assets-permissions/asset-inventory-permissions
Applies to: Cortex XSIAM, Cortex XDR
Products: cortex-xsiam
Summary: Control access to asset inventory data and metadata in Cortex XSIAM.

Asset Inventory provides comprehensive visibility into organizational assets, such as a unified view of all assets (endpoints, cloud instances, domains, certificates), asset categorization and tagging, asset relationship mapping, and attack surface visibility.

Users access these features by going to **Inventory** → **Assets** → **All Assets**, where they can view assets such as all Cloud assets, AI assets, API Endpoints, Code assets, Compute assets, and data assets.

For more information, see [All assets](../../../detect-investigate-and-respond-to-threats/asset-management/all-assets.md).

The Asset Inventory permissions control the ability to view the unified asset landscape.

- None: Cannot view the Asset Inventory menu from **Inventory** → **Assets** → **All Assets**. Viewing asset data in cases is limited. — 
- View: SOC Tier 1 Analyst: Reference asset context during issue triage.
- View: SOC Tier-2 Analyst: Investigate asset relationships.
- View: SOC Tier-3 Analyst: Deep asset analysis for investigations.
- View: Threat Hunters: Asset context for threat hunting.
- View/Edit: Includes all View capabilities. Users can create, edit, and delete applications; create and delete application criteria; add assets to and remove assets from applications; and edit or remove the business unit of applications.
> **Note:**
> The asset inventory is primarily populated dynamically through agents and integrations.
 | Security Engineer: Maintain applications and their assets.                                                                                                                                                                                                                    |

**Required and recommended permissions**

Consider adding the following permissions:

| Permission | Permission Level | Reason |
| --- | --- | --- |
| Network Configuration | View | Strongly recommended to view IP ranges associated with assets. |
| Host Insights | View | Strongly recommended to view detailed endpoint information. |
| Agent Administrations | View | Strongly recommended to view endpoint agent details. |
| Query Center | View | Strongly recommended to run XQL queries on asset data. |
| Asset Groups | View | Strongly recommended to view asset group memberships. |
