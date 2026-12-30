# Transform a list into an array

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Automations > Lists > Transform a list into an array
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/automations/lists/transform-a-list-into-an-array-1
Products: cortex-xsiam
Summary: Transform a Cortex XSIAM list into an array for automation workflows.
Create a transformer to split a list into an array, add or edit a task in a playbook, or map an instance.

1. Go to **Investigation & Response** → **Automation** → **Playbooks** and create or edit a playbook.
2. Select **Create Task**.
3. In the **Choose script** field, select the **Set** automation.
4. In the **Key** field, enter the key name.
5. In the **value** field, click **{}**.
6. Add a transformer.
   1. Click **Filters And Transformers**.
   2. In the **Get** field, click **{}**.
   3. Expand the **Lists** node and select a list to transform.
   4. In the **Apply transformers on** field, click **Add transformer**.
   5. Search for and select **Split**.
   6. (Optional) In the **delimiter** field, type the delimiter used to separate the items in the string (default is ",").
   7. **Save** the transformer.
7. Save the task and playbook.

For an example of using a transformer in a list, see [Apply transformers to extracted data](../playbooks/build-your-playbook/customize-your-playbook/filter-and-transform-data.md).
