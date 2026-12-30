# Fetch issues from an integration instance

Path: Cortex AgentiX Documentation > Configure Cortex AgentiX > Cortex AgentiX Data Sources and Connectors > Administration and troubleshooting > Integrations > Fetch issues from an integration instance
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/administration-and-troubleshooting/integrations/fetch-issues-from-an-integration-instance
Products: cortex-agentix
Summary: Fetch issues from an integration instance in Cortex AgentiX.
You can poll third-party integration instances for events and turn them into Cortex AgentiX issues (fetching). Many integrations support fetching, but not all do. You can view each integration in the [Developer Hub](https://xsoar.pan.dev/docs/reference/index).

When setting up an instance, you can configure the integration instance to fetch events. You can also set the interval for fetching new issues by configuring the **Issue Fetch Interval** field. The fetch interval default is 1 minute. This enables you to control the interval at which an integration instance reaches out to third-party platforms to fetch issues into Cortex AgentiX.

> **Note:** * In some integrations, the **Issue Fetch interval** is called **Feed Fetch Interval**.
> * If the integration instance does not have the **Issue Fetch Interval** field, add this field by editing the integration settings. If the integration is from a content pack, create a copy of the integration. Future updates to this integration won't apply to the copied integration.
> **Note:** * If you turn off fetching for a while and then turn it on, or disable the instance and enable it, the instance remembers the last run and pulls all events that occurred while it was off. If you don't want this to happen, verify that the instance is enabled and click **Reset the “last run” timestamp** when editing the instance. Also, note that "last run" is retained when an instance is renamed.

### Set up Correlation Rules

After configuring the instance, you may need to set up a correlation rule to ingest issues.

Correlation rules are predefined logic or patterns that Cortex AgentiX uses to identify relationships between disparate events occurring across an organization's IT environment. If the conditions specified in the rule are met, Cortex AgentiX generates an issue. For more information, see [Correlation Rules](../../../cases-and-issues-configuration/whats-a-correlation-rule.md).

Some content packs include preconfigured correlation rules, but you should review them to see if they suit your use case and duplicate them if required. Go to **Threat Management** → **Detection Rules** → **Correlations**, search for the relevant rule, right-click, and select **Preview Rule**. For example, the **ServiceNow v2 Alerts (automatically generated)** correlation rule uses the following XQL Query:

```sql
dataset = servicenow_v2_generic_alert_raw
| filter _alert_data != null
| alter alert_severity = json_extract_scalar(_alert_data, "$.severity")
| alter alert_category = json_extract_scalar(_alert_data, "$.alert_category")
| alter alert_name = json_extract_scalar(_alert_data, "$.alert_name")
| alter alert_description = json_extract_scalar(_alert_data, "$.alert_description")
```

You may want to update the query by defining complex, multi-source detection logic or add filters, such as alert severity or assignee.

### How to fetch issues

1. Navigate to **Settings** → **Data Sources & Integrations**, find and select the integration, and click **Add Instance**.
2.  In the integration's dialog box, select **Fetch issues**.

    After this setting is enabled, Cortex AgentiX searches for events that occurred within the time frame set for the integration, which is based on the specific integration. The default is 10 minutes, but it can be changed in the integration script.
3. (Optional) In the **Issue Fetch Interval** field, set the interval of hours and minutes to fetch alerts (default 1 minute).
4.  (Optional) If the **Issue Fetch Interval** field does not appear, add it to the integration.

    Relevant for any issue fetching integration:

    1.  For integrations installed from a content pack, select the duplicate integration button.

        If you have already duplicated the integration, click the Edit integration’s source button.
    2.  In the **Basic** section, select the **Fetch issues** checkbox.

        In the **Parameters** section, you can see that the **`IssueFetchInterval`** parameter is added. Change the default value if necessary.
    3. Click **Save** to save the changes.
5. To generate issues, add correlation rules, as required.
