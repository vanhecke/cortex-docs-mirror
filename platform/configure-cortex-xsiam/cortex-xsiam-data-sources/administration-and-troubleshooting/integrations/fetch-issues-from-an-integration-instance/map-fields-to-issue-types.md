# Map fields to issue types
> Map integration fields to issue types in Cortex.
Applies to: XSIAM AGENTIX
Topics: automations-and-soar
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/administration-and-troubleshooting/integrations/fetch-issues-from-an-integration-instance/map-fields-to-issue-types, cortex-agentix/configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/administration-and-troubleshooting/integrations/fetch-issues-from-an-integration-instance/map-fields-to-issue-types

Mappers enable you to map information from incoming events to the issue fields that you have in your system. You can map to system issue fields or custom issue fields.

[only XSIAM]

Mapping event attributes or issue fields takes place in two stages. First, you map all fields that are common to all issues in the default mapping. Second, you map additional fields specific to each issue indicator type, or overwrite mapping used in the default mapping.

[/only]

[only AGENTIX]

Mapping event attributes or issue fields takes place in two stages. First, you map all of the fields that are common to all issues in the default mapping. Second, you map the additional fields that are specific to each issue indicator type, or overwrite the mapping that you used in the default mapping.

[/only]

**Note:**
On the **Classification & Mapping** page, mappings do not indicate the issue types they support. When you create a mapper, include the relevant issue types in its name. For example, `Mail Listener - Phishing`.

When mapping a list, we recommend you map to a multi-select field. Short text fields do not support lists. If you do need to map a list to a short text field, add a transformer in the relevant playbook task to split the data back into a list.

You can use this procedure for creating a classifier or duplicating an existing mapper for issue types.

[only XSIAM]

1. Navigate to Settings → Configurations → **Object Setup** → Issues → **Classification & Mapping**.
2. Click **New** and select **Issue Mapper (incoming)**. The Issue Mapper maps all fields you are pulling from the integrations to the issue fields in your layouts.
3. Under **Get data**, select the source for the data that you want to map to issue types:
   * **Pull from instance:** Select an existing integration instance.
   * **Select schema:** When the integration supports this option, retrieve all integration fields from the database. You can view the fields available for each event type.
   * **Upload JSON:** Upload a formatted JSON file that contains the fields you want to map.
4. Under **Issue Type**, start by mapping out the **Common Mapping**.\
   This mapping includes fields common to all issue types and saves time by not having to define these fields individually in each issue type.
5. Click the event attribute to which you want to map. You can further manipulate the field using filters and transformers.
6. You can click **Auto Map** to automatically map fields with common or similar names to fields in Cortex XSIAM. For example, Severity to Importance or Description to Description.
7. Repeat this process for the other issue types for which this mapping is relevant.
8. Click **Save**.
9. Go to Settings → **Data Sources & Integrations**.
   1. Select the integration instance to which you want to apply the mapper.
   2. In the integration settings, under **Mapper (incoming),** select the mapper you created and **Save**.

[/only]

[only AGENTIX]

1. Navigate to Settings → Configurations → **Object Setup** → Issues → **Classification & Mapping**.
2. Click **New** and select **Issue Mapper (incoming)**. The Issue Mapper maps all fields you are pulling from the integrations to the issue fields in your layouts.
3. Under **Get data**, select the source for the data that you want to map to issue types:
   * **Pull from instance:** Select an existing integration instance.
   * **Select schema:** When the integration supports this option, retrieve all integration fields from the database. You can view the fields available for each event type.
   * **Upload JSON:** Upload a formatted JSON file that contains the fields you want to map.
4. Under **Issue Type**, start by mapping out the **Common Mapping**.\
   This mapping includes fields common to all issue types and saves time by not having to define these fields individually in each issue type.
5.  Click the event attribute to which you want to map. You can further manipulate the field using filters and transformers.

    You can click **Auto Map** to automatically map fields with common or similar names to fields in Cortex AgentiX. For example, Severity to Importance or Description to Description.
6. Repeat this process for the other issue types for which this mapping is relevant.
7. Click **Save**.
8. Go to Settings → **Data Sources & Integrations**.
   1. Select the integration instance to which you want to apply the mapper.
   2. In the integration settings, under **Mapper (incoming),** select the mapper you created and **Save**.

[/only]
