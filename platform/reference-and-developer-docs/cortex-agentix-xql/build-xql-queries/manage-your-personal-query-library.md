# Manage your query library
> Save and manage personal XQL queries in the Query Library in Cortex.
Applies to: XSIAM AGENTIX
Other versions: CLOUD-PM CLOUD-RT `../../../cases-and-issues/investigation-and-response/build-xql-queries/manage-your-personal-query-library.md`; XDR `../../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/build-xql-queries/manage-your-personal-query-library.md`; XDR `../../cortex-xdr-xql/build-xql-queries/manage-your-personal-query-library.md`; XSIAM `../../../detect-investigate-and-respond-to-threats/investigation-and-response/build-xql-queries/manage-your-personal-query-library.md`
src: cortex-xsiam/reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/manage-your-personal-query-library, cortex-agentix/reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/manage-your-personal-query-library

Cortex provides a Query Library for saving and managing your custom Cortex Query Language (XQL) queries. When creating a query in XQL or managing your queries from the Query Center, you can save them in the Query Library.

The Query Library contains a powerful search mechanism that enables you to search in any field related to the query, such as the query name, description, creator, query text, and labels. In addition, adding a label to your query enables you to search for these queries using these labels in the Query Library.

## Add a query to your personal query library

1.  Save a query to your personal query library.

    You can do this in two ways:

    * **From XQL Search**
      1. Select **Investigation & Response** → **Search** → **XQL Search**.
      2. In the XQL query field, define the parameters of your query.
      3. Select **Save as** → **Query to Library**.
    * **From the Query Center**
      1. Select **Investigation & Response** → **Search** → **Query Center**.
      2. Locate the query that you want to save to your personal query library.
      3. Right-click anywhere in the query row, and select **Save query to library**.
2. Set the following parameters:
   * **Query Name**: Specify a unique name for the query. Query names must be unique in both private and shared lists, which includes other people’s queries.
   * **Query Description** (Optional): Specify a descriptive name for your query.
   * **Labels** (Optional): Specify a label that is associated with your query. You can select a label from the list of predefined labels or add your label and then select **Create Label**. Adding a label to your query enables you to search for queries using this label in the **Query Library**.
   * **Share with others**: You can either set the query to be private and only accessible by you (default) or move the toggle to **Share with others** the query, so that other users using the same tenant can access the query in their **Query Library**.
3.  Click **Save**.

    A notification appears confirming that the query was saved successfully to the library, and closes on its own after a few seconds.

    The query that you added is now listed as the first entry in the **Query Library**. The query editor is opened to the right of the query.

To view your saved query, select **Investigation & Response** → **Search** → **XQL Search**, and then select the **Query Library** tab.

## Manage your queries

**Note:**
The ability to create, edit, or share queries is governed by access management. If certain options are unavailable, contact your administrator. For more information, see [Manage access to saved queries](../../../onboard-cortex-xsiam/post-deployment/manage-user-roles-and-access-management/manage-access-to-objects/manage-access-to-saved-queries.md).

The visibility of saved queries in the **Query Library** is determined by access management. New queries follow the default access level defined in your tenant settings. You can manage who can view (and run) or edit your queries by sharing them with specific users, user groups, or API keys. You can also view queries created and shared by others in your organization if they have granted you access or marked the query as **Public**.

The following icons in the **Query Library** table help you identify the sharing status of each query:

| Icon | Description |
|---|---|
| [icon: unshared query icon] | Identifies Restricted queries you created that have not been shared. |
| | Identifies queries you created that are currently shared with others. |
| | Identifies queries created by another user that have been shared with you. |
| [icon: PANW Query] | Identifies out-of-the-box (OOTB) system queries provided by Palo Alto Networks. |

[shared B0019]

| Action | Description |
|---|---|
| **Search and filter** | Use the search field to find queries by metadata or content. Use the **Show** menu to filter by **Owned by Me**, **Owned by Others**, or **Palo Alto Networks**. |
| **Save as new** | Duplicate a query using the vertical ellipsis (⋮) menu. |
| **Share** / **Manage Access** | Once a query is saved to the library, the Owner (or an authorized Editor) can manage who else can interact with it using the vertical ellipsis (⋮) menu. The specific option available (**Share** or **Manage Access**) is determined by tenant-level settings. |
| **Change owner** | Administrators can use the vertical ellipsis (⋮) menu to change the query owner to a different user. |
| **Delete** | You can only delete queries that you own. Palo Alto Networks system queries cannot be deleted. |

## Manage access to saved queries

Once a query is saved to the library, the Owner (or an authorized Editor) can manage who else can interact with it. The options available depend on the tenant-level settings configured by your administrator.

1. In the **Query Library** tab, locate the query that you want to share.
2. Click the vertical ellipsis (⋮) and select the available action:
   * **Share**: This option appears when **Owners can Share objects they created** is enabled in tenant-level settings. It allows you to manage both **General access** and specific principals (users, user groups, and API keys).
   * **Manage Access**: This option appears when **Owners can Share objects they created** is disabled in tenant-level settings. It only allows you to change the **General access** state.
3.  (If sharing is enabled) To share the query with specific users, user groups, or API keys:

    * In the **Select users, user groups or api keys** field, search for and select the users, user groups, or API keys.
    * Select the access level: **Viewer** (can run and view) or **Editor** (can modify and, if permitted by tenant-level settings, share).

    The users, user groups, and API keys that you add are listed under **Have Access**, together with the query **Owner**.
4.  Set the **General access** drop-down menu (if authorized by tenant-level settings):

    * **Restricted**: Only users with explicit access can view the query. It is only visible to the Owner and the users, user groups, and API keys listed under **Have Access**.
    * **Public**: The query is visible to every user who has the **Query Library** enabled in their role.

    When the tenant-level setting **Owners and editors can change the general access** is unselected, the drop-down is disabled, and only an administrator can configure this option.
5. Click **Close**.
