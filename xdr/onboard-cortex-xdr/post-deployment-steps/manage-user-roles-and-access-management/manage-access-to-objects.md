---
description: Control user access to Cortex XDR objects and saved content.
tags:
  - cortex-xdr
---

# Manage access to objects

Cortex XDR enforces least-privileged access by allowing you to manage access for individual instances of custom (user-defined) objects. Access management for these items is handled through a common experience for per-object access, which allows you to treat these tools as distinct objects with their own access settings.

<details>

<summary>What are Objects?</summary>

Objects are the tools used to visualize, analyze, and interact with information within Cortex XDR. By managing access at the object level, you can isolate sensitive information between teams (such as SOC vs. Internal Threat) or departments (such as CloudOps vs. SecOps).

In Cortex XDR, objects are functional components or configurations. There are two primary categories of objects:

**Custom objects**

User-defined objects created, imported, or duplicated by users. These are the primary focus of per-object access management.

Supported custom objects include:

* Dashboards and widgets
* Report Templates
* Playbooks and Scripts
* Saved Cortex Query Language (XQL) queries (located in the Query Library)
* User-managed datasets (User, Lookup, Dataset Views, and Correlation datasets)

**System objects**

Out-of-the-box objects provided by Palo Alto Networks. These are **Public** by default and are read-only; they cannot be edited or deleted, and their ownership cannot be changed. Yet, they can often be duplicated to create a custom version. System objects are available to any user who has the corresponding component (such as **Dashboards & Reports** → **Dashboards** or **Investigation & Response** → **Automations** → **Playbooks**) enabled in their role.

</details>

<details>

<summary>Access examples</summary>

Granular per-object access supports various organizational security requirements:

1. **Use only by SOC team**: A "flat" structure where all analysts can see all objects. This is the default setting for the tenant. By default, newly created custom objects, such as a specific investigation dashboard or a complex XQL saved query, are **Restricted** and visible only to the creator; the owner can then make them **Public** to allow the entire team to view or edit them based on their role permissions.
2. **Both SOC team and Internal threat**: Specific objects, such as sensitive dashboards and saved queries, are created by a member of the Internal Threat team and made accessible only to the Internal Threat user group. Members of the Internal Threat team create these objects and share them only with their peers or their specific user group. Members of the SOC team do not have access to these objects, as they are not visible or accessible to any users who have not been explicitly granted access.
3. **Both SOC team and Cloud team**: Provides department isolation. Each team only accesses its own custom objects, such as playbooks and scripts; the SOC team cannot see Cloud team objects, and vice versa.

</details>

<details>

<summary>Key concepts</summary>

Before configuring access, it is important to understand the different states and roles that define an object's security access.

**General access states**

The **General access** setting determines the baseline visibility for an object:

* **Restricted** (default): To ensure least privileged access, all newly created custom objects are **Restricted** by default. The object is visible only to the **Owner** and those specifically shared with.
* **Public**: The object is visible to all users who have that component enabled in their role permissions. Users with the additional **Edit Public \[Object]** role permissions can also modify these custom objects.

**Per-object roles**

*   **Owner**: The person who created the object. Every object has an assigned Owner responsible for managing its lifecycle and access. Owners have full control, including the ability to edit content, delete the object, and, depending on tenant-level settings, share the object with other principals (users, user groups, or API keys) as an Editor or Viewer. For more information, on tenant-level settings, see [Step 1: Configure tenant-level access settings](#UUID-08918f93-4ec6-0395-cbf6-3b464db51e02_sidebar-id23537462391596).

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Note</h3><p>Only the Owner or an Administrator can delete a custom object.</p></div>
* **Editor**: Can view and modify the object. They can also manage access for others if permitted by tenant settings.
* **Viewer**: Can see the definition of the object and its results, such as see the underlying logic of a script or view a dashboard, but cannot make any changes to the configuration or access settings.
*   **Administrative access**: Account and Instance Administrators have inherent visibility into all objects (including **Restricted** ones) regardless of whether they have been explicitly shared with them. They can also **Change Owner** for any object.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Important</h3><p>While Per-object access controls the visibility of the object (such as a dashboard or saved query), the underlying data remains governed by Scope-Based Access Control (SBAC). A user must have the appropriate SBAC permissions to view the data available through an object.</p></div>

**API enforcement**

Public APIs for functional objects strictly enforce these object-level permissions. To interact with a **Restricted** object via the API (such as using GET, INSERT, or DELETE methods), the API Key must be explicitly added to that specific object’s access list with the required **Viewer** or **Editor** role.

</details>

<details>

<summary>Sharing icons</summary>

The following icons indicate the sharing status and origin of an object in management tables:

* ![unshared-query-icon.png](https://2127116976-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FcyIgISZgANJYkmLlnwdK%2Fuploads%2Fgit-blob-6359b4205fea8606544d7b4c7c5687156ace7e55%2Ffd83685b70685e9a5e735c9c2bde9702593ece6d1be3fa9da81dac6c398b7717.png?alt=media\&token=22d937c6-b128-4790-b2ac-4b77cbdb3078): A **Restricted** object you created that is not shared with anyone else.
* ![query-created-by-me-shared-icon.png](https://2127116976-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FcyIgISZgANJYkmLlnwdK%2Fuploads%2Fgit-blob-4c2484efc33cdb3c32f1c42d33c301ce206a1e9e%2Ff2e52fe278d89e3a187fae22b7c5a645a35ecbac5a4e84baa785a759609e40ed.png?alt=media\&token=611b42dc-3223-4154-9621-d3df82d75c4e): An object you created that is currently shared with other users, groups, or API keys.
* ![query-created-by-someone-else-shared.png](https://2127116976-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FcyIgISZgANJYkmLlnwdK%2Fuploads%2Fgit-blob-211db7c1c72ee56b7a8668d8d4bfcc9d4cad3075%2Fc68972d774408ebfd8f5b417ddf5fa546708840fd5bd35a68436aea30b7c6f21.png?alt=media\&token=ea4b4073-60e7-451e-8422-b8370409da0b): An object created by another user that has been shared with you.
* ![PANW\_Query.png](https://2127116976-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FcyIgISZgANJYkmLlnwdK%2Fuploads%2Fgit-blob-ab9cbf4664bc7ca78d8ad14b6930c1971098f501%2F166b1287c043c7d155758b65cc6295d55aab36df8c01e9f42ae5ea8f06bce5ab.png?alt=media\&token=806f9120-d373-4876-9907-1f70674bc06b): A Palo Alto Networks object provided out-of-the-box. These are **Public**, read-only, cannot be deleted, and ownership cannot be transferred.

</details>

<details>

<summary>How to change an object owner</summary>

To ensure continuity when personnel changes occur or to hand off management of an object, the ownership of an object can be changed.

* **Administrative privilege**: Only Account Admins and Instance Administrators can change the owner of an object. Other users who are Owners and Editors cannot perform this action.
* **Change Owner**: Using the **Change Owner** action in the management table of the specific object, administrators can select a new user to take over full control. Once changed, the new user assumes all Owner-level rights, including the ability to edit, delete, and share with other principals (users, user groups, and API keys).

</details>

<details>

<summary>How to configure access to objects?</summary>

Configuring access follows a top-down workflow:

1. [Tenant-level settings](#UUID-08918f93-4ec6-0395-cbf6-3b464db51e02_sidebar-id23537462391596): Establish the "rules of engagement" for the entire instance.
2. [Role permissions](#UUID-08918f93-4ec6-0395-cbf6-3b464db51e02_sidebar-id235374626441367): Enable specific components and define additional capabilities for those roles.
3. [Per-object access](#UUID-08918f93-4ec6-0395-cbf6-3b464db51e02_sidebar-id235374643474739): Manage visibility and access levels for specific dashboards and queries and queries.
4. [Scope-Based Access Control (SBAC)](#UUID-08918f93-4ec6-0395-cbf6-3b464db51e02_sidebar-id235374662582324): Ensure the user has the required permissions to view the underlying data available through the object.

**Step 1: Configure tenant-level access settings**

Administrators first establish the "rules of engagement" for all objects. These settings are located under **Settings** → **Configurations** → **Access Management** → **Objects**:

* **Owners can Share objects they created** (default): Allows the creator (Owner) of an object to share it with users, user groups, or API keys. When enabled, the **Share** option is available in object menus. When disabled, this is replaced with the **Manage Access** option.
  * **Editors can also Share objects with others** (default): Allows users with Editor access to further share the object with additional principals (users, user groups, and API keys).
* **Owners and editors can change the general access** (default): Allows the object owner and any user with Editor access to modify the object's **General access** settings (**Restricted** or **Public**) using the drop-down menu in the object's sharing settings. When disabled, only an administrator can change this state.
*   **Default access for newly created objects**: Sets the baseline visibility for custom objects at the time of creation, whether created interactively or via the Public API (PAPI).

    * **Restricted** (default): New objects are visible only to the **Owner** and those with whom they are specifically shared.
    * ​**Public**: New objects are immediately visible as **Viewer** to all users who have the corresponding component enabled in their role permissions.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h4>Note</h4><p>This setting currently does not apply to playbooks and scripts.</p></div>

**Step 2: Set role permissions**

Once tenant-level policies are established, configure individual roles to allow users to interact with specific components. Role permissions for objects have transitioned from the legacy "None/View/View-Edit" model to a granular "Disabled/Enabled" model. To configure these:

1. Select **Settings** → **Configurations** → **Access Management** → **Roles**.
2. Right-click the relevant user role, and select **Edit Role**.
3. Under **Components**, expand each list, set the applicable component (such as **Dashboards & Reports** → **Dashboards**) to one of the following:
   * **Disabled**: The component is hidden from the user's navigation menu. The user cannot access any objects associated with this component, even if they were previously shared with them.
   * **Enabled**: The component is visible in the user's navigation menu. The user can view **Public** objects and any **Restricted** objects shared with them.
4.  Define additional capabilities.

    If enabled, refine capabilities using the following checkboxes:

    * **Create \[Object]**: Allows the user to create new instances; the user is automatically designated as the **Owner** of the newly created object, which grants the inherent right to edit, delete, and manage sharing for that specific object.
    * **Edit Public \[Object]**: Allows the user to modify custom objects that have been set to **Public** General access, even if they are not the owner.
5. Save the changes.

Once a component is enabled using role permissions, sharing is managed at the individual object level. Owners and authorized editors can share with other principals (users, user groups, or API keys) directly on the object.

**Step 3. Configuring per-object access**

For more information on managing visibility and access levels for specific custom objects, see the following topics:

* [Manage access to dashboards](#UUID-30189e89-d352-d100-5a89-45bc7cedd743)
* [Manage access to report templates](#UUID-83dc9f4d-f51a-5ece-b6e7-0bba0558a8db)
* [Manage access to playbooks and scripts](#UUID-d7dcb3ef-cc2f-bdd3-b00d-369eaae41c20)
* [Manage access to saved queries](#UUID-3fed3ce9-dad1-e113-c0c6-252a49b62c66)

**Step 4. Configure SBAC permissions**

For more information on managing user scope so users have the permissions necessary to view the data available through the object, see [Manage user scope](#UUID-c4e04c0a-5701-9f78-1fd3-ae2c976e7908).

</details>
