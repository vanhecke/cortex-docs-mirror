---
description: >-
  Cortex Cloud provides a Query Library for saving and managing your own
  queries.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Manage your query library

Cortex Cloud provides a Query Library for saving and managing your custom Cortex Query Language (XQL) queries. When creating a query in XQL or managing your queries from the Query Center, you can save them in the Query Library.

The Query Library contains a powerful search mechanism that enables you to search in any field related to the query, such as the query name, description, creator, query text, and labels. In addition, adding a label to your query enables you to search for these queries using these labels in the Query Library.

<details>

<summary>How to add a query to your query library</summary>

{% hint style="info" %}
### Note

The **Query to Library** option is only available if your role has the **Create Queries** capability. For more information, see [Manage access to saved queries](https://app.gitbook.com/s/Hpcayc1yGiwVhvGJ7DK1/onboard-and-configure/post-deployment-steps/manage-user-roles-and-access-management/manage-access-to-objects/manage-access-to-saved-queries).
{% endhint %}

1. Save a query to your query library.
   * **From XQL Search**
     1. Select **Investigation & Response** → **Search** → **XQL Search**.
     2. Define the parameters of your query.
     3. Select **Save as** → **Query to Library**.
   * **From the Query Center**
     1. Select **Investigation & Response** → **Search** → **Query Center**.
     2. Under **Query History**, locate the query that you want to save.
     3. Right-click anywhere in the query row, and select **Save query to library**.
2. Set the query parameters.
   * **Query Name**: Specify a unique name for the query. Query names must be unique in both private and shared lists, which includes other people’s queries.
   * **Query Description** (Optional): Specify a descriptive summary.
   * **Labels** (Optional): Assign labels to categorize your query for faster filtering. You can select a label from the list of predefined labels or add your label and then select **Create Label**. Adding a label to your query enables you to search for queries using this label in the Query Library.
3.  Click **Save**.

    The query is now listed in the Query Library as a **Restricted** query (visible only to you). To make the query available to other users, user groups, or API keys, you must configure its sharing settings.

</details>

<details>

<summary>Managing your queries</summary>

{% hint style="info" %}
### Important

The ability to create, edit, or share queries is governed by access management. If certain options are unavailable, contact your administrator. For more information, see [Manage access to saved queries](https://app.gitbook.com/s/Hpcayc1yGiwVhvGJ7DK1/onboard-and-configure/post-deployment-steps/manage-user-roles-and-access-management/manage-access-to-objects/manage-access-to-saved-queries).
{% endhint %}

The visibility of saved queries in the Query Library is determined by access management. New queries follow the default access level defined in your tenant settings. You can manage who can view (and run) or edit your queries by sharing them with specific users, user groups, or API keys. You can also view queries created and shared by others in your organization if they have granted you access or marked the query as **Public**.

The following icons in the Query Library table help you identify the sharing status of each query:

* ![unshared-query-icon.png](https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-6359b4205fea8606544d7b4c7c5687156ace7e55%2F37c3a4ad2bb6f44d4308fefd1bf2f160aa4880d63371ce0d555e7a76c20fe413.png?alt=media\&token=5720ff46-4c08-4054-8767-3faf111579a4): Identifies **Restricted** queries you created that have not been shared.
* ![query-created-by-me-shared-icon.png](https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-4c2484efc33cdb3c32f1c42d33c301ce206a1e9e%2F16055063280c802f2b07a1f4c05b8280aa0dbdfa66ad7afa2a9a17d4da5ad613.png?alt=media\&token=f027fc5a-6adf-4e08-9db9-aa8d4219831d): Identifies queries you created that are currently shared with others.
* ![query-created-by-someone-else-shared.png](https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-211db7c1c72ee56b7a8668d8d4bfcc9d4cad3075%2Fc68972d774408ebfd8f5b417ddf5fa546708840fd5bd35a68436aea30b7c6f21.png?alt=media\&token=35fd7b3d-53bf-4ff1-974b-bd3a3011a6aa): Identifies queries created by another user that have been shared with you.
* ![PANW\_Query.png](https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-ab9cbf4664bc7ca78d8ad14b6930c1971098f501%2F166b1287c043c7d155758b65cc6295d55aab36df8c01e9f42ae5ea8f06bce5ab.png?alt=media\&token=8154ad4a-3712-4d0e-8b99-2ed011f486ad): Identifies out-of-the-box (OOTB) system queries provided by Palo Alto Networks.

Use the following tools and the vertical ellipsis (⋮) menu to manage your saved queries:

* **Search and filter**: Use the search field to find queries by metadata or content. Use the **Show** menu to filter by **Owned by Me**, **Owned by Others**, or **Palo Alto Networks**.
* **Save as new**: Duplicate a query using the vertical ellipsis (⋮) menu.
* **Share**/**Manage Access**: Once a query is saved to the library, the Owner (or an authorized Editor) can manage who else can interact with it using the vertical ellipsis (⋮) menu. The specific option available (**Share** or **Manage Access**) is determined by tenant-level settings.
* **Change owner**: Administrators can use the vertical ellipsis (⋮) menu to change the query owner to a different user.
* **Delete**: You can only delete queries that you Own. Palo Alto Networks system queries cannot be deleted.

</details>

<details>

<summary>Manage access to saved queries</summary>

Once a query is saved to the library, the Owner (or an authorized Editor) can manage who else can interact with it. The options available depend on the tenant-level settings configured by your administrator.

1. In the **Query Library** tab, locate the query you want to share in the table.
2. Click the three dot, vertical ellipsis (⋮) and select the available action:
   * **Share**: This option appears when **Owners can Share objects they created** is enabled in tenant-level settings. It allows you to manage both **General access** and specific principals (users, user groups, and API keys).
   * **Manage Access**: This option appears when **Owners can Share objects they created** is disabled in tenant-level settings. It only allows you to change the **General access** state.
3. (If sharing is enabled) To share with specific entities:
   * Search for the User, User Group, or API Key.
   * Assign the access level: **Viewer** (can run/view) or **Editor** (can modify and, if permitted by tenant-level settings, share).
4.  Set the **General access** drop-down menu (if authorized by tenant-level settings):

    * **Restricted**: The query is private. It is only visible to the Owner and the specific principals added to the list.
    * **Public**: The query is visible to every user who has the Query Library enabled in their role.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Note</h3><p>When the tenant-level setting <strong>Owners and editors can change the general access</strong> is unselected, the drop-down is disabled and only an administrator can configure this option.</p></div>
5. Click **Save**.

</details>
