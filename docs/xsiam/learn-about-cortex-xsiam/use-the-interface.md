# Use the Cortex XSIAM interface

Path: Cortex XSIAM Documentation > Learn about Cortex XSIAM > Use the Cortex XSIAM interface
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/learn-about-cortex-xsiam/use-the-interface
Products: cortex-xsiam, ui-and-navigation
Summary: Learn Cortex XSIAM interface navigation, filtering, saved views, result exports, system tools, and product areas.
The Cortex XSIAM interface provides a centralized security operations workspace. Use it to view and manage security data across your environment.

Use the navigation menu on the left to move between product areas in the tenant. For a quick overview of each area, see the **Navigation cheat sheet** below.

From the interface, you can:

* Navigate between product areas.
* Chat with an Agentic Assistant agent
* Filter table results to find relevant information.
* Create saved views with commonly used filter configurations.
* Export table data.
* Access in-product help and documentation.

> **Note:** - Each SAML login session is valid for 8 hours.
> - Some menu items only appear if you have the relevant license.

### Filter page results

Filter a table to narrow its results to the records you need. Active filter criteria is shown above the results table. You can also filter a single column by specific values using the icon to the right of the column heading.

Filters are persistent. If you leave the page and return, your filters remain active.

**Filter modes**

Tables offer the following filter modes.

| Mode | Use it to | Supports |
| --- | --- | --- |
| **Basic mode** | Filter table results quickly, without writing complex expressions. | Common field filters shown directly above the results. Each filter includes results that match its value. Results must match all filters. |
| **Advanced** | Build detailed filters with complex expressions. | All operators, including ones that exclude values, such as **!=**, **not Contains**, and **!***. Combine criteria with **AND** and **OR**. |

**Switching modes**

To switch modes, select the option at the right of the filter area. You can switch from Basic mode to Advanced mode at any time. Your filters stay in place.

Switching back to Basic mode is not possible if your filters use either of the following:

* An operator that excludes values or sets a range, such as **!=**, **not Contains**, or **!\***.
* **OR** between groups of criteria.

In that case, the **Basic mode** option is disabled. To enable switching back to **Basic mode**, hover over the option name for details as to why it is blocked. One you remove the blocking criteria, the option should be available again.

**How to filter in Basic mode**

1. Above the results table, select **Add filter**.
2. Select a field, or type to search in the list.
3.  Enter or select a value.

    The filter appears above the table, showing the field name and its value. The table results update to match.
4. To filter by another field, select **+**. Results must match all the filters you add.

To change a filter, select it and update the value. To remove a filter, select **X** on the filter. To remove all filters at once, select **Clear All** (the delete icon at the end of the filter row).

> **Note:** * A filter with a lock icon is set by the page or view. You can't edit or remove it.
> * Some filters show a down arrow instead of an **X**. You can change their value but you can't remove them. **Clear All** resets them to their default value instead of removing them.

**How to filter in Advanced mode**

Use Advanced mode to choose an operator for each field and combine criteria with **AND** and **OR**. Depending on the field, operators include **=**, **!=**, **Contains**, **not Contains**, **\***, and **!\***.

1.  In the filter area, select **Advanced**.

    The filter criteria appear above the table.
2. For each field you want to filter by:
   1. Select the field, or search for it.
   2.  Select an operator.

       Use **=** to include results that match the value. Use **!=** to exclude them.
   3.  Enter a value to complete the filter criteria.

       > **Note:**
> CMD fields have a 128-character limit. Shorten longer query strings to 127 characters and add an asterisk (*).

       You can also select **Include empty values** to include or exclude results where the field is empty.
3. To add more criteria, do one of the following:
   * Select **+AND** inside the filter brackets to show results that match all the criteria.
   * Select **+OR** to show results that match any of the criteria.
4. To see the results, click outside the filter area.

### Save views and filters

You can save filter configurations so you can quickly return to commonly used data selections. Depending on the page you are working on, you can save either views OR filters:

* **Saved views** store table configurations, including filters, so you can quickly switch between commonly used table perspectives.
* **Saved filters** store only the filter criteria, allowing you to quickly apply the same filtering logic again.

These options help you quickly focus on the data most relevant to your workflow.

#### **Saved views**

Saved views store filter configurations for table data, allowing you to quickly return to frequently used filters. You can filter table data by fields such as domain, context, or work queue, configure the columns you want to see, and save the configuration as a reusable view.

Saved views are available on most table-based pages, such as the **Cases** and **Issues** pages. The default view is All (for example, **All Cases**).

Select the arrow next to the view name to see all available views. If you modify filters in an existing view, you can update the view or save the configuration as a new view.

**How to save a view**

1. Apply one or more filters.
2. Select **Save**.
3. Enter a name for the view.
4. Choose whether to share the view.

**Manage views**

Use the three-dot **Actions** menu next to the view name to take the following actions:

* Set the view as the default.
* Share or unshare the view.
* Update the view after modifying filters.
* Delete the view.

> **Note:** **Notes:**
>
> **Note:** * Deleting a shared view removes it for all users.
> * You can delete your own saved views.
> **Note:** * To delete views created by other users, you must have the Account administrator or Instance administrator role.

#### **Saved filters**

Some pages allow you to save filters instead of views, such as the **IOC** and **BIOC** pages.

Saved filters store filter criteria, allowing you to quickly apply the same filters again. Saved filters help standardize filtering and allow users to quickly apply commonly used search conditions.

**Apply a saved filter**

1. Open the three-dot **Actions** menu in the table filter row.
2. Select **Saved filters** and choose a filter to apply.
3. Click **Apply**.

**Create a filter**

1. Remove all filters from the table.
2. Click **Add filter** and define the filter values.
3. Click **Save** and define a filter name.

**Share or delete a saved filter**

1. Open the three-dot **Actions** menu in the table filter row.
2. Select **Saved filters**.
3. Click the **Actions** menu next to a filter name and select the relevant action.

> **Note:** * Deleting a shared filter removes it for all users.
> * You can delete your own saved filters.
> **Note:** * To delete filters created by other users, you must have the Account administrator or Instance administrator role.

### Share filtered table views

You can copy a link to a table with your filters applied. Any user who opens the link sees the table with the same filters, so they don't need to set the filters up again.

Use a filtered table link to:

* Point other users to the exact data you want them to review, such as high-severity issues or the assets in a specific cloud account.
* Bookmark a filtered view that you use often.
* Add a filtered view to a dashboard, report, internal portal, chat message or email.

#### How to share a filtered table

1. Go to the table that you want to share.
2. Apply one or more filters.
3.  At the end of the filter row, click the more actions icon (⋮), and then select **Copy link to filtered view**.

    The **Link copied to clipboard** message appears.
4. Paste the link where you want to share it, or save it as a bookmark.

When a user opens the link, the table opens with the same filters applied.

> **Note:** **Notes:**
>
> **Note:** * **Copy link to filtered view** appears only when at least one filter is applied. Some tables don't have this option.
> * Users you share the link with must have access to the page that the link opens. They see only the data that their permissions allow, so their results might differ from yours.
> **Note:** * If the **Could not copy link** message appears, try again.

### Export results

You can export the page results for most pages to a tab-separated values (TSV) file.

1. (**Optional**) Filter page results to reduce the number of results for export.
2.  Select export to file ([image: export-to-file-icon.png]).

    Cortex XSIAM exports any results matching your applied filters in TSV format. The TSV format requires a tab separator; automatic detection does not work in the case of multi-event exports.

### System tools and services

The following controls appear in the navigation bar and provide access to system tools, help resources, and tenant settings.

**Cortex Agentic Assistant**

Click [image: agentic-assistant.png] in the top-right corner to open the assistant.

The Cortex Agentic Assistant is the autonomous AI capability of Cortex XSIAM. It uses AI agents that plan, reason, and investigate complex threats, such as cloud identity theft or container breaches.

**Notifications**

The Notifications panel displays system alerts and updates generated by Cortex XSIAM.

**Tenant Navigator**

Use **Tenant Navigator** to view and switch between tenants you have access to. Tenants are organized by CSP account. You can also navigate directly to the Cortex Gateway.

**Settings**

From the Settings menu, you can:

* View license information
* Manage audit logs
* Manage exceptions configuration
* Configure data sources and system settings

**Managed Services**

The Managed Threat Hunting service provides 24/7 monitoring by Palo Alto Networks threat researchers and Unit 42 experts.

**Help**

Cortex XSIAM provides in-product help directly within the interface.

Click [image: in-app-help-center-icon.png] to open the Help. There are two options:

* Documentation Portal
* Initiate Support Request

If you have the Cortex Agentic Assistant enabled, when you select **Initiate Support Request,** the **Help Center** agent opens to assist with finding relevant documentation, troubleshooting, and creating a support ticket. After your first prompt to the **Help Center** agent, you can click **Submit Support Ticket** above the chat. If you click **Submit Support Ticket**, you are brought directly to the **Submit Support Ticket** wizard.

If you do not have Cortex Agentic Assistant enabled, selecting **Initiate Support Request** brings you directly to the **Submit Support Ticket** wizard.

**User menu**

Click your **username** to access user and tenant options.

From the user menu, you can:

* View tenant information
* See What's New
* Switch between light and dark mode
* Log out

**Cortex XSIAM navigation cheat sheet**

**Dashboards &amp; Reports**

| Component | Description |
| --- | --- |
| Dashboard | Select a dashboard/command center to view your tenant's activities, enabling you to effectively monitor your cases and overall activity in your environment |
| Reports | View all the reports that Cortex XSIAM have run. |
| Dashboard Manager | Manage dashboards, including adding dashboards with customized widgets to surface the statistics that matter to you most. |
| Report Templates | Build reports using pre-defined templates or customize a report. Reports can be generated on demand or scheduled. |
| Widget library | Search, view, edit, and create widgets based on predefined widgets and user-created custom widgets. |

**Cases &amp; Issues**

| Component | Description |
| --- | --- |
| Cases | Investigate cases, manually create new cases, manage case severity and status, assign cases, and merge cases. |
| Issues | Investigate and manage individual issues. Run a playbook in the **Work Plan** for an individual issue or run the same playbook on multiple issues from the **Issues** table. Run commands in the **War Room**. Navigate to the **Findings** table. |
| Case Configuration | Add case scoring rules, view starred issues, and add featured hosts, users, and IP addresses. |

**Investigation &amp; Response**

**Search**

| Component | Description |
| --- | --- |
| XQL Search | Build complex queries to investigate, identify connections, and expose the root cause of issues from your data sources. |
| Query Center | View and manage the results of all simple and complex queries created from XQL Search. |
| Scheduled Queries | View and manage all scheduled and recurring queries created from XQL Search. |

**Automation**

| Component | Description |
| --- | --- |
| Playbooks | Manage playbooks, including viewing, creating, and editing. |
| Scripts | Manage scripts. Use **Script Helper** to find relevant commands and scripts for your use case. |
| Jobs | Create and manage jobs to run a specific playbook, triggered either by time or a delta in a feed. |
| Playground | Safely develop and test scripts, commands, and more, in a non-production environment not connected to a specific issue or case. |
| Automation Rules | Automatically respond to events by defining trigger conditions and desired actions to perform once the condition is met. |

**Response**

| Component | Description |
| --- | --- |
| Action Center | Provides a central location from which you can track the progress of all investigation, response, and maintenance actions performed on your endpoints. |
| Live Terminal | Initiate a remote connection to an endpoint, enabling you to remotely manage, investigate, and perform response actions on the endpoint. |
| EDL | Add malicious domains and IP addresses to an external dynamic list enforceable on your Palo Alto Networks firewall. |

**Forensics**

| Component | Description |
| --- | --- |
| N/a | Streamline your case response, data collection, threat hunting, and analysis of your endpoint data to find the source and scope of an attack. Requires the Forensics add-on. |

**Notebooks**

| Component | Description |
| --- | --- |
| N/a | Use Jupyter tools to build machine learning models to visualize clusters, identify anomalies, and then feed your findings back into the Cortex XSIAM environment to generate security insights. You need a daily minimum of 1000 compute units. |

**Threat Management**

**Detection Rules**

| Component | Description |
| --- | --- |
| IOC | Identify specific hashes, IP addresses, domains, file names, and paths that indicate a threat. |
| BIOC | Identify a specific network, process, file, or registry activity that indicates a threat. |
| Correlations | Analyze correlations of multiple events from multiple sources. |
| Indicator Rules | Create rules based on filters that are applied as either SHA256 and MD5 prevention rules in specific Agent Prevention Profiles or as file, IP address, and domain detection rules. |

**Threat Intelligence**

| Component | Description |
| --- | --- |
| Threat Intelligence | Requires Cortex XSIAM Premium or any other XSIAM license with the TIM add-on |
| Indicators | Indicators database. Search, review, and interact with indicators including IPs, domains, URLs, hashes, and more. |

**Posture Management**

Requires Cortex XSIAM Premium or any other XSIAM license with the Cloud Runtime Security add-on.

| Component | Description |
| --- | --- |
| Vulnerability Management | View vulnerability issues, vulnerable assets, vulnerabilities, and vulnerability intelligence. |
| Compliance | Determine asset vulnerabilities and risk by checking whether assets adhere to industry standards or your organization's best practices for compliance. You can select compliance standards from the compliance catalog. |
| Rules &amp; Policies | Create and edit rules and policies for cloud workload, cloud security, and vulnerability management. |

**Inventory**

**Assets**

| Component | Description |
| --- | --- |
| All Assets | Provides a central location from which you can view and investigate information relating to assets in your network. |
| Groups | Create and view groups of assets with shared attributes. |
| Network configuration | Define your internal IP address ranges and domain names to identify and track your network assets. |

**Endpoints**

| Component | Description |
| --- | --- |
| All Endpoints | View and manage endpoints that have registered with your Cortex XSIAM instance. |
| Groups | Create endpoint groups to which you can perform actions and assign the policy. |
| Installations | Create packages of the Cortex XSIAM agent software for deployment to your endpoints. |
| Host Insights | Access comprehensive insights into your system's components, including applications, services, users, and vulnerability assessments, to maintain visibility and security across your environment. |
| Policy Management | Configure your endpoint security profiles and assign them to your endpoints. |
| Host Firewall | Control communications on your endpoints by applying sets of rules that allow or block internal and external traffic. |
| Device Control Violations | Monitor all instances where end users attempted to connect restricted USB-connected devices and Cortex XSIAM blocked them on the endpoint. |
| Disk Encryption Visibility | View and manage endpoints that were encrypted using BitLocker. |
| File Integrity Monitoring | A security control designed to detect unauthorized or anomalous modifications to files and folders in the file system. Any change, such as, a new file being created or an existing file being modified, will trigger an event that is sent to the Cortex XSIAM tenant. |

**Modules**

| Component | Description |
| --- | --- |
| AI Security | Comprehensive overview of the AI assets within an organization. Designed to ensure AI security by offering tools to review and prioritize AI risks effectively. This feature is included with a Cloud Runtime Security, Cloud Posture Security, or Cortex XSIAM Premium license. |
| Application Security | Secures your applications by identifying and prioritizing them as a single, logical entity encompassing assets across the entire software development lifecycle (SDLC). This feature is included with a Cloud Runtime Security, Cloud Posture Security, or Cortex XSIAM Premium license. |
| Dats Security | Agentless multi-cloud data security platform that discovers, classifies, protects, and governs sensitive data. This feature is included with a Cloud Runtime Security, Cloud Posture Security, or Cortex XSIAM Premium license. |
| Identity Security | Runs a proprietary algorithm to calculate effective permissions and entitlements of the identities across your cloud service providers. This feature is included with a Cloud Runtime Security, Cloud Posture Security, or Cortex XSIAM Premium license. |
| Kubernetes Security | Automatically discovers assets, enforces policies, and scans for vulnerabilities, malware, secrets, and misconfigurations across the environment. This feature is included with a Cloud Runtime Security, Cloud Posture Security, or Cortex XSIAM Premium license. |
| Attack Surface | ASM helps you discover and manage your public attack surface, providing visibility into all of your digital assets, including on-prem and cloud. Identify and remediate vulnerabilities, enforce compliance policies, and reduce the risk of cyberattacks. Included in Cortex XSIAM Premium or any other XSIAM license with the Attack Surface Management add-on. |
| Email Security | Provides a scalable detection, investigation, and response layer over cloud-hosted email environments. It connects directly to supported email platforms via secure API integrations to ingest rich message-level and identity-related telemetry. Requires the Email Security add-on. |
| Exposure Management | A collection of features, capabilities, integrations, and content designed to help defenders holistically assess, consolidate, prioritize, and proactively respond to exposures in their organization. Requires the Exposure Management add-on. |

**Agentic Assistant Hub**

&gt; **Note:** This menu item appears if you have enabled the Cortex Agentic Assistant.

Manage agentic agents and actions in the Agentic Assistant Hub.
