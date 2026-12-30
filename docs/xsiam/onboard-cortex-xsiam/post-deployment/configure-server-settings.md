# Configure server settings

Path: Cortex XSIAM Documentation > Onboard Cortex XSIAM > Post-deployment > Configure server settings
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/onboard-cortex-xsiam/post-deployment/configure-server-settings
Products: cortex-xsiam, configuration
Summary: Configure Cortex XSIAM server settings for localization, branding, AI, access control, data ingestion, security, and support access.
You can configure server settings such as keyboard shortcuts, timezone, timestamp format, and custom logos for communications task emails to create a more personalized user experience in Cortex XSIAM. Go to **Settings** → **Configurations** → **General** → **Server Settings**.

> **Note:** ### Note
>
> **Note:** Keyboard shortcuts, timezone, and timestamp format are not set universally and only apply to the user who sets them.

- Keyboard Shortcuts: Enables you to change the default shortcut settings. The shortcut value must be a keyboard letter, A through Z, and cannot be the same for both shortcuts.
- Timezone: Select a specific timezone. The timezone affects the timestamps displayed in Cortex XSIAM, auditing logs and when exporting files.
- Timestamp Format: The format in which to display Cortex XSIAM data. The format affects the timestamps displayed in Cortex XSIAM, auditing logs and when exporting files. This setting is configured per user and not per tenant.
- Email Contacts: A list of email addresses Cortex XSIAM can be used as a distribution list. The defined email addresses are used to send product maintenance, updates, and new version notifications. These addresses are in addition to the email addresses registered with your Customer Support Portal account.
- Custom Logo: By default, the Cortex XSIAM logo displays on communication task emails. You can replace the default logo with a custom logo to match your organization's branding. Supported file formats are PNG, JPEG, SVG, and GIF. The minimum recommended image dimensions are 50px height and 50px width. The recommended maximum file size is 100 KB.
- AI Configuration: **Agents & LLM Experience:** Enable or disable the Cortex Agentic Assistant and natural-language (LLM) capabilities.
- AI Configuration: **AI Case Summarization:** Enable or disable AI-generated case names and summaries. When disabled, the system or user name and description are displayed.
- AI Configuration: **AI-Powered Causality Summary:** Enable or disable an AI-generated summary of the causality chain, displayed in the **Causality Summary** tab of the causality view.
- AI Configuration: To enable **AI Case Summarization** or **AI-Powered Causality Summary**, **Agents & LLM Experience** must be enabled.
- AI Configuration: For multi-tenant/MSSP environments, the Cortex Agentic Assistant, AI case summarization, and AI-powered causality summary are not available in the main tenant.
- Password Protection (for downloaded files): Enable password protection when downloading retrieved files from an endpoint. This prevents users from opening potentially malicious files.Administrator permissions required. **Note:** If the **Password Protection (for downloaded files)** setting under **Settings** → **Configuration** → **General** → **Server Settings** is enabled, enter the password 'suspicious' to download the file.
- Google Maps Key: Enter the Google Maps API key to display the physical location of an entity on a Google map.
- Scope-Based Access Control (SBAC): **Permissive:** Enables users with at least one scope tag to access the relevant entity with that same tag.
- Scope-Based Access Control (SBAC): **Restrictive:** Users must have all the scoped tags that are tagged within the relevant entity of the system.
- Ingestion Evaluation Mode: Estimates your data sizing requirements for licensing purposes. When enabled, the system accepts, processes, and parses all your data to calculate ingestion metrics and populate the Ingestion and NGFW Ingestion Dashboards.
- Data Ingestion Monitoring (Beta): **Ingestion health alerts:** Based on the data ingestion metrics and indicate disruptions in data collection
- Data Ingestion Monitoring (Beta): **Collection health alerts:** Based on error statuses in collection integrations and indicate that a collector is not connected
- Data Ingestion Monitoring (Beta): Use data ingestion health metrics in Cortex Query Language queries and to create correlation rules with your data ingestion logic. For more information, see Monitor data ingestion health.
- Data Ingestion Monitoring (Beta): View all health alerts on the Health Alerts page. For more information, see About health issues.
- XQL Configuration: Enables setting case sensitivity across Cortex XSIAM. By default, this setting is set to `false` and field values are evaluated as case insensitive. This setting overwrites any other default configuration except for BIOCs, which will remain case-insensitive no matter what this configuration is set to.
- Define the cases target MTTR per issue severity: Determines within how many days and hours you want issues resolved according to the issue severity **Critical**, **High**, **Medium**, and **Low**. The defined MTTR is used to display the Resolved Issue MTTR dashboard widgets.
- Access Context Switching: Allows users to switch between their assigned user groups within a single session without requiring a re-login to adopt the specific permissions, data scope, and objects. By default, this setting is disabled. When enabled, users see their active access context in the navigation bar and can select a different assigned group from a dropdown menu. Administrators can also use this to adopt a specific user group context for troubleshooting purposes. **Note:** This option is not available by default. To enable it in your tenant, contact your [Customer Support Team](https://support.paloaltonetworks.com/Support/Index).
- Impersonation Role: **Read-only:** Default setting; grants read-only access to your tenant.
- Impersonation Role: **Support-related actions:** Grants permissions to tech support file collection, dump file collection, investigation query, correlation rule, BIOC and IOC rule editing, alert starring, exclusion, and exception editing
- Impersonation Role: **Full role permissions:** No limitations are applied; grants full permissions to all actions and content on your tenant
- Custom Content: **Export all custom content:** Exports custom content, such as playbooks and scripts as a content bundle, which you can import to another Cortex XSIAM tenant.
- Custom Content: **Upload custom content:** Imports custom content created from another Cortex XSIAM tenant.
- Case display modes: Allow users the access the Cases page in legacy mode.
- Caching: Improve performance on the Cases and Issues pages by enabling a temporary data cache. **Note:** In MSSP environments, this option is not available on the parent tenant.
- Issues: Create timer fields that display in the issues table and issue layouts. For more information, see Configure issue timer fields.
- Indicators: **Note:** Requires the TIM add-on. By default, system-wide automatic indicator extraction and enrichment is disabled. However, if you migrated from Cortex XSIAM 2.x to Cortex XSIAM 3.x, system-wide automatic indicator extraction and enrichment is enabled. If you have the TIM add-on, you can enable or disable system-wide automatic indicator extraction and enrichment from issues.
- Unified Case View: **Note:** Requires an MSSP License and RBAC permissions to **Cases & Issues** and **Investigation & Response** → **Automation**. This setting is available for the parent tenant only. Enable the **Unified Case View** to see a consolidated view of all cases across your distributed environment and perform actions on child tenants. If this setting is disabled, the **Cases** page displays a single tenant at a time with a drop down list to move between tenants in read-only mode. For more information, see Unified case view.
