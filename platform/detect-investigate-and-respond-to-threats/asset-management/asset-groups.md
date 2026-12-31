# Asset groups
> Create and manage asset groups in Cortex for filtering and access control.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT
src: cortex-xsiam/detect-investigate-and-respond-to-threats/asset-management/asset-groups, cortex-xdr/detect-investigate-and-respond-to-threats/asset-management/asset-groups, cortex-cloud-posture-management/cloud-inventory-and-environment/asset-groups, cortex-cloud-runtime-security/asset-managment/asset-groups

By grouping assets based on shared attributes, you can address them collectively to enable more efficient bulk actions and simplify scoping across the platform. You can create an asset group by navigating to **Inventory** → **Assets** → **Groups** and clicking **Add Group**.

[only XSIAM CLOUD-PM CLOUD-RT]

When creating or editing a dynamic asset group, you can enable the **Show only fields supported for access management** option. Enabling this toggle limits the available fields in the **Assets** table to display only the subset of attributes supported for Scope-Based Access Control (SBAC). Using this option ensures that the asset group can be used to define granular user scopes in Access Management. To view the complete and current list of supported scoping attributes, see Manage user scope.

[/only]

[only XDR]

When creating or editing a dynamic asset group, you can enable the **Show only fields supported for access management** option. Enabling this toggle limits the available fields in the **Assets** table to display only the subset of attributes supported for Scope-Based Access Control (SBAC). Using this option ensures that the asset group can be used to define granular user scopes in Access Management. To view the complete and current list of supported scoping attributes, see [Manage user scope](../../onboard-cortex-xdr/post-deployment-steps/manage-user-roles-and-access-management/manage-user-scope.md).

[/only]

**Note:**
If an asset group uses fields outside of this supported list, it cannot be used for scoping in Access Management.

### **Dynamic and static asset groups**

You can choose between two types of asset groups. Dynamic groups use filters, such as provider or realm, to group current and future assets that meet the defined criteria, while static groups require you to manually select individual assets to include in the group.

### **Use asset groups**

After you define asset groups, you can use them for the following:

*   **Scope-Based Access Control (SBAC)**: Asset groups serve as the foundational building blocks for Asset-led Scope-Based Access Control (SBAC). This allows administrators to explicitly restrict which users can view which assets by defining access to specific Asset Groups, which simultaneously restricts their ability to view related cases and issues for those assets.

### Note
Note: You cannot create SBAC based on static groups. When using dynamic asset groups for SBAC, you can limit access based only on the following attributes: Name, Class, Category, Provider, Region, Organization Id, Organization Name, Account Name, Realm, Business Application Names, Kubernetes Resource Cluster, Kubernetes Resource Namespace, Repository Name, Resource Group, Tags, and Hierarchy Path.

* **Automation Exclusion Policies:** You can use asset groups for specific automation exclusion policies, such as the IAM User Hard Remediation and User Soft Remediation policies. By using asset groups for these policies, the system enables automatic updates of critical assets without requiring manual edits to a list. These specific exclusion policies can be configured to contain only lists, only asset groups, or a combination of both.
* **Enrich asset data:** Add information to a set of assets that isn't directly stored on the asset itself.
* **Reuse asset groups:** Reference the same group across different areas of Cortex, for example, in policies and rules.
* **Query Asset Groups in XQL**: You can query asset group information directly in Cortex Query Language (XQL) using the `asset_groups` system dataset.

**Note:**
When you create or edit an Asset Group, the changes are applied immediately to new assets and to existing assets that have been updated. Yet, it may take a few hours for the changes to appear on existing assets that have not been updated.

### Best practices for asset group management

The speed and overall performance of using asset groups depend on the amount of data processed during data creation and access operations. This impacts how fast the system can:

[only XSIAM]

* Enrich new assets with the asset groups they belong to.
* Revisit and update existing assets when an asset group's configuration is changed.
* Enforce granular Scope-Based Access Control (SBAC) that checks whether assets can be accessed based on the asset groups they belong to.

[/only]

[only XDR CLOUD-PM CLOUD-RT]

Enrich new assets with the asset groups they belong to.

* Revisit and update existing assets when an asset group's configuration is changed.
* Enforce granular Scope-Based Access Control (SBAC) that checks whether assets can be accessed based on the asset groups they belong to.

[/only]

The data processing and filtering required for grouping and scoping can increase system latency if the rule count or filtering complexity is high. To ensure optimal performance, we recommend the following:

* Use short filters and simple comparison operators in your asset group definitions to keep complexity low.
* Minimize the number of asset groups each asset belongs to. While a higher number of groups shouldn't significantly impact performance, incorrectly leveraging them for scoping at a very large scale can have a negative impact.
* Moderate the total number of asset groups, as an excessively high asset group count can increase latency. There is a limit of 5000 asset groups.

[only XSIAM XDR CLOUD-PM]

.

[/only]
