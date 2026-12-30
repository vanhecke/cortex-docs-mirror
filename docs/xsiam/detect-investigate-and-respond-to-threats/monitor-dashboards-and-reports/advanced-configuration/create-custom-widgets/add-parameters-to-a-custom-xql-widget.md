# Add parameters to a custom XQL widget

Path: Cortex XSIAM Documentation > Detect, Investigate, and respond to threats > Monitor dashboards and reports > Advanced configuration > Create custom widgets > Add parameters to a custom XQL widget
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/advanced-configuration/create-custom-widgets/add-parameters-to-a-custom-xql-widget
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/dashboards-and-reports/monitor-dashboards-and-reports/advanced-configuration/create-custom-widgets/add-parameters-to-a-custom-xql-widget
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/dashboards-and-reports/monitor-dashboards-and-reports/advanced-configuration/create-custom-widgets/add-parameters-to-a-custom-xql-widget
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/advanced-configuration/create-custom-widgets/add-parameters-to-a-custom-xql-widget
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/advanced-configuration/create-custom-widgets/add-parameters-to-a-custom-xql-widget
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex AgentiX
Products: cortex-xsiam
Summary: Add parameters to Cortex XSIAM custom XQL widgets for interactive dashboard filtering.

If you want to use filters and drilldowns on your dashboard, one or more widgets on the dashboard must contain parameters. For more information about filters and drilldown actions, see [Configure global filters](../configure-global-filters.md) and [Configure drilldowns](../configure-drilldowns.md).

Parameters can be static or dynamic, and support single or multi-select values.

Step 1

**Create an XQL widget.**

Step 2

**Define an XQL query and click Preview.**

You can base your filters on fields and values in the query results.

Step 3

**Add parameters to the query using the filter stage, define parameters prefixed with `$`.**

*   **For single select filters:** `filter <field> = $<parameter>`

    > **Note:**
> **Example:**This filter enables dashboard users to filter the dashboard by a single predefined severity value.
> `filter xdm.issue.severity = $severity`

*   **For multi select filters:** `filter <field> in($<parameter>)`

    > **Note:**
> **Example:**This filter enables dashboard users to filter the dashboard by one or more domain values (predefined or dynamically generated).
> `filter domain in($domain)`

Step 4

**(Optional) Under Parameters, define default values for your query parameters.**

This makes the widget populate automatically on load. You can also define default values when configuring filters in the dashboard or report builder, or leave this blank.
