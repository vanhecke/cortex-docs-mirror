# Asset Groups permissions

Path: Cortex XDR Documentation > Reference and developer docs > Role-Based Access Control > Inventory - Assets permissions > Asset Groups permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/reference-and-developer-docs/role-based-access-control/inventory-assets-permissions/asset-groups-permissions
Products: cortex-xdr
Summary: Configure permissions for asset groups.
**Asset Groups permissions**

Asset Groups enable organizations to manage asset groups, such as creating logical groupings of assets, applying policies and rules to asset groups, scoping user access to specific asset groups (SBAC), and supporting automation exclusions by asset group.

> **Warning:** ### Caution
>
> **Warning:** SBAC: Asset Groups form the foundation of Scope-Based Access Control (SBAC). Granting a user View/Edit access to Asset Groups allows them to modify the groups that dictate data access boundaries for other users in the tenant.

The following features are affected:

* Asset Groups: **Inventory** → **Assets** → **Groups**. For more information, see [Asset groups](../../../detect-investigate-and-respond-to-threats/asset-management/asset-groups.md).
* User Groups: When defining or editing a user group, you can scope an asset by defining the access group. For more information, see Scope user access to applications (Application SBAC).
* Automations Exclusion Center: When selecting Edit Policy, you can add an Asset Group to exclude the relevant asset class. For more information, see [Manage automation exclusion policies](../../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/manage-automation-exclusion-policies.md).

- None: No access to the Asset Group Menu, and limited ability to view groups in SBAC and Select groups in Automation Exclusion. — SOC Tier 1 Analyst: Asset group management is not part of the daily operations.
- View: SOC Tier 2 Analyst: Reference asset groups during investigations
- View: SOC Tier 3 Analyst: Understand asset groupings for analysis.
- View: Threat Hunter: Reference asset groups for scoped hunting.
- View/Edit: All View capabilities, plus create, edit, delete, add assets to a group in SBAC, and select groups in automation exclusion — Security Engineer: Configure and maintain asset groups

**Recommended permissions**

Consider adding the following permissions:

| Permission | Permission Level | Reason |
| --- | --- | --- |
| Asset Inventory | View | Required to view assets to add to groups. |
| Host Insights | View | Recommended to view endpoint details for group context |
| Query Center | View | Recommended to run XQL queries on asset group data. |
