# Dashboard interface basics
> Learn the Cortex dashboard interface, including navigation, widgets, filters, and available actions.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM AGENTIX
src: cortex-xsiam/detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/overview-of-dashboards-and-reports/dashboard-interface-basics, cortex-xdr/detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/overview-of-dashboards-and-reports/dashboard-interface-basics, cortex-cloud-posture-management/dashboards-and-reports/monitor-dashboards-and-reports/overview-of-dashboards-and-reports/dashboard-interface-basics, cortex-cloud-runtime-security/dashboards-and-reports/monitor-dashboards-and-reports/overview-of-dashboards-and-reports/dashboard-interface-basics, data-security-documentation/inventory-and-monitoring/dashboards-and-reports/overview-of-dashboards-and-reports/dashboard-interface-basics, cortex-agentix/detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/overview-of-dashboards-and-reports/dashboard-interface-basics

[only XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX]

### Access and select a dashboard

[/only]

You can access your dashboards from **Dashboards & Reports > Dashboards**, which opens your default dashboard. To switch dashboards, click the current title to open the dashboard menu and select a different one.

### **Main components of the interface**

Each dashboard comprises the following main components:

[only XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX]

* **Dashboard menu:** Click on the current title to open the selection menu. From here, you can browse, search, or apply filters to view specific dashboard types or owners. The menu displays all dashboards you have permission to view.
* **Action menu:** Located in the right corner of the dashboard header, this menu provides access to specific dashboard operations, including:
  * **Mark as default:** Set the current dashboard as your primary view upon login.
  * **Edit dashboard:** Enter builder mode to modify the layout or widgets.
  * **Share settings:** Manage visibility configurations and user/group permissions.
  * **Save as report:** Convert the active dashboard layout into a functional report template.
* **Time range:** Located on the right side of the header, this defines the data window for all widgets on the dashboard.
* **Data refresh:** You can update visual data at multiple levels:
  * **Dashboard level:** Click the **Refresh** icon in the header to update all widgets simultaneously.
  * **Widget level:** Hover over an individual widget to see its footer, which shows when the widget was last updated and how often it refreshes. Click the refresh icon to manually refresh its data. XQL widgets are assigned a refresh rate automatically, based on the quality of the widget query. For more information, see [Create XQL widgets](../advanced-configuration/create-custom-widgets/create-xql-widgets.md).
  * **Pause automatic refresh:** Select this option to temporarily stop automatic updates.
* **Filters:** Predefined dashboard-specific filters are displayed in the header. These filters do not persist when switching between dashboards. If a widget displays a filter icon, this indicates that the widget data is being filtered.

[/only]

[only XSIAM XDR CLOUD-PM CLOUD-RT]

### Interact with a dashboard

You can explore your data directly from the dashboard without leaving the page. To see a breakdown of a specific value, click a data point in a widget, such as a bar, a chart segment, or a table row. Depending on the widget, this filters the dashboard or opens the widget's configured drilldown with more details. To filter the data across all widgets, use the dashboard filters in the header. In line widgets, you can also zoom in: click and drag across the chart to focus on a specific time period.

[/only]

[only DSPM]

* **Dashboard menu:** Click on the current title to open the selection menu. From here, you can browse, search, or apply filters to view specific dashboard types or owners. The menu displays all dashboards you have permission to view.
* **Action menu:** Located in the right corner of the dashboard header, this menu provides access to specific dashboard operations, including:
  * **Mark as default:** Set the current dashboard as your primary view upon login.
  * **Edit dashboard:** Enter builder mode to modify the layout or widgets.
  * **Share settings:** Manage visibility configurations and user/group permissions.
  * **Save as report:** Convert the active dashboard layout into a functional report template.
* **Time range:** Located on the right side of the header, this defines the data window for all widgets on the dashboard.
* **Data refresh:** You can update visual data at multiple levels:
  * **Dashboard level:** Click the **Refresh** icon in the header to update all widgets simultaneously.
  * **Widget level:** Hover over an individual widget to view its refresh rate, and click to manually refresh its data. XQL widgets are assigned a refresh rate automatically, based on the quality of the widget query. For more information, see [Create XQL widgets](../advanced-configuration/create-custom-widgets/create-xql-widgets.md).
  * **Pause automatic refresh:** Select this option to temporarily stop automatic updates.
* **Filters:** Predefined dashboard-specific filters are displayed in the header. These filters do not persist when switching between dashboards. If a widget displays a filter icon, this indicates that the widget data is being filtered.

[/only]
