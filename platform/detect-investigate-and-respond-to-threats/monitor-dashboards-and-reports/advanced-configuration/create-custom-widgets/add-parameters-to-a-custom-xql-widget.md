# Add parameters to a custom XQL widget
> Add parameters to Cortex custom XQL widgets for interactive dashboard filtering.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM AGENTIX
src: cortex-xsiam/detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/advanced-configuration/create-custom-widgets/add-parameters-to-a-custom-xql-widget, cortex-xdr/detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/advanced-configuration/create-custom-widgets/add-parameters-to-a-custom-xql-widget, cortex-cloud-posture-management/dashboards-and-reports/monitor-dashboards-and-reports/advanced-configuration/create-custom-widgets/add-parameters-to-a-custom-xql-widget, cortex-cloud-runtime-security/dashboards-and-reports/monitor-dashboards-and-reports/advanced-configuration/create-custom-widgets/add-parameters-to-a-custom-xql-widget, data-security-documentation/inventory-and-monitoring/dashboards-and-reports/advanced-configuration/create-custom-widgets/add-parameters-to-a-custom-xql-widget, cortex-agentix/detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/advanced-configuration/create-custom-widgets/add-parameters-to-a-custom-xql-widget

[only XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX]

If you want to use filters and drilldowns on your dashboard, one or more widgets on the dashboard must contain parameters. For more information about filters and drilldown actions, see [Configure global filters](../configure-global-filters.md) and [Configure drilldowns](../configure-drilldowns.md).

[/only]

[only DSPM]

If you want to use filters and drilldowns on your dashboard, one or more widgets on the dashboard must contain parameters. For more information about filters and drilldowns, see [Configure global filters](../configure-global-filters.md) and [Configure drilldowns](../../../../inventory-and-monitoring/dashboards-and-reports/advanced-configuration/configure-drilldowns.md).

[/only]

Parameters can be static or dynamic, and support single or multi-select values.

**Create an XQL widget.**

**Define an XQL query and click Preview.**

You can base your filters on fields and values in the query results.

**Add parameters to the query using the filter stage, define parameters prefixed with `$`.**

[only XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX]

*   **For single select filters:** `filter <field> = $<parameter>`

    **Example:** This filter enables dashboard users to filter the dashboard by a single predefined severity value.
`filter xdm.issue.severity = $severity`

*   **For multi select filters:** `filter <field> in($<parameter>)`

    **Example:** This filter enables dashboard users to filter the dashboard by one or more domain values (predefined or dynamically generated).
`filter domain in($domain)`

[/only]

[only DSPM]

*   **For single select filters:** `filter <field> = &<parameter>`

    **Example:** This filter enables dashboard users to filter the dashboard by a single predefined severity value.
`filter xdm.issue.severity = &#x26;severity)`

*   **For multi select filters:** `filter <field> in(&<parameter>)`

    **Example:** This filter enables dashboard users to filter the dashboard by one or more domain values (predefined or dynamically generated).
`filter domain in(&#x26;domain)`

[/only]

**(Optional) Under Parameters, define default values for your query parameters.**

This makes the widget populate automatically on load. You can also define default values when configuring filters in the dashboard or report builder, or leave this blank.
