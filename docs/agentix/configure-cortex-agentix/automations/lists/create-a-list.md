# Create a list

Path: Cortex AgentiX Documentation > Configure Cortex AgentiX > Automations > Lists > Create a list
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/automations/lists/create-a-list
Products: cortex-agentix
Summary: Create lists to store reusable automation data in Cortex AgentiX.
To create a Text, Markdown, HTML, CSS, or JSON list type:

1. Go to **Settings** → **Configurations** → **Object Setup** → **Lists** → **Add a List**.
2. Enter a name for the list.
3. From the list, select the **Content Type**.
4.  Set **Permissions** for the list. By default, all roles can read and edit the list. You can instead choose specific roles to have read-only or read-and-edit access.

    > **Note:**
> If you intend to use the list as part of an Automation Exclusion Policy, we recommend choosing specific roles for read and edit access. For more information on using lists in exclusion policies, see [Manage automation exclusion policies](../automation-exclusion-center/manage-automation-exclusion-policies.md).

5. Add content as required. For an example of a JSON list and how to use it, see [Use cases: JSON lists](use-cases-json-lists.md).
6. To save, do one of the following:
   * Click **Save**.
   * Click **Save Version** to save your changes in **Version history for all Lists**. This allows you to revisit and restore previous versions.

> **Note:** If you want to edit a list from a content pack, you need to duplicate or detach a list. Detached lists do not receive updated content in subsequent Cortex AgentiX content releases. To retain an updated list, reattach it.
