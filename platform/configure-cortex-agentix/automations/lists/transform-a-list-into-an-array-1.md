# Transform a list into an array
> Transform a Cortex AgentiX list into an array for automation workflows.
Applies to: AGENTIX
Other versions: XSIAM `../../../configure-cortex-xsiam/automations/lists/transform-a-list-into-an-array-1.md`
src: cortex-agentix/configure-cortex-agentix/automations/lists/transform-a-list-into-an-array-1

Create a transformer to split a list into an array, add or edit a task in a playbook, or map an instance.

1. Go to **Investigation & Response** → **Automation** → **Playbooks** and create or edit a playbook.
2. Select **Create Task**.
3. In the **Choose script** field, select **Set automation**.
4. In the **Key** field, enter the key name.
5. In the **value** field, click {}
6. Add a transformer.
   1. Click **Filters And Transformers**.
   2. In the **Get** field, click {}.
   3. Expand the Lists node and select a list to transform.
   4. In **Apply transformers on the field**, click **Add transformer**.
   5. Search for and select **Split**.
   6. (Optional) In the **delimiter** field, type the delimiter used to separate the items in the string (default is ",").
   7. Click **Save**.
7. Save playbook.

For an example of using a transformer in a list, see [Filter and Transform data](../../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/playbooks/build-your-playbook/customize-your-playbook/filter-and-transform-data.md).
