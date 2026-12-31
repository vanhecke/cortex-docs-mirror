# Fetch issues from an integration instance
> Fetch issues from an integration instance in Cortex.
Applies to: XSIAM AGENTIX
Topics: automations-and-soar
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/administration-and-troubleshooting/integrations/fetch-issues-from-an-integration-instance, cortex-agentix/configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/administration-and-troubleshooting/integrations/fetch-issues-from-an-integration-instance

You can poll third-party integration instances for events and turn them into Cortex issues (fetching). Many integrations support fetching, but not all do. You can view each integration in the [Developer Hub](https://xsoar.pan.dev/docs/reference/index).

When setting up an instance, you can configure the integration instance to fetch events. You can also set the interval for fetching new issues by configuring the **Issue Fetch Interval** field. The fetch interval default is 1 minute. This enables you to control the interval at which an integration instance reaches out to third-party platforms to fetch issues into Cortex.

[only XSIAM]

**Note:**
* In some integrations, the **Issue Fetch interval** is called **Feed Fetch Interval**.
* If the integration instance does not have the **Issue Fetch Interval** field, add this field by editing the integration settings. If the integration is from a content pack, create a copy of the integration. Future updates to this integration will not be applied to the copy integration.
* If you turn off fetching for a while and then turn it on, or disable the instance and enable it, the instance remembers the last run and pulls all events that occurred while it was off. If you don't want this to happen, verify that the instance is enabled and click **Reset the “last run” timestamp** when editing the instance. Also, note that "last run" is retained when an instance is renamed.

[/only]

[only AGENTIX]

**Note:**
* In some integrations, the **Issue Fetch interval** is called **Feed Fetch Interval**.
* If the integration instance does not have the **Issue Fetch Interval** field, add this field by editing the integration settings. If the integration is from a content pack, create a copy of the integration. Future updates to this integration won't apply to the copied integration.
* If you turn off fetching for a while and then turn it on, or disable the instance and enable it, the instance remembers the last run and pulls all events that occurred while it was off. If you don't want this to happen, verify that the instance is enabled and click **Reset the “last run” timestamp** when editing the instance. Also, note that "last run" is retained when an instance is renamed.

[/only]

### Set up Correlation Rules

After configuring the instance, you may need to set up a correlation rule to ingest issues.

[only XSIAM]

Correlation rules are predefined logic or patterns that Cortex XSIAM uses to identify relationships between disparate events occurring across an organization's IT environment. If the conditions specified in the rule are met, Cortex XSIAM generates an issue. For more information, see [Correlation rules](../../../../detect-investigate-and-respond-to-threats/threat-management/detection-rules/what-are-detection-rules/whats-a-correlation-rule.md).

[/only]

[only AGENTIX]

Correlation rules are predefined logic or patterns that Cortex AgentiX uses to identify relationships between disparate events occurring across an organization's IT environment. If the conditions specified in the rule are met, Cortex AgentiX generates an issue. For more information, see [Correlation Rules](../../../../detect-investigate-and-respond-to-threats/threat-management/detection-rules/what-are-detection-rules/whats-a-correlation-rule.md).

[/only]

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

### **How to fet**ch issues

1. Navigate to **Settings** → **Data Sources & Integrations**, find and select the integration, and click **Add Instance**.
2.  In the integration's dialog box, select **Fetch issues**.

[only XSIAM]

    After this setting is enabled, Cortex XSIAM searches for events that occurred within the time frame set for the integration, which is based on the specific integration. The default is 10 minutes, but it can be changed in the integration script.

    To authenticate the fetch, you must select a valid credential. If your user role has the **Credentials** permission set to **None**, you will not be able to select pre-saved credentials. Instead, the message **Credentials are locked by admin** is displayed. In this case, you must manually enter the authentication details or ensure your role has at least **View** permissions for the **Credentials** component.

3. (Optional) In the **Issue Fetch Interval** field, set the interval of hours and minutes to fetch alerts (default 1 minute).
4.  (Optional) If the **Issue Fetch Interval** field does not appear, add it to the integration.

[/only]

[only AGENTIX]

    After this setting is enabled, Cortex AgentiX searches for events that occurred within the time frame set for the integration, which is based on the specific integration. The default is 10 minutes, but it can be changed in the integration script.
3. (Optional) In the **Issue Fetch Interval** field, set the interval of hours and minutes to fetch alerts (default 1 minute).
4.  (Optional) If the **Issue Fetch Interval** field does not appear, add it to the integration.

[/only]

    Relevant for any issue fetching integration:

    1.  For integrations installed from a content pack, select the duplicate integration button.

        If you have already duplicated the integration, click the Edit integration’s source button.
    2.  In the **Basic** section, select the **Fetch issues** checkbox.

        In the **Parameters** section, you can see that the **`IssueFetchInterval`** parameter is added. Change the default value if necessary.
    3. Click **Save** to save the changes.
5. To generate issues, add correlation rules, as required.
